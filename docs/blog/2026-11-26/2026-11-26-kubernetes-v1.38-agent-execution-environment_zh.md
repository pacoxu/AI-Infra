---
status: Active
maintainer: pacoxu
date: 2026-11-26
last_updated: 2026-11-30
tags: kubernetes, agent-sandbox, dynamic-containers, dynamic-volumes, isolation, volcano-agentcube, ai-infrastructure
canonical_path: docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md
source_urls:
  - https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5972-dynamic-containers/README.md
  - https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/6395-dynamic-node-local-ephemeral-volumes/README.md
  - https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5419-pod-level-resources-in-place-resize/README.md
  - https://github.com/volcano-sh/agentcube
  - https://github.com/volcano-sh/agentcube/releases/tag/v0.1.0
  - https://community2.cncf.io/events/details/cncf-kcd-hangzhou-presents-kcd-hangzhou-2026/
---

# Kubernetes v1.38 Agent 视角：Pod 成为可复用的执行环境

> 本文融合了《Kubernetes v1.38 Agent 视角解读：Pod 成为可复用的执行环境，沙箱隔离与权限护栏再进一步》和 KCD Hangzhou 2026
> 分享材料，并对照 Kubernetes KEP 与项目上游资料整理。部分能力仍处于提案或 Alpha 阶段；版本状态和项目实现会变化，落地前请以链接中的上游资料为准。

Agent 的执行环境不只是一个“装着代码的 Pod”。它可能要跨多轮调用保留会话状态，
也可能在一次会话里频繁启动短命工具；平台既要让预热资源被快速复用，又要限制谁能注入
容器、卷和凭证。Kubernetes v1.38 的相关提案把这些问题推向 Pod API：Pod 可以逐步成为
有明确配额、可授权变更、可观测的执行信封。

这不是把 Pod 变成任意可变的虚拟机。调度和资源承诺仍由 Kubernetes 控制；工作负载内的快速变化仍需要明确的授权、准入、隔离和容量边界。

## 从沙箱到执行环境：先区分承载模型

KCD Hangzhou 的材料展示了几类常见承载方式，它们解决的问题不同，不能只按冷启动速度排位：

| 承载模型 | 典型形态 | 主要取舍 |
| --- | --- | --- |
| Pod 即沙箱 | 一个 Sandbox 对应一个有状态 Pod，例如 Kubernetes SIG Agent Sandbox | 原生 Kubernetes 生命周期和 RuntimeClass 隔离；高频创建、销毁会增加控制面负担 |
| Actor / Worker | 多个 Agent actor 复用少量 Worker，例如 Agent Substrate | 可复用空闲执行容量并降低 Pod 热路径压力；会引入独立的 actor 状态与调度控制面 |
| microVM | 每个会话一个 VM，或使用 VM 预热池 | Guest 内核边界更强；需要管理镜像、快照、VM 生命周期和资源开销 |
| Wasm | 将受限任务运行在 Wasm runtime | 启动和分发轻量；适用性受系统接口、工具链和运行时能力约束 |

实际系统常组合多层：控制面负责会话身份、路由和策略；Pod 或 Worker 承载工作负载；gVisor、Kata 或 microVM 提供隔离；本机或集群网关约束凭证和出站流量。Agent Sandbox 主要抽象沙箱生命周期与认领，不应被误当作隔离运行时本身。

KCD 材料中的 NVIDIA OpenShell 代表外置策略与凭证治理层，和 Pod / microVM 生命周期项目互补，而非同类替代方案。

## Kubernetes v1.38：从静态 Pod 到受控的动态信封

### Dynamic Containers：在运行中的 Pod 增删主容器

[KEP-5972](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5972-dynamic-containers/README.md)
提出通过 `pods/dynamic` 子资源为运行中的 Pod 增删主容器，并提供只读的
`pods/allocated` 观察已分配状态。目标是让预热 Pod 先完成调度、沙箱、网络和卷准备，
再按需添加短时执行容器，而不是每个工具调用都重新创建 Pod。

