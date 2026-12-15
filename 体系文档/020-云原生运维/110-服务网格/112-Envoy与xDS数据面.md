# 112 Envoy 与 xDS 数据面

> **解决**：Envoy 的核心模型是什么、istiod 通过 xDS 下发了哪些配置、出问题怎么查。  
> **范围**：Envoy 四个核心概念 · xDS 五类协议 · 最小静态配置 · Envoy vs Nginx · 排错命令与证书。  
> **口径**：Istio 1.24.6 默认数据面 Envoy；端口与命令来自实测。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 2.1 | Envoy 定位与四个核心概念 |
| 2.2 | xDS 五类协议 |
| 2.3 | 最小静态配置 |
| 2.4 | Envoy vs Nginx |
| 2.5 | 钻进 sidecar：排错命令与观察点 |
| 2.6 | 坑表 |
| 2.7 | 本章检查清单 |

---

## 2.1 Envoy 定位与四个核心概念

Envoy 是 Lyft 开源的 C++ 高性能代理，Istio 默认数据面。四个特性：**xDS 热更新**（不 reload）、**L7 感知**（HTTP/2/gRPC 等）、**内建可观测**（metrics/tracing/日志）、**filter 链可插拔**（鉴权/限流/WASM）。

```plain
Listener（监听端口）
  └── Filter 链（TLS 终止 / HTTP 连接管理器）
        └── Route（按 host/path 选目标）
              └── Cluster（上游主机组 + 负载均衡策略）
```

## 2.2 xDS 五类协议

| API | 全称 | 下发内容 |
|---|---|---|
| LDS | Listener Discovery Service | 监听器（监听哪些端口） |
| RDS | Route Discovery Service | 路由表 |
| CDS | Cluster Discovery Service | 上游集群定义 |
| EDS | Endpoint Discovery Service | 集群内的具体 endpoint |
| SDS | Secret Discovery Service | 证书与密钥 |

## 2.3 最小静态配置

```yaml
static_resources:
  listeners:
  - name: listener_8080
    address: { socket_address: { address: 0.0.0.0, port_value: 8080 } }
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          route_config:
            virtual_hosts:
            - name: backend
              domains: ["*"]
              routes:
              - match: { prefix: "/" }
                route: { cluster: product_service }
  clusters:
  - name: product_service
    type: STRICT_DNS
    lb_policy: ROUND_ROBIN
    load_assignment:
      cluster_name: product_service
      endpoints:
      - lb_endpoints:
        - endpoint: { address: { socket_address: { address: product, port_value: 8081 } } }
```

## 2.4 Envoy vs Nginx

| 维度 | Nginx | Envoy |
|---|---|---|
| 配置更新 | reload 进程（有抖动） | xDS 热更新，无损 |
| API 生态 | Plus 版收费 | xDS 全开源，gRPC 双向流 |
| 服务发现 | 静态/第三方模块 | 原生对接控制面 |
| 可观测 | 依赖插件 | 内建 tracing/metrics |
| 定位 | Web 服务器/反向代理 | 为 Service Mesh 设计的代理 |

## 2.5 钻进 sidecar：排错命令与观察点

```bash
P=$(kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')

# 1. 总览：sidecar 与 istiod 的同步状态（排错第一入口）
istioctl proxy-status

# 2. xDS 各类配置：端口 / 集群 / endpoint / 路由
istioctl proxy-config listener $P
istioctl proxy-config cluster $P
istioctl proxy-config endpoints $P --cluster "outbound|80||product.default.svc.cluster.local"
istioctl proxy-config routes $P

# 3. 确认 sidecar 里是 Envoy，并看劫持端口
kubectl exec $P -c istio-proxy -- ps aux | head -3
kubectl exec $P -c istio-proxy -- ss -ltnp | grep 150

# 4. 证书（SDS 动态签发，24h 轮换）
kubectl exec $P -c istio-proxy -- ls -l /etc/istio/proxy/

# 5. Envoy admin 指标（经 pilot-agent 代理）
kubectl exec $P -c istio-proxy -- pilot-agent request GET stats | grep upstream_rq_total
```

观察点：业务容器正常监听 80，流量却被 iptables 拐到 15006 走一圈再回来——**对应用透明**。CDS 是全量下发，所以未被任何 Pod 使用的 Service 也有 cluster，EDS 才区分有无 endpoint。

## 2.6 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | `proxy-status` 出现 STALE/NOT SENT | 控制面与 sidecar 配置不同步 | 查 istiod 日志与网络连通，重试下发 |
| 2 | `proxy-config routes` 看不到新规则 | 规则未命中该 Pod 的 host/namespace | 确认 VirtualService 的 hosts/exportTo/selector |
| 3 | 进 sidecar 容器看不到 envoy 进程 | 容器名不是 `istio-proxy` 或未注入 | `kubectl get pod -o jsonpath` 查容器列表 |
| 4 | 静态配置能起但动态配置不生效 | xDS 需要控制面与 bootstrap 一致 | 生产一律走 istiod，不手改 Envoy 静态配置 |

## 2.7 本章检查清单

| # | 问题 |
|---|---|
| 1 | Listener、Filter、Route、Cluster 的包含关系是什么？ |
| 2 | LDS/RDS/CDS/EDS/SDS 各下发什么？ |
| 3 | Envoy 相比 Nginx 最大的配置更新差异是什么？ |
| 4 | sidecar 同步异常第一步查什么命令？ |
| 5 | 为什么未使用的 Service 也会出现在 cluster 列表？ |
| 6 | sidecar 证书从哪里来、存放在哪？ |

---

> 下一篇：《113 Istio 架构与安装》——控制面怎么装、sidecar 怎么注入。
