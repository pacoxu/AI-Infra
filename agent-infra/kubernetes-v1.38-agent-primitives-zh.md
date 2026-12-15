---
status: Active
maintainer: pacoxu
date: 2026-12-14
last_updated: 2026-12-14
tags: kubernetes-v1.38, agent-infra, dynamic-containers, agent-sandbox, agent-substrate, openshell, sandbox-isolation, workload-identity, conditional-authorization, ai-coding, ai-infrastructure
canonical_path: agent-infra/kubernetes-v1.38-agent-primitives-zh.md
source_urls:
  - https://github.com/DaoCloud-OpenSource/docs/blob/main/kubernetes/sig-release/v1.38/agent.md
  - https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/README.md
  - https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1
  - https://github.com/cncf/maintainer-summit/discussions/126
  - https://github.com/cncf/toc/issues/1746
  - https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf-open-governance-to-secure-agentic-ai/
  - https://openclaw.ai/blog/introducing-openclaw
  - https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/
  - https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/
  - https://www.bilibili.com/video/BV1UekozeEU8/
---

# Kubernetes v1.38 与 Agent：从「能跑」到「一等公民」

> **注意：** 本文部分内容由 AI 辅助整理，主体基于 DaoCloud 开源团队文章
> [《Kubernetes v1.38 本周发布：Agent 正在成为一等公民》][daocloud-v138]，
> 按本仓库结构重组并补充了校正和速查表，不是原文转载。
> 门控阶段与默认值已对照 [`v1.38.0-rc.1`][rc1] 源码核对，项目版本截至 2026-12-14。
> v1.38.0 计划 2026-12-16 发布，正式版仍可能变化，请以 CHANGELOG 为准。

配套演讲：KCD 杭州主会场《从 agent-sandbox 1.0 到 Dynamic Containers：Agent 正在成为 K8s 一等公民》，
[Bilibili 录像][kcd-video]；会议笔记见 [KCD 杭州 2026 Agent Infra](./kcd-hangzhou-2026-agent-infra-zh.md)。

## 2026：Agent 从应用变成基础设施

### 时间线

| 时间 | 事件 | 说明 |
| --- | --- | --- |
| 2025-04 | OpenAI Codex CLI 开源 | `openai/codex` 仓库创建于 2025-04-13，Coding Agent 进入终端 |
| 2025-11 | Clawd 诞生 | 后改名 Moltbot，再改名 OpenClaw |
| 2026-01-29 | [OpenClaw 正式发布][openclaw] | 官方称一周内超过 10 万 GitHub star、200 万访问；俗称「龙虾」爆火 |
| 2026-04-22 | [Google Cloud Next][google-75] | Pichai：Google 75% 的新代码由 AI 生成并经工程师批准，去年秋天为 50% |
| 2026-08-28 | agent-sandbox v1.0.0 | Kubernetes SIG Apps 子项目，API 为 v1beta1 |
| 2026-10-28 | [GitHub Octoverse 2026][octoverse] | 2026-09 超过 40% 的 PR 由 Agent 起草首稿（3 月为 17%） |
| 2026-11 | KubeCon 北美（盐湖城） | 新设 AI 推理 + Agentic 赛道，主会 174 场占 45 场（约 26%） |
| 2026-11 | CNCF 项目集中落地 | Substrate、gVisor、OpenShell 进入 CNCF Sandbox，KubeVirt 毕业 |
| 2026-12-16 | Kubernetes v1.38（计划） | Dynamic Containers 等 Agent 相关原语以 Alpha 合入 |

Octoverse 同时给出：55% 的 Copilot 月活用户在用 Agent 功能，Copilot cloud agent 用量同比增长 230%。

### 2026 算不算「Agent 元年」？

取决于「元年」指什么：

- **产品元年：2025 更常被这样称呼。** Codex CLI、Claude Code 等 Coding Agent 出现，MCP 被广泛采用，
  业界普遍把 2025 称为 Agent 元年。
- **基础设施元年：2026 更贴切。** 2026 年 Agent 从开发者手里的工具，变成平台要承载的生产负载：
  OpenClaw 让个人 Agent 出圈；Google 75% 的新代码由 AI 生成，GitHub 上超过 40% 的 PR 由 Agent 起草首稿；
  CNCF 和 Kubernetes 开始为 Agent 补项目和原语。

