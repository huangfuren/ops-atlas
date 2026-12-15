# 113 Istio 架构与安装

> **解决**：Istio 控制面由什么组成、怎么安装验证、sidecar 怎么注入、实验底座怎么搭。  
> **范围**：istiod 与网关 · istioctl 安装 · 自动/手动注入 · 注入后 Pod 内容 · product+order+Gateway 实验底座。  
> **口径**：Istio 1.24.6 + K8s 1.28；profile 学习用 demo，生产用 default。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 3.1 | 架构：istiod 与网关 |
| 3.2 | 安装与验证 |
| 3.3 | Sidecar 自动注入与手动注入 |
| 3.4 | 注入后 Pod 里有什么 |
| 3.5 | 实操：product+order 实验底座 |
| 3.6 | 坑表 |
| 3.7 | 本章检查清单 |

---

## 3.1 架构：istiod 与网关

Istio 1.5 起控制面合并为单个 **istiod**（原 Pilot/Galley/Citadel/注入器职责保留）：

| 组件 | 职责 |
|---|---|
| istiod（Pilot） | 把 VirtualService/DestinationRule 翻译为 Envoy xDS 配置并下发 |
| istiod（Citadel） | CA，给每个 sidecar 签发 SPIFFE 证书（`spiffe://cluster.local/ns/<ns>/sa/<sa>`） |
| istiod（Galley） | 配置监听与校验 |
| Ingress Gateway | 集群入口独立 Envoy（承担原 Nginx Ingress 角色） |
| Egress Gateway | 集群出口统一管控（审计/白名单） |

## 3.2 安装与验证

```bash
# 1. 安装 istioctl（示例为 1.24.6）
curl -L https://github.com/istio/istio/releases/download/1.24.6/istioctl-1.24.6-linux-amd64.tar.gz | tar xz
mv istioctl /usr/local/bin/

# 2. 预检查
istioctl x precheck

# 3. 安装 demo profile（带 ingress/egress gateway，适合学习）
istioctl install --set profile=demo --set tag=1.24.6 -y

# 4. 验证
kubectl get pods,svc -n istio-system
```

口径：Istio 1.24.x 支持 K8s 1.25~1.29；生产用 `default` 或 `custom`，不开 demo 的额外组件。

## 3.3 Sidecar 自动注入与手动注入

```bash
# 命名空间打标签：之后新建的 Pod 自动注入
kubectl label namespace default istio-injection=enabled

# 已有 Pod 需要滚动重启才注入
kubectl rollout restart deployment product-v1

# 验证：Pod 应为 2/2（业务容器 + istio-proxy）
kubectl get pods

# 单 Pod 手动注入（测试用）
istioctl kube-inject -f app.yaml | kubectl apply -f -
```

## 3.4 注入后 Pod 里有什么

```bash
kubectl exec -it <pod> -c istio-proxy -- bash
# 端口：15001 出站劫持 · 15006 入站劫持 · 15020 sidecar 聚合指标 · 15090 Envoy admin 指标
ls /etc/istio/proxy    # xDS 缓存 + SDS 证书：cert-chain.pem / key.pem / root-cert.pem
```

## 3.5 实操：product+order 实验底座

在已注入的 `default` namespace 部署：`product-v1`、`product-v2`（Nginx，ConfigMap 分别返回 v1/v2，标签 `app=product, version=v1|v2`）、Service `product:8081 → 80`、ServiceAccount `order` + `order` Deployment（镜像 `istio/sleep`，调用方，后续章节做白名单身份用）。

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata: { name: demo-gw }
spec:
  selector: { istio: ingressgateway }
  servers:
  - port: { number: 80, name: http, protocol: HTTP }
    hosts: ["*"]
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata: { name: product-gw }
spec:
  hosts: ["*"]
  gateways: [demo-gw]          # 对 gateway 生效必须显式声明
  http:
  - route:
    - destination: { host: product, port: { number: 8081 } }
```

```bash
istioctl analyze mesh-demo.yaml product-gateway.yaml   # 预期 No validation issues found
kubectl -n istio-system get svc istio-ingressgateway    # 取 NodePort 与节点地址
curl -s http://10.0.0.10:31390/                        # 预期 Product v1 或 Product v2
```

观察点：Pod 2/2；`Gateway` 只负责监听开门，「怎么路由」由 VirtualService 决定，两者 `gateways`/`hosts` 必须配套。

## 3.6 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | 删了重建 Pod 仍 1/1 | namespace 未打注入标签 | `kubectl get ns default --show-labels` 确认并补标签 |
| 2 | `Init:0/1` 卡住 | kubelet CRI 与 containerd sandbox 镜像不一致 | 统一容器运行时配置 |
| 3 | 镜像拉不下来 | 默认 hub 不可达 | 安装参数指定可用镜像仓库（`--set hub=...`） |
| 4 | Gateway 配了却无入口流量 | VirtualService 没写 `gateways` 只写 hosts | 显式声明 `gateways: [demo-gw]` |
| 5 | 注入后滚动重启没生效 | 标签打在 Pod 而非 namespace，或已存在 Pod 未重启 | 重新打标签 + `rollout restart` |

## 3.7 本章检查清单

| # | 问题 |
|---|---|
| 1 | istiod 合并了哪几个旧组件、各自职责是什么？ |
| 2 | 自动注入与手动注入分别怎么触发？ |
| 3 | 注入后 Pod 里 15001/15006/15020/15090 各是什么？ |
| 4 | Gateway 与 VirtualService 的配套关系是什么？ |
| 5 | `istioctl analyze` 在什么阶段运行？ |
| 6 | 生产 profile 与 demo profile 的差异是什么？ |

---

> 下一篇：《114 Istio 流量治理》——四大 API 与灰度、熔断、故障注入。
