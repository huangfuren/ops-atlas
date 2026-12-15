# 114 Istio 流量治理

> **解决**：灰度发布、超时重试熔断、故障注入、流量镜像分别用哪个 API 写、怎么验证。  
> **范围**：四大流量 API · 权重灰度 · Header 精准灰度 · 超时/重试/熔断 · 故障注入与镜像 · 排错三板斧。  
> **口径**：Istio 1.24.6；规则以 `networking.istio.io/v1beta1` 为准。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 4.1 | 四大流量 API 分工 |
| 4.2 | 权重灰度（金丝雀） |
| 4.3 | Header 精准灰度 |
| 4.4 | 超时、重试、熔断 |
| 4.5 | 故障注入与流量镜像 |
| 4.6 | 排错三板斧与灰度实操 |
| 4.7 | 坑表 |
| 4.8 | 本章检查清单 |

---

## 4.1 四大流量 API 分工

| API | 作用 | 类比 |
|---|---|---|
| Gateway | 入站/出站网关监听（端口、证书、host） | Nginx `server{}` |
| VirtualService | 流量怎么路由（权重/header/超时/重试/故障注入/镜像） | Nginx location + upstream 选择 |
| DestinationRule | 到达目标后的策略（子集、负载均衡、熔断） | Nginx upstream 组配置 |
| ServiceEntry | 把集群外部服务注册进网格统一治理 | 手动加 upstream |

![流量治理四 API 分工：Gateway 开门、VirtualService 路由、DestinationRule 目标策略、ServiceEntry 外部纳管](../images/114-01-流量治理四API分工.svg)

## 4.2 权重灰度（金丝雀）

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata: { name: product }
spec:
  host: product
  subsets:
  - name: v1
    labels: { version: v1 }
  - name: v2
    labels: { version: v2 }
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata: { name: product-gw }
spec:
  hosts: ["*"]
  gateways: [demo-gw]
  http:
  - route:
    - destination: { host: product, subset: v1 }
      weight: 90
    - destination: { host: product, subset: v2 }
      weight: 10
```

节奏：90/10 → 50/50 → 0/100 → 摘旧子集，**全程不发版、不动 Pod**。

## 4.3 Header 精准灰度

规则按顺序评估、先命中先生效——把 match 放最前面：

```yaml
http:
- match:
  - headers:
      x-user-group: { exact: beta-tester }
  route:
  - destination: { host: product, subset: v2 }
- route:
  - destination: { host: product, subset: v2 }
    weight: 10
  - destination: { host: product, subset: v1 }
    weight: 90
```

## 4.4 超时、重试、熔断

```yaml
# VirtualService：超时与重试
timeout: 3s
retries:
  attempts: 2
  perTryTimeout: 1s
  retryOn: 5xx,reset,connect-failure
---
# DestinationRule：连接池 + 异常点剔除
trafficPolicy:
  connectionPool:
    tcp: { maxConnections: 100 }
    http: { http1MaxPendingRequests: 100, maxRequestsPerConnection: 10 }
  outlierDetection:
    consecutive5xxErrors: 3
    interval: 10s
    baseEjectionTime: 30s
    maxEjectionPercent: 50
```

与 Sentinel 的区别：Sentinel 是代码/SDK 级熔断，Envoy 是连接级+实例级熔断，粒度不同可共存。

## 4.5 故障注入与流量镜像

```yaml
# 故障注入：100% 请求延迟 5s（或 abort 注入 500）
fault:
  delay:
    percentage: { value: 100 }
    fixedDelay: 5s
---
# 流量镜像：v1 真实响应，请求复制一份发 v2（响应丢弃）
route:
- destination: { host: product, subset: v1 }
mirror: { host: product, subset: v2 }
mirrorPercentage: { value: 100 }
```

## 4.6 排错三板斧与灰度实操

```bash
istioctl analyze canary.yaml            # 1. 静态检查 YAML
kubectl apply -f canary.yaml
istioctl proxy-status                   # 2. 所有 sidecar 是否 SYNCED
istioctl proxy-config routes <pod>      # 3. 路由是否下发到 Pod
kubectl logs deploy/product-v1 -c istio-proxy --tail=20

# 验证分流（权重小有波动）
for i in $(seq 1 20); do curl -s http://10.0.0.10:31390/; done | sort | uniq -c

# 验证 header 灰度
curl -s -H "x-user-group: beta-tester" http://10.0.0.10:31390/     # 100% v2
time curl -s http://10.0.0.10:31390/                               # 延迟注入后 real 约 5s

# 回滚：权重改回 100/0 或删除 VS/DestinationRule
kubectl delete destinationrule product && kubectl apply -f product-gateway.yaml
```

## 4.7 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | 权重配了不生效 | subset 名字与 DestinationRule 不一致 / DR 的 host 不对 | `istioctl analyze` + `proxy-config routes` |
| 2 | Header 灰度没命中 | match 写在默认 route 后面 | match 规则放 `http` 数组最前 |
| 3 | 熔断没触发 | 未设置 outlierDetection 或阈值过大 | 用故障注入/压测验证，调小 consecutive5xxErrors |
| 4 | 延迟被注入但业务日志无异常 | 延迟在 sidecar 发生，业务未感知 | 以 Envoy 指标/访问日志定位 |
| 5 | 灰度期间回滚慢 | 只删了 v2 Pod 没改权重 | 回滚改权重即可，秒级生效 |

## 4.8 本章检查清单

| # | 问题 |
|---|---|
| 1 | 四大流量 API 各管什么、怎么配合？ |
| 2 | 权重灰度与 Header 灰度的规则分别写在哪？ |
| 3 | 超时、重试、熔断分别在哪两个对象里配置？ |
| 4 | 故障注入与流量镜像的区别是什么？ |
| 5 | 规则不生效时按什么顺序排查？ |
| 6 | 金丝雀出 bug 的最快回滚动作是什么？ |

---

> 下一篇：《115 Istio 遥测与 mTLS》——网格指标、链路与服务间加密。