一句话：2025 年 Agent「能用」，2026 年 Agent「上生产、进基础设施」。

## 四层项目全景

DaoCloud 原文把相关项目分成四层。完整方案通常是组合，比如
agent-sandbox（生命周期）+ gVisor（隔离）+ AI Gateway 或 OpenShell（策略）。

| 层 | 回答的问题 | 代表项目（2026-12-14） |
| --- | --- | --- |
| 策略与治理 | 谁可以调用什么，凭证放哪 | [OpenShell][openshell]（NVIDIA 发起，2026-11 进入 [CNCF Sandbox][openshell-cncf]，Red Hat、Docker、Canonical 共同维护）、AI Gateway |
| 生命周期 | 沙箱怎么创建、预热、认领、回收 | [agent-sandbox][agent-sandbox] v1.0.14、[OpenKruise Agents][kruise-agents] v0.6.0、[Volcano AgentCube][agentcube] v0.1.0 |
| 密度与状态 | 九成时间空闲的会话，状态放哪、多快恢复 | [Agent Substrate][substrate] v1.1.0（CNCF Sandbox） |
| 隔离 | 不可信代码跑在什么边界里 | gVisor（2026-11 捐赠 CNCF）、Kata Containers、KubeVirt（2026-11-10 毕业） |

相对原文的更新：

- agent-sandbox 原文写 v1.0.12，2026-12-10 已发布 v1.0.14。
- Substrate 在 2026-12-15（UTC）发布 v1.1.0：Actor 网络支持 IPv6，出口支持 WebSocket、
  RFC 8693 token exchange、HTTPS 客户端证书注入和自定义 CA，升级 Kata 4.4.0 与 gVisor，
  预览 ExternalVolumes 和快照。破坏性变更：WorkerPool 的 NetworkPolicy 出口只放行 `atenet-egress` 和 DNS。
- OpenShell 仓库已迁到 [`ai-openshell/openshell`][openshell]，`NVIDIA/OpenShell` 会重定向过去。

CNCF TAG Workloads Foundation 的 [Distributed Agentic Systems（DAS）倡议][das] 在把这些模式写成厂商中立的参考，
原文称 v0.1 目标在 2027 年 3 月之前。

各项目的详细对比见 [Agent 沙箱项目全景（2026-11）](./sandbox-landscape-2026-11-zh.md) 和
[Agent 沙箱控制面（2026-10）](./sandbox-control-planes-zh.md)。

## Agent 不是微服务

KubeCon 北美同场活动的分享《Agents Are Not Microservices》指出，Kubernetes 给微服务的默认假设被 Agent 打破：

| 维度 | 微服务 | Agent |
| --- | --- | --- |
| 状态 | 无状态，副本随时可替换 | 带记忆和身份的长会话 |
| 时间分布 | 请求短，持续占用 CPU | 大部分时间在等模型和工具 |
| 重试 | 便宜，通常幂等 | 中断会丢任务，重试可能重复执行昂贵或有副作用的操作 |
| 健康判断 | 探针和 CPU 就够 | 「没报错」不代表结果正确 |

## 六个平台难题与 v1.38 对应

| 难题 | 现象 | v1.38 相关原语 | 生态里的做法 |
| --- | --- | --- | --- |
| 冷启动 | 调度、拉镜像、初始化加起来是秒级 | KEP-5972、KEP-6395 | 预热池（SandboxWarmPool） |
| 密度与空闲 | 会话 90%–95% 以上时间空闲；希望单机 500–1000+ 微沙箱，传统约 110 Pod/节点 | Pod 级资源 GA、KEP-5474 | Substrate 把会话当 Actor，只让 K8s 管 Worker Pod |
| 状态与升级 | 改 image 要重建容器，可写层（包、工作区、记忆）随之丢失 | KEP-5972 替换执行容器 | OpenKruise Agents 的 Recreate 与 CheckpointRestore |
| 不可信代码 | Coding Agent 要构建镜像、跑测试容器，过去只能给 `privileged` | KEP-6313、6063、6061、5474、5714；user namespaces（v1.36 GA） | gVisor、Kata、KubeVirt |
| 身份与凭证 | 今年最受关注的四起 Agent 逃逸都出在被授予的能力上，而非突破隔离 | KEP-6283、ML-DSA；kuberc、KEP-4006、KEP-5681、KEP-5793 | 凭证不进沙箱，由出口网关注入，网络默认拒绝 |
| 控制面压力 | 沙箱高频创建销毁，写入和 watch 事件压到 API Server 与 etcd | WatchList GA、KEP-5866、KEP-5958 等 | Substrate 把高频 Actor 状态放进 PostgreSQL |

