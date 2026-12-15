# 122 Tekton 与云原生流水线

> **解决**：K8s 原生 CI 怎么跑——Tekton 的核心对象、最小流水线、与 Jenkins 的差异。  
> **范围**：CI/CD 与 GitOps 分工 · 五个核心 CRD · Task/Pipeline 示例 · 触发方式 · Tekton vs Jenkins · 实操。  
> **口径**：Tekton Pipelines v0.63.0、tkn v0.37.0；镜像构建用 kaniko（无需 Docker daemon）。  
> **更新**：2026-12-15

## 目录

| 节 | 内容 |
|---|---|
| 8.1 | CI/CD 与 GitOps：Tekton 管构建，ArgoCD 管部署 |
| 8.2 | Tekton 特点与五个核心 CRD |
| 8.3 | Task 与 Pipeline 示例 |
| 8.4 | 触发方式与完整链路 |
| 8.5 | Tekton vs Jenkins |
| 8.6 | 实操：第一个 Task 与真实流水线 |
| 8.7 | 坑表 |
| 8.8 | 本章检查清单 |

---

## 8.1 CI/CD 与 GitOps：Tekton 管构建，ArgoCD 管部署

```plain
传统 CI/CD：Jenkins 拉代码 → 构建 → 推集群（push）
GitOps：   CI 构建 + 更新 manifests 仓库 → CD 控制器观察 Git → 拉取部署（pull）
```

GitOps 四原则：**声明式、版本化不可变、自动拉取、持续协调**。  
分工：**Tekton 管 CI（构建镜像并改 manifests 的 tag），ArgoCD 管 CD（部署与漂移纠正）**——原理与 ArgoCD 架构见「CICD」134，部署实操见 123。

## 8.2 Tekton 特点与五个核心 CRD

Tekton 是 K8s 原生 CI/CD 框架（CD Foundation）：**没有常驻服务器**，一切是 CRD；每个 Step 是 Pod 里的一个容器，跑完即销毁。

| CRD | 职责 | 类比 |
|---|---|---|
| Task | 一组有序 Step（拉代码→编译→打镜像） | Jenkins Job |
| TaskRun | Task 的一次执行实例 | Job 的某次运行 |
| Pipeline | 多个 Task 的编排（顺序/并行） | 完整流水线定义 |
| PipelineRun | Pipeline 的执行实例 | 流水线某次构建 |
| Workspace | Task 间共享数据的挂载卷 | workspace 目录 |

## 8.3 Task 与 Pipeline 示例

```yaml
apiVersion: tekton.dev/v1beta1
kind: Task
metadata: { name: build-java-app }
spec:
  params: [{ name: image }]
  workspaces: [{ name: source }]
  steps:
  - name: maven-build
    image: maven:3.8-openjdk-17
    workingDir: $(workspaces.source.path)
    script: mvn -B package -DskipTests
  - name: build-image
    image: gcr.io/kaniko-project/executor:latest
    args:
    - --dockerfile=Dockerfile
    - --destination=$(params.image)
    - --context=$(workspaces.source.path)
---
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata: { name: java-app-pipeline }
spec:
  params: [{ name: repo-url }, { name: image }]
  workspaces: [{ name: shared-data }]
  tasks:
  - name: fetch-source
    taskRef: { name: git-clone }
    workspaces: [{ name: output, workspace: shared-data }]
    params: [{ name: url, value: $(params.repo-url) }]
  - name: build-and-push
    taskRef: { name: build-java-app }
    runAfter: [fetch-source]
    workspaces: [{ name: source, workspace: shared-data }]
    params: [{ name: image, value: $(params.image) }]
```

## 8.4 触发方式与完整链路

- 手动：`kubectl create -f pipelinerun.yaml` 或 `tkn pipeline start`。
- 自动：**Tekton Triggers** 监听 GitHub/GitLab webhook → 校验 secret → 创建 PipelineRun。
- 完整链路：Git push → Trigger → Pipeline（构建镜像推仓库）→ 一个 Task 执行 `kustomize edit set image` 并 push manifests 仓库 → ArgoCD 检测变化自动部署（123）。

## 8.5 Tekton vs Jenkins

