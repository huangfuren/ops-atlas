# 115 Istio 遥测与 mTLS

> **解决**：网格的可观测四件套怎么装怎么查，服务间 mTLS 与请求级 JWT 怎么配怎么验证。  
> **范围**：Prometheus/Grafana/Jaeger/Kiali · 核心指标与 PromQL · 追踪头透传 · mTLS 模式 · RequestAuthentication。  
> **口径**：Istio 1.24.6 demo profile 自带 addons；指标来自 Envoy 15020 聚合端口。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 5.1 | 遥测三件套与四个组件 |
| 5.2 | 核心指标与常用 PromQL |
| 5.3 | 链路追踪与头透传 |
| 5.4 | mTLS：SPIFFE 证书与 PeerAuthentication |
| 5.5 | RequestAuthentication：请求级 JWT |
| 5.6 | 实操：addons 与 mTLS STRICT |
| 5.7 | 坑表 |
| 5.8 | 本章检查清单 |

---

## 5.1 遥测三件套与四个组件

Istio 可观测 = Metrics + Tracing + Access Logging：

| 组件 | 作用 | 数据来源 |
|---|---|---|
| Prometheus | 抓取存储指标 | Envoy 15020 自动暴露 |
| Grafana | 大盘可视化 | 读 Prometheus |
| Jaeger | 分布式链路追踪 | Envoy 生成 span |
| Kiali | 服务拓扑 + 配置校验 | Prometheus + Istio 配置 |

## 5.2 核心指标与常用 PromQL

```text
istio_requests_total                      请求总数（source/destination/response_code 标签）
istio_request_duration_milliseconds       延迟分布
istio_request_bytes                       请求大小
```

```promql
# product v1 错误率
sum(rate(istio_requests_total{destination_workload="product",destination_version="v1",response_code!~"2.."}[5m]))
/
sum(rate(istio_requests_total{destination_workload="product",destination_version="v1"}[5m]))
```

## 5.3 链路追踪与头透传

- Envoy 自动生成 `x-request-id`，传播 B3 等追踪头；一条 trace = gateway → product → order 的所有 span。
- **关键坑**：业务代码必须把入站请求里的 tracing 头透传给下游，否则链路断；若已用 SkyWalking agent，选一套避免冲突。

## 5.4 mTLS：SPIFFE 证书与 PeerAuthentication

每个 sidecar 由 istiod（Citadel）签发 SPIFFE 证书，sidecar 间自动双向 TLS，业务无感。

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata: { name: default, namespace: default }
spec:
  mtls: { mode: STRICT }
```

| 模式 | 行为 | 适用 |
|---|---|---|
| PERMISSIVE（默认） | 明文与 mTLS 都接受 | 灰度迁移期 |
| STRICT | 只接受 mTLS | 网格全量注入后 |
| DISABLE | 关闭 | 对接特殊外部系统 |

## 5.5 RequestAuthentication：请求级 JWT

PeerAuthentication 管服务对服务（传输层）；RequestAuthentication 管用户对服务（应用层 JWT 验签）：

```yaml
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata: { name: product-jwt, namespace: default }
spec:
  selector: { matchLabels: { app: product } }
  jwtRules:
  - issuer: "auth@example.com"
    jwksUri: "http://auth-service:8080/.well-known/jwks.json"
```

> RequestAuthentication **只验签不拒绝**；拒绝非法请求必须配 AuthorizationPolicy（116）。

## 5.6 实操：addons 与 mTLS STRICT

```bash
# 1. 装四件套（在 istioctl 发布包解压目录执行）
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/grafana.yaml
kubectl apply -f samples/addons/jaeger.yaml
kubectl apply -f samples/addons/kiali.yaml

# 2. 造流量
kubectl -n default run load-gen --rm -it --restart=Never --image=busybox:1.36 \
  -- sh -c 'while true; do wget -qO- http://product:8081/; sleep 0.5; done'

# 3. 直接查 Prometheus API（port-forward 后）
curl -s 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=sum(rate(istio_requests_total{destination_workload="product"}[1m])) by destination_version'

# 4. 面板入口
istioctl dashboard kiali
istioctl dashboard grafana
istioctl dashboard jaeger

# 5. mTLS：裸 Pod（plain ns 无 sidecar）访问 product
kubectl -n plain run plain-client --rm -it --restart=Never --image=busybox:1.36 \
  -- wget -qO- -T2 http://product.default:8081        # PERMISSIVE 下可通

# 切 STRICT 后再试：被拒（wget 报错/超时），网格内 order 访问仍通
istioctl proxy-config secret <pod> -o json | jq '.dynamicActiveSecrets'
# 身份形如 spiffe://cluster.local/ns/default/sa/default
```

## 5.7 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | STRICT 后排障用的裸 Pod 全部失败 | 无 sidecar 无证书，明文被拒 | 排障临时 PERMISSIVE 或改从注入 Pod 发起 |
| 2 | Jaeger 链路断成多段 | 业务代码未透传 tracing 头 | 透传入站头到下游 / 统一使用一套埋点 |
| 3 | 指标没有数据 | 无流量或目的端未注入 | 造流量 + 确认 Pod 2/2 |
| 4 | RequestAuthentication 没拦住非法请求 | 只验签，不负责拒绝 | 配合 AuthorizationPolicy 的 request.auth 条件 |
| 5 | Kiali 拉镜像慢/起不来 | 镜像源不可达 | 替换镜像仓库前缀后重试 |

## 5.8 本章检查清单

| # | 问题 |
|---|---|
| 1 | 遥测四组件各读什么数据？ |
| 2 | 请求错误率的 PromQL 怎么写？ |
| 3 | mTLS 三种模式分别适用什么阶段？ |
| 4 | PeerAuthentication 与 RequestAuthentication 的分工是什么？ |
| 5 | STRICT 后怎么验证证书已生效？ |
| 6 | 链路追踪断链的常见原因是什么？ |

---

> 下一篇：《116 Istio 授权与部署模型》——零信任授权与多集群形态。