密度数字来自 Maintainer Summit 的需求陈述，不是实测；逃逸事件的说法来自 WasmCloud 维护者的演讲。

这些难题最后都落到 Pod 的设计上。Dawn Chen（SIG Node）与 Antonio Ojea（SIG Network）在 Maintainer Summit 发起的
[讨论 #126][summit-126]（Evolving Kubernetes for Agentic Workloads）提出两级控制：
Kubernetes 像内核，管放置、资源信封和安全边界；框架像用户态，在信封里处理高频操作。
讨论还没有结论，v1.38 是上游朝这个方向补原语的第一步。

## 「Pod 创建后不可变」正在被打破

| KEP | 能力 | 阶段 |
| --- | --- | --- |
| [KEP-277](https://kep.k8s.io/277) | Ephemeral Containers：往运行中的 Pod 加调试容器 | v1.25 GA |
| [KEP-1287](https://kep.k8s.io/1287) | 原地调整 CPU 和内存，是否重启看 `resizePolicy` | v1.35 GA |
| [KEP-5307](https://kep.k8s.io/5307) | 容器级重启规则 | v1.34 Alpha，v1.35 Beta |
| [KEP-5532](https://kep.k8s.io/5532) | 容器退出时原地重启全部容器 | v1.35 Alpha，v1.36 Beta |
| [KEP-2837](https://kep.k8s.io/2837) | Pod 级资源：给 Pod 一个总预算 | v1.38 GA |
| [KEP-5972](https://kep.k8s.io/5972) | Dynamic Containers：在预热好的 Pod 里增删主容器 | v1.38 Alpha |

## v1.38 Agent 相关 KEP 速查表

阶段和默认值来自 `v1.38.0-rc.1` 的 `pkg/features`、`k8s.io/apiserver`、`k8s.io/client-go` 和
`k8s.io/controller-manager` 的门控定义。

| KEP | 能力 | 门控 | rc.1 阶段 / 默认 | 前置与注意 |
| --- | --- | --- | --- | --- |
| [5972](https://kep.k8s.io/5972) | `pods/dynamic` 增删主容器，只读 `pods/allocated` | `DynamicContainers` | Alpha / 关 | kube-apiserver 和 kubelet 都要开；需显式授予 `pods/dynamic` 的 update |
| [6395](https://kep.k8s.io/6395) | 动态 node-local 临时卷 | `DynamicNodeLocalEphemeralVolumes` | Alpha / 关 | 新卷只能由新加入的容器挂载 |
| [2837](https://kep.k8s.io/2837) | Pod 级资源 `spec.resources` | `PodLevelResources` | GA / 锁定开 | — |
| [5419](https://kep.k8s.io/5419) | Pod 级原地调整 | `InPlacePodLevelResourcesVerticalScaling` | GA / 锁定开 | 仅 cgroup v2；不能改变 QoS |
| [6313](https://kep.k8s.io/6313) | `spec.podNetwork: Isolated` | `NetworkIsolatedPods` | Alpha / 关 | 运行时需上报 CRI `pod_network_isolated`；只能用 exec 探针 |
| [6063](https://kep.k8s.io/6063) | Pod 级 `limits.pids` | `PerPodPIDLimit` | Alpha / 关 | cgroup v2；取 Pod 值与节点 `podPidsLimit` 的较小者 |
| [6061](https://kep.k8s.io/6061) | 从 OCI 仓库分发 seccomp profile | `SecurityProfileOCI` | Alpha / 关 | 需运行时支持 |
| [5474](https://kep.k8s.io/5474) | 非特权容器可写 cgroup | `CgroupOptions` | Alpha / 关 | cgroup v2；节点 `status.declaredFeatures` 需含 `CgroupOptions` |
| [5714](https://kep.k8s.io/5714) | 容器级 `hostCgroupNamespace` | `CgroupNamespacesSupport` | Alpha / 关 | `hostUsers: false` 时不能设为 `true` |
| [6283](https://kep.k8s.io/6283) | `kubernetes.io/service-serving` 签名者；集群级信任 kube-apiserver | `KubeServingCertificatesSigner`、`KubeAPIServerWorkloadsTrust` | Alpha / 关 | 依赖 v1.37 GA 的 Pod 证书与 ClusterTrustBundle |
| — | ML-DSA 签名的 Pod 证书、CSR、SA token | `PodCertificateMLDSA`、`CertificateSigningRequestMLDSA`、`ServiceAccountTokenMLDSA` | Beta / 开（兼容版本 1.38） | 不会自动切换现有证书或 token 的算法 |
| [3104](https://kep.k8s.io/3104) | kuberc `credentialPluginPolicy` | 无（kubectl 配置） | GA | 客户端配置，不是安全边界 |
| [4006](https://kep.k8s.io/4006) | WebSocket exec / attach 需要 `create` | `AuthorizePodWebsocketUpgradeCreatePermission` | GA / 锁定开 | 检查只给了 `get` 的 RBAC |
| [5681](https://kep.k8s.io/5681) | 条件授权 | `ConditionalAuthorization` | Alpha / 关 | 需支持条件的 webhook 授权器和 `AuthorizationConditionsEnforcer` 准入插件 |
| [5793](https://kep.k8s.io/5793) | 基于清单文件的准入配置，v1.38 新增 `staticOrder` | `ManifestBasedAdmissionControlConfig` | Beta / 开（v1.37 起） | 降级前删除 `staticOrder` |
| [3157](https://kep.k8s.io/3157) | WatchList | `WatchList` | GA / 锁定开 | — |
| [5866](https://kep.k8s.io/5866) | 服务端分片 List/Watch | `ShardedListAndWatch` | Beta / 开 | v1.36 Alpha |
| [5958](https://kep.k8s.io/5958) | 客户端不接收 `managedFields` | `ManagedFieldsOptOut`、`ManagedFieldsOptOutClient` | Alpha / 关 | — |
| [6268](https://kep.k8s.io/6268) | watch cache 暂停并恢复慢 watcher | `WatchCacheStallResume` | Beta / 开 | 原文写作 Alpha，rc.1 中直接以 Beta 引入 |
| [6264](https://kep.k8s.io/6264) | etcd 对象压缩 | 未见独立门控 | Alpha | 已进入 v1.38 code freeze 跟踪 |
| [6315](https://kep.k8s.io/6315) | kube-apiserver 加权负载均衡 | `RequestCostAggregation` | Alpha / 关 | — |
| [6361](https://kep.k8s.io/6361) | 控制器 Leader Election 恢复 | `LeaderElectionRecovery` | Alpha / 关 | controller-manager 门控 |
| [5825](https://kep.k8s.io/5825) | CRI List 流式接口 | `CRIListStreaming` | Beta / 开 | 只解除 16 MB 消息上限，不降低 kubelet 总内存 |

## 可复用的执行环境

### Dynamic Containers（KEP-5972，Alpha）

KEP-5972 把调度、初始化和执行解耦：Pod 先调度好、初始化好，需要执行任务时再放容器进去，用完再拿掉。

- **API：** `pods/dynamic` 一次请求增删主容器，可同时调整资源；只读的 `pods/allocated` 返回 kubelet 实际分配的 spec。
  已添加、尚未被 kubelet 分配的容器状态为 `Waiting`，reason 为 `Unallocated`。
- **场景：** Agent warm pool、Ray 与 Slurm 把 Pod 当资源预算再细分、原地升级 sidecar。
  KEP 的长期目标是从请求到代码开始执行在 100 ms 以内，这是目标，不是实测。
- **限制：** 只能增删主容器；Pod 必须 Running 且完成初始化；不能改变 QoS；
  不允许特权容器和 hostPort；不支持 Windows 和开启 swap 的 Pod；同名容器要等前一个完全移除后才能复用。
- **权限：** 默认的 `admin`、`edit`、`view` 角色都不含 `pods/dynamic` 的 update。

一个 warm pool 大致这样工作：

```mermaid
sequenceDiagram
    participant C as 沙箱控制器
    participant A as kube-apiserver
    participant K as kubelet
    C->>A: 预建 Pod：supervisor 容器 + Pod 级资源预算
    Note over C,K: 新会话到来
    C->>A: pods/dynamic 加入执行容器和会话卷
    A-->>K: kubelet watch 到新的期望 spec
    K->>K: 分配资源并启动执行容器
    C->>A: 读 pods/allocated 确认分配结果
    Note over C,K: 会话结束
    C->>A: pods/dynamic 移除执行容器和卷，Pod 回池
```

同一个 Pod 内的容器默认共享网络和 IPC 命名空间，`pods/dynamic` 不会给每个容器建立租户隔离边界。
多租户场景仍应按租户分 Pod，并叠加 RuntimeClass 等隔离手段。

**准入：** 只匹配 `pods` 的 webhook 或准入策略不会自动匹配 `pods/dynamic`。
v1.38 合入了 `pods/dynamic` 的准入覆盖（kubernetes/kubernetes#143715）：
某个准入控制器或策略会处理普通 Pod 创建 / 更新、却没有覆盖动态子资源时，动态请求被拒绝，而不是绕过校验。
通用的 API Server 准入覆盖（kubernetes/kubernetes#142810）仍 open，里程碑为 v1.39。
所以仍应显式把 `pods/dynamic` 加进匹配规则，并验证 namespace 与 object selector 条件下的行为。

### 动态 node-local 临时卷（KEP-6395，Alpha）

通过同一个 `/dynamic` 子资源增删 `emptyDir`、`configMap`、`secret`、`projected` 和 OCI `image` 卷。
典型用法：`emptyDir` 做会话工作目录，`secret` 或 `projected` 放本次会话的凭据和配置，
`image` 卷把打包成 OCI 镜像的工具或技能只读挂进来。
首个 Alpha 不能修改已有容器的 `volumeMounts`，新卷只能由新加入的容器挂载。

### Pod 级资源与原地调整（KEP-2837、KEP-5419，GA）

动态容器共享 Pod 的总预算。用 `spec.resources` 设置整个沙箱的 CPU、内存和 hugepages 上限；
工具需要更多资源时，通过 `pods/resize` 或在 `pods/dynamic` 请求里一起原地调整，不必重建 Pod。

## 隔离

隔离的基础仍是 RuntimeClass（gVisor、Kata 等）和 user namespaces（v1.36 GA，`hostUsers: false`）。
v1.38 在此之上补了几项，都是 Alpha，且大多依赖 CRI 与运行时支持：

- **网络隔离 Pod（KEP-6313）：** Pod 只有 loopback，没有 Pod IP，永远不会被选进 Service，
  不能用 hostPort 和依赖网络的探针。适合纯计算的代码解释器，也不再依赖 CNI 实现的 NetworkPolicy。
  需要专用网络（比如只走 RDMA）时，可再通过 DRA 等方式提供非默认网络。
- **Pod 级 PID 上限（KEP-6063）：** 防止 fork 炸弹把节点跑满；只能设 `limits.pids`，设 `requests.pids` 会被拒绝。
  KEP 动机直接点名了 Agent Sandbox。
- **OCI seccomp profile（KEP-6061）：** 把 seccomp profile 当 OCI 制品分发，不必预先放到每个节点。
- **可写 cgroup（KEP-5474）：** `securityContext.cgroupOptions.mountMode: ReadWrite` 让非特权容器管理自己的 cgroup 子树，
  内核 `nsdelegate` 保证不越界。Substrate 现在把每个 Actor 放进 Worker Pod 的子 cgroup，这让方案更原生。
- **cgroup namespace（KEP-5714）：** 容器级 `hostCgroupNamespace`，让特权 Pod（比如 BuildKit）也能隔离 cgroup namespace。
  与 `mountMode: ReadWrite` 同用时，除非是特权容器，否则不能设为 `true`。

加上 rootless kubelet（v1.37 Beta），为了在沙箱里构建镜像、跑容器而开 `privileged` 的情况会越来越少。

下面的 Pod 把几项组合在一起，仅作示意，需要开启对应门控并由运行时支持，未在真实集群验证：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: code-runner
spec:
  automountServiceAccountToken: false  # 沙箱默认不拿集群凭据
  hostUsers: false                     # user namespaces，v1.36 GA
  podNetwork: Isolated                 # KEP-6313，Alpha
  resources:                           # Pod 级资源，v1.38 GA
    limits:
      cpu: "2"
      memory: 4Gi
      pids: "512"                      # KEP-6063，Alpha
  containers:
  - name: runner
    image: python:3.13-slim
    command: ["sleep", "infinity"]
```

## 身份与信任

Agent 调用集群内 MCP Server、模型网关和向量库，需要可验证的身份和可信的 TLS。
Pod 证书（KEP-4317）和 ClusterTrustBundle（KEP-3257）在 v1.37 GA，Pod 可通过 projected 卷拿到 X.509 证书做 mTLS。
v1.38 的 KEP-6283（Alpha）继续补齐：

- `kubernetes.io/service-serving` 签名者自动为 Pod 签发服务端证书，DNS SAN 可以是 Pod 或其 Service 的 FQDN。
- `KubeAPIServerWorkloadsTrust` 可用集群级 ClusterTrustBundle 作为 Pod 内 kube-apiserver 证书的信任来源，
  不再依赖分发到每个命名空间的 ConfigMap。
- 三个 ML-DSA 门控为后量子签名做准备，但不会自动切换现有证书或 token 的签名算法。

身份的另一面是「不该有的凭证不要给」：agent-sandbox 控制器在未显式设置时把 `automountServiceAccountToken` 设为 `false`。
这和 OpenShell、Substrate「凭证不进沙箱、由出口网关注入」的思路一致。

## 权限与护栏

运维、SRE 和 Coding Agent 经常直接调用 kubectl 或 Kubernetes API。模型的行为没法保证，护栏要由集群强制执行，不能靠 prompt。

- **kuberc（KEP-3104，GA）：** 限制 kubectl 能执行的凭证插件，防止不可信 kubeconfig 的 `exec` 成为代码执行入口。
  `credentialPluginPolicy` 可选 `AllowAll`（默认）、`DenyAll`、`Allowlist`；`v1` 的 allowlist 条目用 `command`，不再支持 `name`。
  路径默认 `~/.kube/kuberc`，可用 `--kuberc` 或 `KUBERC` 指定，`KUBERC=off` 临时禁用。它是客户端配置，不是安全边界。
- **exec / attach 需要 `create`（KEP-4006，GA）：** WebSocket 发起的 `pods/exec`、`pods/attach` 需要子资源的 `create` 权限，
  且不能再关闭这项检查。升级前检查只给了 `get` 的角色。
- **条件授权（KEP-5681，Alpha）：** 授权器可以返回 `Conditional` 和一组条件，在验证准入阶段基于新旧对象计算，
  比如只允许 Agent 的 ServiceAccount 更新带指定标签的 Deployment。
  `kubectl auth can-i` 能看到条件，树外授权器通过 `AuthorizationConditionsReview` 计算条件。
  它只作用于会进入准入阶段的请求（create、update、patch、delete、connect），不给读取请求加字段级限制。
- **基于清单的准入配置（KEP-5793，v1.37 起 Beta）：** kube-apiserver 从 `staticManifestsDir` 加载 webhook 和策略，
  这些策略不能通过 API 修改或绕过。Agent 即使拿到较大权限，也删不掉「禁止特权容器」「禁止 hostPath」这类底线。
  v1.38 新增 `staticOrder`（`StaticFirst` 默认、`StaticLast`、`ByName`），降级到 v1.37 前要删掉，否则 kube-apiserver 无法启动。

## 控制面与节点

强化学习一次要起上千个沙箱，每个都是 Pod 的话，etcd、API Server 和子网 IP 都会吃紧：

- **WatchList（KEP-3157，GA）：** informer 用流式 watch 取初始数据，不再依赖分页 LIST，降低 kube-apiserver 内存峰值。
- **服务端分片 List/Watch（KEP-5866，Beta）：** 控制器副本只订阅自己的分片，沙箱控制器这类高事件量控制器可以水平扩展。
- **managedFields opt-out（KEP-5958，Alpha）：** 客户端可不接收 `metadata.managedFields`，
  kube-controller-manager 和 kube-scheduler 的 informer 已接入。
- **其他：** KEP-6268 慢 watcher 暂停与恢复（rc.1 为 Beta）、KEP-6264 etcd 对象压缩、
  KEP-6315 kube-apiserver 加权负载均衡、KEP-6361 控制器 Leader Election 恢复。
- **CRI List 流式接口（KEP-5825，Beta）：** 单节点上万容器时 List 响应可能超过 16 MB 的 gRPC 上限，
  流式 RPC 逐条返回。kubelet 仍会收集全部结果，所以不等于降低 kubelet 总内存。

## 落地检查清单

1. Alpha 能力先在测试集群验证，不直接上生产。
2. 按需在 kube-apiserver 和 kubelet 上开启 `DynamicContainers`、`DynamicNodeLocalEphemeralVolumes`。
3. 确认容器运行时支持 `pod_network_isolated`、`CgroupOptions` 声明和 OCI seccomp profile。
4. 只给沙箱控制器的 ServiceAccount 授予 `pods/dynamic` 的 update；审计 `pods/exec` 与 `pods/attach` 的 `create`。
5. 把 `pods/dynamic` 加进 webhook 和 ValidatingAdmissionPolicy 的匹配规则。
6. 沙箱 Pod 默认 `automountServiceAccountToken: false`，凭证由出口网关注入。
7. 把底线策略放进 `staticManifestsDir`；降级前删除 `staticOrder`。
8. 高密度节点关注 `CRIListStreaming`，高事件量控制器评估分片 List/Watch。

## 相关文档

- [AI Agent Platforms and Frameworks](./README.md)：本目录总览
- [生产级 Agent Infra：9 层 + 4 个横切能力](./ai-agent-infra-9-layers-zh.md)
- [Agent 沙箱项目全景（2026-11）](./sandbox-landscape-2026-11-zh.md)
- [Agent 沙箱控制面（2026-10）](./sandbox-control-planes-zh.md)
- [KCD 杭州 2026 Agent Infra](./kcd-hangzhou-2026-agent-infra-zh.md)
- [Kubernetes v1.38 Agent 视角（2026-11 快照）](../docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)
- [KEP-5972 Dynamic Containers](../docs/blog/2026-09-17/2026-09-17-kep-5972-dynamic-containers_zh.md)
- [Agent 沙盒十个月](../docs/blog/2026-09-30/2026-09-30-agent-sandbox-k8s-ecosystem-update_zh.md)
- [Kubernetes 隔离](../docs/kubernetes/isolation.md)

## 参考

- [DaoCloud：Kubernetes v1.38 本周发布：Agent 正在成为一等公民][daocloud-v138]
- [Kubernetes v1.38 发布日程](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/README.md)
- [Kubernetes v1.38.0-rc.1][rc1]
- [Maintainer Summit 讨论 #126：Evolving Kubernetes for Agentic Workloads][summit-126]
- [CNCF TOC：Cloud-Native Foundations for Distributed Agentic Systems][das]
- [CNCF：Welcoming OpenShell to the CNCF][openshell-cncf]
- [CNCF：KubeVirt 毕业](https://www.cncf.io/announcements/2026/11/10/cloud-native-computing-foundation-announces-kubevirt-graduation/)
- [Introducing OpenClaw][openclaw]
- [Sundar Pichai at Google Cloud Next 2026][google-75]
- [GitHub Octoverse 2026][octoverse]

[daocloud-v138]: https://github.com/DaoCloud-OpenSource/docs/blob/main/kubernetes/sig-release/v1.38/agent.md
[rc1]: https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1
[kcd-video]: https://www.bilibili.com/video/BV1UekozeEU8/
[openclaw]: https://openclaw.ai/blog/introducing-openclaw
[google-75]: https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/
[octoverse]: https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/
[openshell]: https://github.com/ai-openshell/openshell
[openshell-cncf]: https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf-open-governance-to-secure-agentic-ai/
[agent-sandbox]: https://github.com/kubernetes-sigs/agent-sandbox
[kruise-agents]: https://github.com/openkruise/agents
[agentcube]: https://github.com/volcano-sh/agentcube
[substrate]: https://github.com/agent-substrate/substrate
[das]: https://github.com/cncf/toc/issues/1746
[summit-126]: https://github.com/cncf/maintainer-summit/discussions/126