| 维度 | Jenkins | Tekton |
|---|---|---|
| 形态 | 独立服务器（单点） | 无服务器，CRD 跑在 K8s |
| 扩容 | 手工管理 Agent | 每个 Step 天然是 Pod，自动调度 |
| 复用 | 共享库（Groovy，黑盒） | Task 可 YAML 复用/版本化 |
| 状态 | 插件多、维护重 | 声明式，GitOps 友好 |

## 8.6 实操：第一个 Task 与真实流水线

```bash
# 安装 Pipelines 与 tkn CLI
kubectl apply -f https://github.com/tektoncd/pipeline/releases/download/v0.63.0/release.yaml
kubectl -n tekton-pipelines get pods -w

# 最小 Task：两个 Step，各一个容器
cat > hello-task.yaml <<'EOF'
apiVersion: tekton.dev/v1beta1
kind: Task
metadata: { name: hello-task }
spec:
  steps:
  - name: say-hello
    image: busybox:1.36
    script: |
      echo "Hello Tekton! $(date)"
      echo "运行在: $(uname -n)"
  - name: second-step
    image: busybox:1.36
    script: ls /
EOF
kubectl apply -f hello-task.yaml

kubectl create -f - <<'EOF'
apiVersion: tekton.dev/v1beta1
kind: TaskRun
metadata: { generateName: hello-run- }
spec:
  taskRef: { name: hello-task }
EOF

kubectl get taskruns -w                         # 预期 Succeeded
kubectl logs -f <hello-run-pod>                 # 两个 Step 输出
kubectl get pod <hello-run-pod> -o jsonpath='{.spec.containers[*].name}'
# 容器 = 每个 Step 一个容器 + step 控制器侧容器

# 真实流水线：装官方 git-clone，Workspace 用 PVC（volumeClaimTemplate）
kubectl apply -f https://raw.githubusercontent.com/tektoncd/catalog/main/task/git-clone/0.9/git-clone.yaml
kubectl create -f - <<'EOF'
apiVersion: tekton.dev/v1beta1
kind: PipelineRun
metadata: { generateName: clone-build- }
spec:
  pipelineSpec:
    params: [{ name: repo-url }]
    workspaces: [{ name: shared-data }]
    tasks:
    - name: fetch
      taskRef: { name: git-clone }
      params: [{ name: url, value: $(params.repo-url) }]
      workspaces: [{ name: output, workspace: shared-data }]
    - name: inspect
      runAfter: [fetch]
      taskRef: { name: hello-task }
      workspaces: [{ name: source, workspace: shared-data }]
  workspaces:
  - name: shared-data
    volumeClaimTemplate:
      spec: { accessModes: [ReadWriteOnce], resources: { requests: { storage: 1Gi } } }
  params:
  - name: repo-url
    value: https://github.com/tektoncd/catalog.git
EOF
tkn pipelinerun logs -f

kubectl delete taskruns --all && kubectl delete pipelineruns --all
```

## 8.7 坑表

| # | 坑 | 原因 | 解 |
|---|---|---|---|
| 1 | 非 root 无法跑 maven/kaniko | 镜像默认用户与权限 | 按镜像要求设 `securityContext.runAsUser` 或换镜像 |
| 2 | 不同 Task 读不到 clone 的代码 | 未共享 Workspace | 同一 Workspace 挂到各 Task 的 input/output |
| 3 | TaskRun 一直 Pending | PVC 未绑定 / StorageClass 不存在 | 查 PVC 事件，学习环境可用 emptyDir |
| 4 | Step 改了环境变量下个 Step 看不到 | 每个 Step 是独立容器 | 共享数据用 Workspace 文件 |
| 5 | 推送镜像 401 | 镜像仓库凭据未挂载 | 把 registry Secret 绑定到 ServiceAccount 的 imagePullSecrets/push secret |

## 8.8 本章检查清单

| # | 问题 |
|---|---|
| 1 | GitOps 下 Tekton 与 ArgoCD 的职责边界是什么？ |
| 2 | Task/TaskRun/Pipeline/PipelineRun/Workspace 各是什么？ |
| 3 | 为什么 Tekton 不需要常驻服务器？ |
| 4 | Workspace 解决什么问题？ |
| 5 | Triggers 的触发流程是什么？ |
| 6 | Tekton 与 Jenkins 的四个差异？ |

---

> 下一篇：《123 ArgoCD 实战与全家桶闭环》——发布=改 Git，回滚=git revert。
