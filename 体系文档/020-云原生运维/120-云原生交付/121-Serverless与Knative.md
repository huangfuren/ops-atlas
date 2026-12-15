# 121 Serverless 与 Knative

> **解决**：Serverless 在 K8s 上怎么落地、Knative 的对象模型与缩容到零的原理、怎么装怎么验。  
> **范围**：Serverless 两层含义 · Knative 三大组件 · Serving 对象模型 · Activator 与 KPA · 缩 0 实操。  
> **口径**：Knative Serving 1.15，网络层用 `net-istio`（依赖 113~114 的 Istio）。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 7.1 | Serverless：FaaS 与 BaaS |
| 7.2 | 从 FaaS 到 Knative |
| 7.3 | Knative 三大组件 |
| 7.4 | Serving 对象模型与最小 Service |
| 7.5 | 0→1：Activator 与 KPA |
| 7.6 | 与 Istio 的关系 |
| 7.7 | 实操：安装并观察 0→1→0 |
| 7.8 | 坑表 |
| 7.9 | 本章检查清单 |

---

## 7.1 Serverless：FaaS 与 BaaS

- **FaaS**：函数为单位部署，平台负责执行（Lambda、函数计算）。
- **BaaS**：数据库/认证/消息直接用托管服务。
- 四个特征：免运维、按量计费、自动弹性（**能缩到 0 才算**）、事件驱动。

## 7.2 从 FaaS 到 Knative

纯 FaaS 的局限：冷启动大、平台锁定、长任务不适合、不能跑普通容器。  
Knative 的定位：**把 Serverless 能力搬到 K8s**——交普通容器镜像，获得 0→N 弹性、版本管理与流量切分。

## 7.3 Knative 三大组件

| 组件 | 职责 |
|---|---|
| Serving | 按需运行容器，核心是 0→1 自动伸缩 |
| Eventing | 事件源 → Broker → Trigger → 服务的订阅投递 |
| net-istio（网络层扩展） | 用 Istio Gateway/VirtualService 承载 Knative 流量 |

## 7.4 Serving 对象模型与最小 Service

```plain
Service（顶层）
  └── Configuration（期望的容器镜像，改镜像即生成新 Revision）
        └── Revision（不可变版本快照）
              └── Route / traffic（Revision 之间的流量分配）
```

```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata: { name: hello }
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "0"
        autoscaling.knative.dev/maxScale: "3"
        autoscaling.knative.dev/window: "60s"     # 空闲窗口，缩短便于实验观察
    spec:
      containers:
      - image: ghcr.io/knative/samples/helloworld-go
        env:
        - name: TARGET
          value: "hello"
```

流量切分在 `spec.traffic`（`latestRevision` 与 `revisionName` 配百分比），与 Istio 权重灰度同思想。

## 7.5 0→1：Activator 与 KPA

```plain
请求 → Ingress → VirtualService 指向 Activator
     → Activator 唤醒 Pod（冷启动）
     → Pod Ready 后路由改指真实 Pod
     → 空闲窗口（默认 300s）后再次缩 0
```

伸缩器 **KPA**（Knative Pod Autoscaler）按并发数扩缩（默认目标 100 并发/Pod），在控制面直接改路由，比 HPA 更快。

![Knative 缩容到零与唤醒：VirtualService 路由在 Activator 与真实 Pod 间切换](../images/121-01-Knative零到一伸缩.svg)

## 7.6 与 Istio 的关系

Knative 默认 net-istio 网络层：每个 Knative Service 自动生成 VirtuallService + Gateway。**114 学的流量规则直接复用**，所以学习顺序 Istio 在 Knative 之前。

## 7.7 实操：安装并观察 0→1→0

```bash
# 安装（依赖已有 Istio）
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.15.0/serving-crds.yaml
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.15.0/serving-core.yaml
kubectl apply -f https://github.com/knative/net-istio/releases/download/knative-v1.15.0/net-istio.yaml
kubectl -n knative-serving get pods -w          # 等 activator/autoscaler/controller Running

# 部署 7.4 的 hello.yaml 并观察
kubectl apply -f hello.yaml
kubectl get ksvc hello                          # READY True，URL = http://hello.default.example.com
kubectl get pods -l serving.knative.dev/service=hello
# 等待约 90 秒（window 60s + 缓冲）后 Pod 消失 → 已缩 0

# 发请求触发唤醒（Host 用 Knative 域名，入口用 Ingress NodePort）
time curl -s -H "Host: hello.default.example.com" http://10.0.0.10:31390/
# 首次 2~3 秒为冷启动；随后 Pod 被拉起，再空闲 2 分钟又消失

# 看底层对象：Knative 自动创建了 Revision 与 VirtualService
kubectl get vs,gw,ksvc,revision

kubectl delete ksvc hello
```

## 7.8 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | Pod 一直不缩 0 | `minScale` 设为 1 或 window 太长 | 设 `minScale: "0"` 并缩短 `window` 便于观察 |
| 2 | 首次请求很慢被当成故障 | Activator 冷启动 | 预期行为；生产用 minScale 保底或预热 |
| 3 | 请求 404 | 未带 Knative 生成的 Host 头 | curl 加 `-H "Host: <ksvc URL 域名>"` |
| 4 | 镜像拉取失败 | 依赖 gcr.io 等源不可达 | 替换镜像仓库前缀或配置镜像源 |
| 5 | 卸载顺序错乱 | 先删 CRD 后删组件 | 逆序删：net-istio → serving-core → serving-crds |

## 7.9 本章检查清单

| # | 问题 |
|---|---|
| 1 | Serverless 的四个特征是什么？ |
| 2 | Knative Serving 中 Service/Configuration/Revision/Route 的关系？ |
| 3 | 缩到 0 后第一个请求由谁处理、为什么产生冷启动？ |
| 4 | KPA 与 HPA 的伸缩依据和速度差异？ |
| 5 | Knative 为什么依赖 Istio 的知识？ |
| 6 | 怎么验证一个 ksvc 真的缩到了 0？ |

---

> 下一篇：《122 Tekton 与云原生流水线》——K8s 原生 CI。