这提供了一种两级资源模型：Kubernetes 负责 Pod 的节点放置和粗粒度资源预算；Agent runtime 或其他工作负载管理器在获批的 Pod 边界内安排短时容器。它不是绕过 API Server 的本地执行通道，也不意味着可以任意修改已有容器。

### Dynamic Node-Local Volumes：让工作目录和配置跟随执行容器

[KEP-6395](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/6395-dynamic-node-local-ephemeral-volumes/README.md)
探索通过动态子资源增删节点本地临时卷，包括 `emptyDir`、ConfigMap、Secret、Projected
和 OCI image 卷。对 Agent 来说，这类能力可用于把短期工作区、配置或凭证材料按需挂到
执行环境，而不必为每次变化替换整个 Pod。

卷的动态变更仍受节点分配、挂载和卸载流程约束。请求提交不等于节点已经准备好；自动化应检查分配状态和事件，并处理容量不足、卸载延迟等情况。它也不等同于任意动态 CSI 持久卷管理。

### Pod-level resources 与原地调整

[KEP-5419](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5419-pod-level-resources-in-place-resize/README.md)
将 Pod 级资源边界和原地 Resize 联系起来。对复用执行环境有用之处，是可以在 Pod 资源
信封上表达工作负载预算，并在运行期间调整资源；但最终行为仍受容器资源、`resizePolicy`、
节点可分配容量和 kubelet 状态影响。请求可能处于待处理状态，某些调整也可能触发容器重启。

因此，“Pod 资源可调整”不是超卖许可。平台应同时设置 Pod 与容器级 requests / limits，定义调整失败时的退避和回滚，并把实际分配状态纳入调度与计费。

截至本文整理时，Dynamic Containers 和 Dynamic Node-Local Volumes 均应按 v1.38 目标中的早期能力对待，不能据此推断某一集群已经默认支持。

## 权限护栏必须先于动态能力

动态执行能力扩大了 Pod 可变面，授权和策略不能沿用“创建时检查一次”的假设：

- **显式 API 授权**：只向受信任的控制器或执行面开放 `pods/dynamic` 等子资源。KEP 设计不把该权限默认授予通用 `edit` 角色。
- **准入 fail-closed**：检查 Pod 创建或更新的 admission policy / webhook 也必须覆盖动态子资源；缺少相应策略时应拒绝请求，而不是悄悄绕过校验。
- **最小化凭证暴露**：不要把长期云凭证放进 Agent 容器。优先由集群外控制面或受控代理注入短期凭证，并限制目标服务、路径和有效期。
- **分离策略与隔离**：网络 ACL、MCP 工具授权和凭证遮蔽是能力护栏，不会替代 gVisor、Kata 或 microVM 的内核隔离。
- **收紧 Pod 身份**：限制特权容器、host namespace、危险 capabilities、可写宿主路径及可选择的 RuntimeClass；为动态容器操作设置审计和配额。

无论采用哪种 Sandbox API，都要验证策略覆盖实际数据路径：未经过受控网关的流量、拥有高权限的容器或暴露在 Agent 环境里的长期密钥，都会削弱控制面承诺。

## 休眠 Agent 的升级与恢复

休眠会话并非只有一种状态。升级策略应明确区分：

1. **重建环境**：用新镜像启动新沙箱，再按应用协议恢复会话；适合环境可丢弃、状态外置的 Agent。
2. **保留文件系统状态**：保存 rootfs 可写层，再用新进程或新镜像继续；这不等于保留内存和网络身份。
3. **进程或 VM 快照**：恢复运行时内存状态，可减少重新初始化，但要验证内核、运行时、镜像和快照格式的兼容性。
4. **原地增删容器**：只适用于明确支持动态变更的执行环境；应先验证资源、卷、准入策略和回滚路径。

