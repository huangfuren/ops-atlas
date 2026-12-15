# 123 ArgoCD 实战与全家桶闭环

> **解决**：GitOps 工具从装到用的完整实操——Application、selfHeal、回滚，以及 Tekton+ArgoCD 闭环。  
> **范围**：最小 Application · 同步双状态 · prune/selfHeal 风险 · 全家桶十步路线 · 与 FluxCD 一句选型。  
> **口径**：ArgoCD 2.x；GitOps 三原则、ArgoCD 架构与 Rollouts 已在「CICD」134，本册只做实操不重讲原理。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 9.1 | 最小 Application 与核心 CRD |
| 9.2 | 同步双状态与两个危险开关 |
| 9.3 | Tekton + ArgoCD 闭环 |
| 9.4 | 实操：selfHeal 与回滚 |
| 9.5 | 全家桶十步实验路线 |
| 9.6 | ArgoCD vs FluxCD |
| 9.7 | 坑表 |
| 9.8 | 本章检查清单 |

---

## 9.1 最小 Application 与核心 CRD

| CRD | 作用 |
|---|---|
| Application | 应用 = Git 源（repo/path/分支）+ 目标集群 + namespace |
| AppProject | Application 分组与权限边界（限 repo/namespace/集群） |
| ApplicationSet | 批量生成 Application（多环境/多集群） |

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: product-prod, namespace: argocd }
spec:
  project: default
  source:
    repoURL: https://git.example.com/ops/product-manifests.git
    targetRevision: main
    path: overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: product
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [ CreateNamespace=true ]
```

## 9.2 同步双状态与两个危险开关

- **Sync Status**：Synced / OutOfSync / Unknown
- **Health Status**：Healthy / Degraded / Progressing / Suspended / Missing

| 组合 | 含义 | 动作 |
|---|---|---|
| OutOfSync + Healthy | 有人手改了集群，或 Git 有新提交 | selfHeal 拉回 / 自动 Sync |
| Synced + Degraded | YAML apply 成功但 Pod 起不来 | 查事件与日志（「容器」125） |

- `prune: true`：Git 删资源集群同步删——⚠️ 误删 manifests 等于误删生产，仓库必须走 PR 评审。
- `selfHeal: true`：手改集群会被改回——应急需先临时关闭 selfHeal，事后把变更补回 Git。

## 9.3 Tekton + ArgoCD 闭环

```plain
开发者 push 代码
  → Tekton Pipeline：拉代码 → 测试 → kaniko 打镜像 → 推镜像仓库 → 改 manifests 仓库镜像 tag
  → ArgoCD：检测 manifests 变化 → Diff → 自动 Sync → 集群滚动更新
  → 观测异常：git revert manifests → ArgoCD 自动回滚
```

**精髓：发布 = 改 Git，回滚 = git revert；人的操作收敛到 Git。**

## 9.4 实操：selfHeal 与回滚

```bash
# 安装
kubectl create namespace argocd
kubectl apply -n argocd -f https://github.com/argoproj/argo-cd/manifests/install.yaml
kubectl -n argocd get pods -w

# 取 admin 初始密码
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo

# 端口转发到本机访问 UI（https，自签证书）
kubectl -n argocd port-forward svc/argocd-server 8443:443

# 创建第一个 Application（示例仓库 guestbook，syncPolicy 开 prune + selfHeal）
kubectl apply -n argocd -f - <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: guestbook, namespace: argocd }
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [ CreateNamespace=true ]
EOF

kubectl -n argocd get applications guestbook -w        # OutOfSync → Syncing → Synced
kubectl get pods | grep guestbook

# 高潮：故意手改集群，观察 selfHeal 拉回
kubectl scale deployment guestbook-ui --replicas=3
kubectl -n argocd get applications guestbook            # 短暂 OutOfSync
sleep 15 && kubectl get pods | grep guestbook           # 又回到 1 个

# 真正的发布：改 manifests 仓库镜像 tag 并 push，30 秒内自动同步
# 回滚：UI History & Rollback，或 CLI
# argocd app rollback guestbook <历史版本ID>

kubectl -n argocd delete application guestbook
```

## 9.5 全家桶十步实验路线

按顺序在 K8s 集群上跑通，顺序即技能依赖：

1. Istio demo profile 安装，istiod/ingress/egress Running。
2. namespace 注入标签，部署双版本应用，`istioctl proxy-status` 全 SYNCED。
3. VirtualService 90/10 灰度 + header 灰度 + `istioctl analyze`。
4. 故障注入 5s delay，Grafana 看延迟曲线。
5. 装 Prometheus/Grafana/Jaeger/Kiali，Kiali 拓扑图。
6. PeerAuthentication STRICT，无 sidecar 容器访问被拒。
7. AuthorizationPolicy 白名单（只许 order 访问 product）。
8. 装 Knative Serving（net-istio），部署 helloworld 观察缩 0 与唤醒。
9. 装 Tekton，跑 git-clone → maven → kaniko 流水线。
10. 装 ArgoCD，接入 manifests 仓库，selfHeal 验证。

## 9.6 ArgoCD vs FluxCD

ArgoCD 有完整 UI 与多租户模型（AppProject），适合团队；FluxCD 更轻、纯 CLI，适合个人/极简。国内团队主流 ArgoCD。

## 9.7 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | UI 打不开 / 证书告警 | 自签证书与端口转发方式 | port-forward 后访问 `https://127.0.0.1:8443`，接受自签证书 |
| 2 | Application 一直 OutOfSync | 集群被手改或 Git 渲染差异 | 看 Diff 详情，确认是手改还是渲染参数 |
| 3 | 开了 prune 误删生产资源 | manifests 仓库无评审 | 走 PR/MR，敏感环境关 prune |
| 4 | 改镜像后集群没更新 | CI 没推 manifests 仓库 tag | 检查 CI 是否 push manifests 仓库 |
| 5 | 应急 kubectl 改动瞬间被改回 | selfHeal 生效中 | 应急先禁 selfHeal，事后补回 Git |

## 9.8 本章检查清单

| # | 问题 |
|---|---|
| 1 | Application 的 source/destination/syncPolicy 各管什么？ |
| 2 | OutOfSync + Healthy 与 Synced + Degraded 分别代表什么？ |
| 3 | prune 与 selfHeal 的风险各是什么？ |
| 4 | 为什么说「发布 = 改 Git，回滚 = git revert」？ |
| 5 | Tekton 与 ArgoCD 在闭环中各做哪段？ |
| 6 | selfHeal 实验怎么验证它真的生效？ |

---

> 下一篇：回到 [191 云原生速查表](../191-云原生速查表.md)——上机一页速查。
