# 116 Istio 授权与部署模型

> **解决**：AuthorizationPolicy 怎么写、mTLS+JWT+AuthZ 三层怎么串、多集群与生产如何部署。  
> **范围**：授权策略语义与规则 · 三层安全链路 · 单/多集群部署模型 · 生产检查单 · 零信任实操。  
> **口径**：Istio 1.24.6；安全 API 为 `security.istio.io/v1beta1`。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 6.1 | AuthorizationPolicy：ALLOW/DENY/AUDIT |
| 6.2 | mTLS + JWT + AuthZ 三层链路 |
| 6.3 | 部署模型：单集群与多集群 |
| 6.4 | 生产部署清单 |
| 6.5 | 实操：零信任三连 |
| 6.6 | 坑表 |
| 6.7 | 本章检查清单 |

---

## 6.1 AuthorizationPolicy：ALLOW/DENY/AUDIT

动作三种，评估顺序 **DENY > ALLOW > 默认放行**；**ALLOW 策略存在时，未命中任何规则的请求一律拒绝**：

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata: { name: product-allow-order, namespace: default }
spec:
  selector: { matchLabels: { app: product } }
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/order"]   # SPIFFE 身份，依赖 mTLS
    to:
    - operation:
        methods: ["GET"]
        paths: ["/api/*"]
```

- 字段速记：`from.source.principals/namespaces` 谁发的；`to.operation.methods/paths` 访问什么；`when` 附加条件（如 `request.headers["x-token"]`）。
- 空 `spec: {}` 的 ALLOW 策略 = 全拒（常用于先 deny-all 再白名单）。

## 6.2 mTLS + JWT + AuthZ 三层链路

```plain
用户请求（带 JWT）
  → Ingress Gateway：RequestAuthentication 验 JWT 签名 → AuthorizationPolicy 查 claims
  → product sidecar（mTLS）：PeerAuthentication 验证书 → AuthorizationPolicy 验 principals 白名单
  → 业务容器
```

| 层 | 对象 | 管什么 |
|---|---|---|
| 传输层 | PeerAuthentication | 服务间是否强制 mTLS |
| 身份层 | RequestAuthentication | 用户 JWT 验签 |
| 授权层 | AuthorizationPolicy | 谁可以访问什么方法/路径 |

![零信任三层：PeerAuthentication mTLS、RequestAuthentication JWT、AuthorizationPolicy 授权](../images/116-01-零信任三层认证授权.svg)

## 6.3 部署模型：单集群与多集群

| 模型 | 拓扑 | 适用 |
|---|---|---|
| 单集群单网络 | 一套 K8s 一个网格平面 | 学习/小项目 |
| 多集群单网络 | 多集群同 VPC，Pod IP 互通 | 同机房多集群 |
| 多集群多网络 | 跨机房/跨云，Pod 网不互通 | 异地容灾/混合云 |

| 形态 | 控制面 | 取舍 |
|---|---|---|
| 主-远程（Primary-Remote） | 仅主集群跑 istiod，远程只有数据面 | 控制集中；主集群故障时远程无法变更 |
| 主-主（Multi-Primary） | 各集群各自 istiod，共享根 CA | 无单点；官方生产推荐 |

- 集群间经**东西向网关**（East-West Gateway，15443 端口 SNI 双向 TLS）互访。
- 信任链：所有集群中间 CA 由同一根 CA 签发；学习可用自签，生产必须自建根 CA（openssl + `cacerts` Secret）。

## 6.4 生产部署清单

- profile 用 default 或 custom，不开 demo 额外组件；istiod ≥2 副本 + PDB。
- 自建根 CA，多集群共享信任链；升级用 `istioctl upgrade --revision` 灰度。
- PeerAuthentication 升 STRICT；出口走 egress gateway + ServiceEntry 白名单。
- 给 sidecar 设 requests/limits（proxyv2 默认吃 CPU）。

## 6.5 实操：零信任三连

```bash
# 1. 无策略：plain ns 裸 Pod 能访问 product（默认全放行）
kubectl -n plain run p1 --rm -it --restart=Never --image=busybox:1.36 \
  -- wget -qO- -T2 http://product.default:8081

# 2. 上白名单：仅 SA=order 的 GET（应用 6.1 的 policy 后）
kubectl -n default exec deploy/order -c client -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://product:8081     # 200
kubectl -n plain run p2 --rm -it --restart=Never --image=busybox:1.36 \
  -- wget -qO- -T2 http://product.default:8081                      # 403

# 3. 拒绝证据：sidecar 日志里 response_code 403、response_flags RBACAC
kubectl logs deploy/product-v1 -c istio-proxy --tail=20 | grep -E "403|RBAC"

# 4. 删掉策略立刻回到全放行（证明无策略=全放行）
kubectl delete authorizationpolicy product-allow-order
```

## 6.6 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | principals 白名单不生效 | 未启用 mTLS，无对端证书身份 | 先配 PeerAuthentication，确认证书存在 |
| 2 | 配了 ALLOW 后大量请求 403 | ALLOW 策略存在即默认拒绝未匹配流量 | 逐条补规则或先加 DENY 观察 AUDIT |
| 3 | 把 AuthorizationPolicy 当 NetworkPolicy | 前者 L7 身份/方法/路径；后者 L3/L4 IP+端口 | 按层各配各的 |
| 4 | 多集群证书互不信任 | 根 CA 不同 | 共享根 CA 或配置信任域交换 |
| 5 | 主-远程模式下远程集群无法改配置 | 控制面单点 | 生产选主-主或保证主集群高可用 |

## 6.7 本章检查清单

| # | 问题 |
|---|---|
| 1 | AuthorizationPolicy 三种 action 与评估优先级是什么？ |
| 2 | ALLOW 策略存在时未命中规则的请求结果是什么？ |
| 3 | mTLS、JWT、AuthZ 三层各由哪个对象负责？ |
| 4 | principals 为什么依赖 mTLS？ |
| 5 | 主-远程与主-主部署的取舍是什么？ |
| 6 | 多集群共享信任链的关键是什么？ |

---

> 下一篇：《121 Serverless 与 Knative》——把弹性做到缩容到零。