不要把 rootfs checkpoint、进程内存快照和 Pod 重建统称为“暂停恢复”。每一种方式都需定义升级期间的身份轮换、网络状态、会话一致性和不可恢复时的降级方案。

## Volcano Agent 项目：AgentCube 在栈中的位置

[Volcano AgentCube](https://github.com/volcano-sh/agentcube) 是 Volcano 社区的 Agent / Code
Interpreter 执行平台项目。其首个正式版本
[v0.1.0](https://github.com/volcano-sh/agentcube/releases/tag/v0.1.0) 发布于 2026-04-17；
它不是 Volcano 调度器本身，也不应把 Volcano 项目的 CNCF 毕业状态直接当作 AgentCube
单独的成熟度背书。

AgentCube 的主要组件和路径包括：

- `AgentRuntime` 面向有状态、长会话的 Agent；`CodeInterpreter` 面向更受限的代码执行，并可配置 warm pool。
- Router 以会话 ID 维持请求亲和性；Workload Manager 管理沙箱生命周期、预热认领和过期回收。
- 工作负载可以使用 microVM 沙箱；CodeInterpreter 的预热池通过上游 `agent-sandbox` 的 `SandboxTemplate` / `SandboxClaim` 认领预热 Pod。
- PicoD 在沙箱内提供代码执行与文件操作接口；Router 到 PicoD 的短期 JWT 校验减少对 SSH 和共享长期密钥的依赖。
- 会话状态使用 Redis 或 Valkey 存储。SDK、LangChain 集成和 Dify 插件提供应用接入面。

因此 AgentCube 的位置是 **会话路由 + Kubernetes 工作负载 API + 沙箱生命周期**，而不是
单一的调度插件或隔离运行时。与 SIG Agent Sandbox 的关系是：AgentCube 提供面向 Agent
的更高层入口，并复用其部分 warm-pool 认领原语；RuntimeClass / microVM 才决定底层隔离
边界。v0.1.0 公告也明确 API 仍在积极演进，试用时应固定版本并评估其权限模型、外部状态
依赖、回收策略和升级路径。

## 控制面扩展性：Pod 复用不等于控制面无成本

动态容器和卷变更可能减少 Pod 重建，却会把频繁变化转化为子资源更新、kubelet 状态同步和审计事件。KEP-5972 特别关注短生命周期容器导致的状态转换、API Server 延迟和 etcd 写入压力，并对已移除容器状态设置回收边界。

上线前按真实 churn 负载验证，而非只测 sandbox 创建延迟：

- 记录每会话容器 / 卷变更速率、Pod 状态更新量、API Server p95/p99 延迟和 5xx。
- 观察 kubelet 状态管理、etcd 写入与存储增长，以及 watch 客户端的重连和缓存压力。
- 对 warm pool 设定上限、回收 TTL、并发认领限制和队列退避；避免容量不足时形成无界重试。
- 以 admission 与审计记录确认动态子资源确实受策略覆盖，并测试 API Server 不可用时已有容器的行为。

衡量单位应从“每个 Agent 一个 Pod”扩展到“每个活跃会话的隔离强度、恢复时间、控制面事件量和资源成本”。动态 API 是新的执行原语，不是容量规划的替代品。

## 参考

- [KEP-5972: Dynamic Containers](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5972-dynamic-containers/README.md)
- [KEP-6395: Dynamic Node-Local Ephemeral Volumes](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/6395-dynamic-node-local-ephemeral-volumes/README.md)
- [KEP-5419: Pod-Level Resources In-Place Resize](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/5419-pod-level-resources-in-place-resize/README.md)
- [Volcano AgentCube](https://github.com/volcano-sh/agentcube) and [v0.1.0 release notes](https://github.com/volcano-sh/agentcube/releases/tag/v0.1.0)
- [KCD Hangzhou 2026](https://community2.cncf.io/events/details/cncf-kcd-hangzhou-presents-kcd-hangzhou-2026/)
