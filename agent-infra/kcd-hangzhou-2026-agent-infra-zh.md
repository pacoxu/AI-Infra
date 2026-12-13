---
status: Active
maintainer: pacoxu
date: 2026-12-08
last_updated: 2026-12-12
tags: kcd-hangzhou, agent-infra, agent-sandbox, checkpoint-restore, kata, kvm-cow, juicefs, k3k, egress, supernode, multi-cluster, ai-infrastructure
canonical_path: agent-infra/kcd-hangzhou-2026-agent-infra-zh.md
source_urls:
  - https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra
  - https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/Keynotes
  - https://github.com/kubernetes-sigs/agent-sandbox
  - https://github.com/openkruise/agents
  - https://github.com/juicedata/juicefs
  - https://github.com/agent-substrate/substrate
  - https://github.com/ai-openshell/openshell
  - https://gitcode.com/openFuyao/SandboxSched
  - https://kep.k8s.io/5972
  - https://github.com/cncf/toc/blob/main/tags/tag-workloads-foundation/
---

# KCD Hangzhou 2026 Agent Infra 专场速览

> **注意：** 本文部分内容由 AI 辅助整理。数字均取自讲者幻灯片，默认是厂商自报或设计目标，
> 不是本仓库复现的结果；条件缺失的会明确写出。幻灯片之外的补充内容标注为「（补充）」。
> 使用前请对照上游仓库核实。

KCD Hangzhou 2026（2026-11-28）的 Agent Infra 专场共 7 个议题（Agent-01 至 Agent-07），
另有两个主题演讲与此相关：Keynote-02（招商银行，Agentic RL 到 Agent Infra）和
Keynote-05（agent-sandbox 1.0 到 Dynamic Containers）。
本文按「平台工程师要带走什么」整理，不逐页复述。幻灯片原件见文末[参考](#参考)。

读这批材料时先分清两类数字：讲者给出了测试条件的实测值（很少），和只有设计意图的占位符或预期值（很多）。
后者在对应议题里逐项标出，不要当成结果引用。

## 先说结论

1. **沙箱的重点从「启动快」移到「可暂停、可恢复，并带着数据、网络和隔离边界一起走」。**
   Agent-02（Kata Pod 级 C/R）、Agent-07（Duma 快照与内存共享）、Agent-05（快照模板与缓存池化）、
   Agent-06（数据随沙箱按需挂载）、Keynote-02（CubeSandbox 从快照恢复）都在回答同一件事：
   Agent 空闲时释放算力，来请求时恢复原来的现场。
2. **内存是超分的瓶颈，三条路线解决的是不同问题。**
   Agent-07 给出的生产配比是 CPU : Memory = 1 : 10，所以用 KVM COW 在 VM 之间共享只读快照页（降物理内存）；
   Agent-02 做的是单个 Sandbox 的 VM 快照加上 Suspend/Resume 语义，快照去重与共享被它自己列为待补短板；
   Pod 级 C/R 还要面对「恢复 VM 不等于恢复一个可管理的 Sandbox」，需要身份重绑定和任务接管。
   细节见[对比表](#对比沙箱快照与恢复的几条路线)。
3. **身份、凭证和出网治理正在变成沙箱旁边的独立控制面。**
   Agent-03（出口网关、动态 MITM、JA4 指纹）、Agent-06（按沙箱签发最小权限短期凭证）、
   Keynote-02（Auth Center 决策、Tool Gateway 执行、`task_id` / `action_id` 审计）
   都把「凭证不留在沙箱里、每次调用可审计」放在运行时隔离之外。
   与 [Agent 沙箱控制面（2026-10）](./sandbox-control-planes-zh.md)的结论一致，这里多了小红书和招行两个生产形态。
4. **算力池化在往两个方向走：跨集群（软件）和超节点（硬件）。**
   Agent-01 用 virtual-kubelet 风格的 VNode 把多个底层集群并成一个全局池，并让预热池参与联邦调度；
   Agent-05 依赖鲲鹏超节点的内存、SSD、DPU 池化，调度器要同时知道 Slot、负载、拓扑和快照 / 镜像缓存位置。
   两者共同点是：调度输入里除了资源，还要有「预热状态、依赖就绪、快照位置」。
5. **隔离粒度要按「Agent 要动什么」选。**
   Agent 只跑代码，用 Pod 加 RuntimeClass；Agent 要装 CRD、改集群级对象，Agent-04 的 K3K 给出
   「一个 Agent 一个虚拟集群」。K3K 管的是 K8s API 层隔离，不替代代码执行隔离（该点为（补充），讲者未讨论）。
6. **数字纪律：这批材料里真正带条件的实测只有少数几处。**
   Agent-07 的内存数字、Keynote-02 的 CubeSandbox P99、Agent-04 的 Demo 截图属于有条件的单点数据；
   Agent-01、02、05、06 基本是设计意图，Agent-03 的规模页数值缺失，Agent-05 的收益全是 `xxx` 占位符。

## 议题速览

| ID | 讲者与公司 | 主题 | 一句话结论 | 数据成熟度 |
| --- | --- | --- | --- | --- |
| Agent-01 | 明廷樟、王连平，蚂蚁集团 | [多集群弹性算力池][s-a01] | VNode 把多个 K8s 集群并成全局池，业务声明意图，平台编译成联邦调度策略 | 设计目标 |
| Agent-02 | 李亚南（Alex Lyn），蚂蚁集团 / Kata Containers | [Kata 4.0 Pod 级 Checkpoint/Restore][s-a02] | 把暂停恢复拆成机制、契约、编排三层；机制仍在开发，没有性能数据 | 设计目标 |
| Agent-03 | 小红书云原生网关团队（讲者未标注） | [Agent 网络基础设施][s-a03] | 一个网关收口 Agent 注册路由和沙箱出网：零侵入劫持、分级策略、动态 MITM、JA4 | 占位符（规模页数值缺失，收益无基线） |
| Agent-04 | 王海龙，SUSE | [K3K：一个 Agent 一个集群][s-a04] | Agent 要操作 K8s 本身时，用 K3K 虚拟集群提供独立 API 和整体销毁 | 单点实测（Demo 截图） |
| Agent-05 | 李爱华，openFuyao 社区 | [超节点重构 Agent 沙箱][s-a05] | 用超节点池化重构状态存储、资源调度和并发调度，对应开源组件 SandboxSched | 占位符 |
| Agent-06 | 苏雅诗、葛瑛琦（阿里云），于清淼（JuiceData） | [Agent Sandbox 规模化：数据][s-a06] | 沙箱创建时动态挂载 JuiceFS，凭证按沙箱最小授权，计算可回收、数据留下 | 设计目标 |
| Agent-07 | Jiewen Hai、Zhiheng Tao，字节跳动 | [Duma 快照与内存分层共享][s-a07] | KVM COW + Strata 增量快照，1000 个空闲沙箱每个 322 MB 降到 13.11 MB | 实测（厂商内部，口径缺失） |

[s-a01]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/01-%E9%9D%A2%E5%90%91%20Agent%20%E5%B7%A5%E4%BD%9C%E8%B4%9F%E8%BD%BD%E7%9A%84%20Kubernetes%20%E5%A4%9A%E9%9B%86%E7%BE%A4%E5%BC%B9%E6%80%A7%E7%AE%97%E5%8A%9B%E6%B1%A0%E5%AE%9E%E8%B7%B5.pdf
[s-a02]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/02-Agent%20Sandbox%20%E7%9A%84%E6%9A%82%E5%81%9C%E4%B8%8E%E6%81%A2%E5%A4%8D%EF%BC%9A%E5%9F%BA%E4%BA%8E%20Kata%20Containers%204.0%20%E7%9A%84%20Pod%20%E7%BA%A7%20Checkpoint_Restore%20%E4%B8%8E%E7%BC%96%E6%8E%92%E5%AE%9E%E8%B7%B5.pptx
[s-a03]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/03-%E4%BB%8E%20Agent%20%E6%B3%A8%E5%86%8C%E5%88%B0%E6%B5%81%E9%87%8F%E6%B2%BB%E7%90%86%EF%BC%9A%E6%9E%84%E5%BB%BA%E7%94%9F%E4%BA%A7%E7%BA%A7%20Agent%20%E7%BD%91%E7%BB%9C%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD.pptx
[s-a04]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/04-%E4%BB%8E%20Pod%20%E5%88%B0%E7%8B%AC%E7%AB%8B%E9%9B%86%E7%BE%A4%EF%BC%9A%E4%BD%BF%E7%94%A8%20K3K%20%E4%B8%BA%20AI%20Agent%20%E6%9E%84%E5%BB%BA%E5%AE%89%E5%85%A8%E9%9A%94%E7%A6%BB%E7%9A%84%E8%BF%90%E8%A1%8C%E7%8E%AF%E5%A2%83.pptx
[s-a05]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/05-%E8%B6%85%E8%8A%82%E7%82%B9%E6%9E%B6%E6%9E%84%E9%87%8D%E6%9E%84Agent%E6%B2%99%E7%AE%B1%E7%AA%81%E7%A0%B4%E6%A0%B8%E5%BF%83%E6%80%A7%E8%83%BD%E8%BE%B9%E7%95%8C.pptx
[s-a06]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/06-Agent%20Sandbox%20%E8%A7%84%E6%A8%A1%E5%8C%96%EF%BC%9A%E6%95%B0%E6%8D%AE%E5%A6%82%E4%BD%95%E8%B7%9F%E4%B8%8A%E5%BC%B9%E6%80%A7%E8%AE%A1%E7%AE%97.pptx
[s-a07]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra/07-Duma%E5%AE%B9%E5%99%A8%E6%B2%99%E7%AE%B1%E5%BF%AB%E7%85%A7%26%E5%86%85%E5%AD%98%E5%88%86%E5%B1%82%E5%85%B1%E4%BA%AB.pptx
[s-k02]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Keynotes/02-%E4%BB%8E%20Agentic%20RL%20%E5%88%B0%20Agent%20Infra%EF%BC%9A%E6%8B%9B%E5%95%86%E9%93%B6%E8%A1%8C%E7%9A%84%E4%BA%91%E5%8E%9F%E7%94%9F%E6%8E%A2%E7%B4%A2.pptx
[s-k05]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/Keynotes/05-%E4%BB%8E%20agent-sandbox%201.0%20%E5%88%B0%20Dynamic%20Containers%EF%BC%9AAgent%20%E6%AD%A3%E5%9C%A8%E6%88%90%E4%B8%BA%20K8s%20%E4%B8%80%E7%AD%89%E5%85%AC%E6%B0%91.pptx
[s-s01]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/01-Dragonfly%20%2B%20Nydus%20v3%EF%BC%9A%E9%9D%A2%E5%90%91%20SWE-bench%E3%80%81Agent%20Sandbox%20%E4%B8%8E%20AI%20%E6%8E%A8%E7%90%86%E7%9A%84%E9%95%9C%E5%83%8F%E5%8A%A0%E9%80%9F%E5%AE%9E%E8%B7%B5.pptx

## 逐个议题

### Agent-01：面向 Agent 工作负载的多集群弹性算力池

**讲者与公司**：明廷樟、王连平，蚂蚁集团（超级计算部算力服务团队 / Kubernetes 平台研发）。

**解决什么问题**

Agent 负载的特点是吞吐和延迟要求高、资源按需且难预测。讲者列了四个矛盾：
突发时节点扩容慢、高频创建让单集群压力大、异构资源难匹配、资源分散导致局部紧张与闲置并存。
对应的思路是跨集群快速弹性、多集群分担负载、异构统一供给、全局共享。

**核心做法**

- **全局资源池。** 业务集群（ECP）里的节点是 virtual-kubelet 风格的 vnode，没有真实物理资源；
  真实 Pod 由底层 K8s 基础设施集群（Base）创建。关系是多对多。
  业务协议仍是 K8s 协议；存量入口用 `ecp.k8s/type` 区分：`virtual` 调度到 vnode，`physical` 是 Base 里的真实 Pod。
- **vnode 水平扩展。** vnode-server 负责容量收集、分配 worker、提供 exec / logs；
  无状态的 vnode-worker 按 `ecp.k8s/vnode-worker` 标签 watch 并在底层创建 Pod。
- **元数据同步与调度后覆盖。** `VNodeSyncResourcePolicy`（`ecp.k8s/v1alpha1`）定义上下层同步的 annotation / label，
  支持 `createOnlyKeys`；`OverridePolicy` 在调度后按 `site` 标签注入不同的 `KUBERNETES_SERVICE_HOST`。
  升级踩坑清单：finalizer 防删、env 与 condition 合并、元数据协议兼容。
- **意图驱动的联邦调度。** 三种稳定意图：`MostAvailable`（快速交付）、`Spread`（高可用）、
  `SingleCluster`（高性能，整组集中）。PolicyController（conductor）把容量、预留账本、预热状态、依赖就绪、
  成本水位、健康状态编译成 Scheduling Policy，再由 Fed Scheduler 做 Filter / Score / Bind。
  原则是「意图稳定，策略随供给调整」。
- **供需协同弹性。** `ScaleRecommendation` 不再只报「空闲多少」，而是按 Job 评估「现在能扩多少」，
  计入竞争和在途需求，给出小步、短时效（`expiresAt`）的建议，避免快照过期和多业务抢同一份资源。
  跨集群 Spot 额度用 FQR / FQP 交互，仅在有有效任务需求时才向 Base 申请。
- **联邦预热池。** 预热池本身参与多集群调度，水位和分布影响策略权重；预热 Pod 也可以通过 Snapshot 恢复补池。

**关键数据**

- **没有实测。** 幻灯片自己标注 1,000 个 Agent 任务的示意图是假设数据。
- 容量示例（集群 A 总量 128 / 可用 20，集群 B 总量 64 / 可用 40，整组最小需求 30）和评分权重
  （如 ResourceFree 100、NodeTopology 30）只是配置示例，不是测量值。

**开源与链接**

- 幻灯片没有 GitHub 链接、版本或 KEP。开源的只有 Kubernetes 和 virtual-kubelet；
  ECP、vnode、conductor、Fed Scheduler、FQR / FQP 均为蚂蚁内部命名。
- （补充）`OverridePolicy` 的命名与结构和 Karmada 的概念相近，但幻灯片没有说明是否基于它，不要当作讲者结论。

**局限与待核实**

- 无集群数、节点数、vnode 数量，无冷启动或利用率收益；ECP、RR、HPG、FQR、FQP 缩写未展开。
- 底层异构（卡型、存储）无法被完全抽象，业务 Controller 仍会感知，需要向上暴露能力差异。
- 双层联邦、Job 多卡型降级、联邦层编排镜像和模型权重，都是「后续思路」。
- 没说 Sandbox 运行时是否用 Kata。

### Agent-02：Kata Containers 4.0 的 Pod 级 Checkpoint/Restore

**讲者与公司**：李亚南（Alex Lyn），蚂蚁集团，Kata Containers Maintainer。
首页日期写 2026/11/26，会议日为 11-28。

**解决什么问题**

一个运行了 20 分钟的 Agent 空闲后要释放算力，之后按需恢复**原来的执行现场**，而不是起一个相似的新环境。
幻灯片的关键认知是：恢复 VM 不等于恢复一个完整可管理的 Sandbox，还有 guest 进程与可写 rootfs、
运行时管理状态（Identity / Task / I/O）、编排状态（Asset / Resource / Readiness）要处理。

**核心做法**

三层结构，**全程为开发中的设计，不是已发布能力**：

- **Layer 1 机制（WIP）。** 调用栈 containerd / Runtime Backend → Kata shim-v2（TTRPC）→ runtime-rs → Dragonball VMM
  → Guest VM（kata-agent）。Checkpoint 期间暂停 task 并 Pause VM，保存 VMM 状态与内存，编码可写 rootfs，
  发布 `manifest.json`，然后恢复源 task；**源 Sandbox 继续 Running，释放源资源不是 Checkpoint 的职责。**
  Restore 先 `CreateSandbox(prepare_restore)` / `StartSandbox` 得到 Frozen 的 VM，再 `Checkpoint.Restore`
  （`Agent.RebindSandbox` 重绑定身份），然后 `Task.Create` 接管已有任务，最后 `Task.Start`
  （`Agent.ResumeContainer`）继续运行，**不重跑 entrypoint**。
- **Layer 2 契约（Proposed）。** 区分三种语义：保留实例（Pause/Resume）、保存后释放（MEMORY Checkpoint + 回收资源）、
  冷启动式暂停（只保留 Volume / RootFS）。六个维度：Fidelity、Asset、Resource、Identity、Completion、Failure。
  Snapshot Fidelity 三档借自 Agent Substrate 的模型：VOLUMES、ROOTFS、MEMORY（执行连续）。
  两条原则：Checkpoint 成功不等于 Suspend 完成；Runtime Restored 不等于 Agent Ready。
- **Layer 3 编排接入（探索）。** Path A 走 K8s / containerd（参考 Agent Sandbox、OpenKruise Agents），
  以 Pod 为边界，需要 `PodCheckpoint` 之类的对象和 containerd `CheckpointPod` / `RestorePod`，
  释放源端等于删除源 Pod，恢复得到新的 PodSandbox / Task ID；
  Path B 由 Runtime Backend 直连 shim（参考 Agent Substrate 的 Actor / Worker 模型），灵活但网络、存储、I/O 自管。

```text
Running -> Suspending (Checkpoint, 确认资产安全, 释放源实例)
        -> Suspended  (保留恢复资产, 计算资源已释放, 逻辑身份保留)
        -> Resuming   (准备目标环境, 恢复状态与任务, 确认就绪)
        -> Running
```

**关键数据**

**没有任何性能数据**：无 Checkpoint 耗时、快照体积、Restore 延迟。仅有的数字是版本与时间：
Kata 4.0 于 2026-07-21 发布（runtime-rs 成为默认，Go runtime 进入弃用，内置 Dragonball，Sandbox API，VM Template）；
Go runtime 迁移过渡期预期到 2027 Q1，「具体以社区决定为准」。

**开源与链接**

- 已发布且可跟踪：Kata Containers 4.0、containerd、Agent Sandbox、OpenKruise Agents。
- 幻灯片列出的开发分支都是个人 fork 或进行中的 PR，**不能视为稳定实现**：
  `Apokleos/kata-containers`（`pod-level-cr-pr16-sandbox-checkpoint-rpc`）、`Apokleos/containerd`（`new-pod-level-cr`）、
  `zmberg/containerd`（`feat/pod-restore-annotation-v3`）、`Apokleos/agent-sandbox`（`kata-cktp-restore`）、
  `openkruise/agents` PR #1165、`Apokleos/substrate`（`ateworker-kata-support`，原文如此，疑为拼写）。
- 没有 KEP。containerd CRI 的 `CheckpointPod` / `RestorePod` 接口未稳定。

**局限与待核实**

- GPU / VFIO、网络连接、TEE 明确「不承诺透明恢复」，没有方案。
- 自述短板清单：lazy restore、增量快照、快照去重与共享（引用计数、租户隔离）、跨节点恢复（CPU / VMM / 设备兼容校验）。
  其中去重与共享在 Agent-07 有一个内部实现，见对比表。
- `PodCheckpoint` 是否复用 Agent Sandbox 或 OpenKruise 已有对象，未说明（讲者称拟议）。
- 快照存储位置（本地还是远端）、manifest 格式（明确「非稳定格式」）未说明。

### Agent-03：从 Agent 注册到流量治理（小红书 EdithAI 网关）

**讲者与公司**：讲者未标注；小红书云原生网关团队。网关叫 EdithAI 网关，Agent / Sandbox 平台叫 NEX。
沙箱运行在 Kata + Cloud Hypervisor 上。

**解决什么问题**

传统云原生网络假设是固定拓扑、内部互访、请求即时返回、L3 / L4 策略。Agent 把这些都打破了：
执行不可信、访问范围发散、沙箱秒级创建销毁让控制面难收敛、隔离粒度下沉到用户 / 会话级导致策略条数爆炸。

**核心做法**

- **入口：Agent 注册、发现、路由、下线。** 注册时自动分配默认域名，也可自定义，支持 HTTP 明文代理和 A2A；
  通用域名形态 `{id1}-{port}-{id2}.agent.example.com`。注册中心独立部署（域名非标、与个人强绑定、实例不稳定），
  注册表在 etcd，数据面 watch 同步。
- **摘除的快慢双路径。** 慢路径：控制面周期扫描清理僵尸节点，保证最终一致；
  快路径：数据面转发失败后记录错误、主动探测并熔断。被否决的是控制面实时清理（抖动误杀、注册风暴）和全量探测（成本）。
- **出口：四步治理。** 零侵入劫持（节点级 L4 劫持 → L7 代理 → 固定域名 LB → 出网网关 Pod）、
  访问控制漏斗（集群 L4 CIDR → 网关 L7 FQDN → 远端深度审计）、路径优化、加密流量审计。**明确放弃 sidecar**：
  启动效率和资源成本。
- **按场景分级的策略案例。** 通用 Agent 任务默认开公网、阻断内网；内部生产任务默认禁止、仅放行必要域名和公司 DNS；
  完全离线 / 高危代码默认禁止；阶段性任务**热更新策略、无需重启沙箱**，约束是新旧策略的默认动作必须一致。
- **三级选路。** L0 规则表、L1 决策缓存、L2 实时选路（域名 → IP 地理位置 → 国内直连 / 国外代理，结果回写缓存）。
- **动态 MITM + JA4。** 网关持有自签 CA，写入沙箱系统证书库，动态签发证书解密审计。
  用 ClientHello 的 JA4 指纹识别请求来源；沙箱携带 `X-SANDBOX-VERSION` 头，网关按版本切换内存常驻的指纹库，
  输出 MITM / 透传 / 仅记录的策略。

**关键数据**

- **「系统规模」页的数值在提取内容中全部缺失**，只剩指标名与单位（沙箱累计创建、周增、Agent 累积、下载带宽、
  出网策略条数、出网峰值 QPS、Agent 存活量）。不要引用具体数字；可以从单位推断量级，但那是（补充）推断。
- 两条文字性收益：依赖拉取「分钟级降到秒级」，「识别 90%+ HTTPS 流量来源」。**均无基线、样本和测试条件。**
- 状态机图里出现「27h 延迟」字样，文字里没有确认含义。

**开源与链接**

- 无仓库、版本、KEP。可复现的是模式：JA4（公开的 TLS 指纹方法）、MITM 证书注入、etcd watch 路由同步、A2A。
  EdithAI 网关、NEX 为内部产品。

**局限与待核实**

- 网关数据面是 Envoy 还是自研、身份认证方案、MITM 对证书固定（pinning）应用的处理均未说明。
- 默认拒绝下除了公司 DNS 如何处理 DNS，以及万条级策略的下发机制，没有展开。
- 与仓库里 OpenKruise Agents 的 Pod 内 `traffic-proxy` + 出口网关相比，这里是节点级 L4 劫持加固定域名 LB，
  取舍点在 sidecar 与节点代理，见[与已有内容的关系](#与本仓库已有内容的关系)。

### Agent-04：从 Pod 到独立集群，用 K3K 隔离 Agent

**讲者与公司**：王海龙，SUSE（Community Engineer）。

**解决什么问题**

Agent 不只是跑代码，还会装 CRD / Operator、调 K8s API、改集群级对象。
讲者强调 Pod / Namespace（配合 RBAC、Quota、NetworkPolicy）并非不安全，而是边界粒度不同：
它们仍共享宿主的 K8s API 和集群级对象。

**核心做法**

- K3K 是「Kubernetes in Kubernetes」：控制器监听 `Cluster` CR，在宿主里生成带独立 kubeconfig 的 K3s 虚拟集群。
  讲者强调 K3K 不是 Agent 平台，只提供虚拟集群生命周期和 K8s API 边界。
- 三种模式：**Shared**（virtual-kubelet，Pod 同步到宿主命名空间 `k3k-<name>`，轻量）；
  **Virtual**（server 与 agent 都是宿主里的 Pod，独立控制平面，本场主线）；
  **HCP**（宿主托管控制面，worker 是外部节点）。
- Demo：`helm install` 后用 `k3kcli cluster create --mode virtual --servers 1 --agents 2 demo`，取 kubeconfig，部署 3 个 nginx Pod。
- 内部案例「Liz」：K8s 故障排查 Agent。创建虚拟集群、注入故障、分配独立 kubeconfig、诊断、验证、销毁，
  产物是 kubectl 输出、日志、事件和 YAML diff。结论是可复现、可审计、可回收、不污染宿主集群。

**关键数据**

无基准测试。Demo 截图显示 Mode virtual、Servers 1、Agents 2、版本 v1.36.5（宿主同为 v1.36.5）、
persistence dynamic 2G；`kubectl get node` 里 server 的 age 为 86s，两个 agent 为 27s。
环境和硬件未说明，**不是创建耗时基准**。

**开源与链接**

- 幻灯片没有链接和 CNCF 状态。（补充）K3K 开源仓库是 `rancher/k3k`，属 SUSE / Rancher 生态，该仓库地址未在幻灯片出现，引用前请核实。
- 「Liz」是 SUSE 内部案例。

**局限与待核实**

- 没有每个虚拟集群的 CPU / 内存开销、并发规模、创建耗时对比，也没有与 vcluster 等同类方案的比较。
- Virtual 模式的 worker 仍是宿主上的 Pod；是否叠加 Kata 或 gVisor 未讨论（强隔离需叠加为（补充）判断）。
- Agent 与虚拟集群之间的授权、与宿主网络隔离的组合方式未展开。

### Agent-05：超节点架构重构 Agent 沙箱

**讲者与公司**：李爱华，openFuyao 社区（Agent 架构师）。

**解决什么问题**

讲者把沙箱瓶颈分成三个「边界」：算力（资源绑定单机，称利用率不足 30%）、IO（镜像拉取和快照恢复被本地盘锁死，
称传统冷启动 300–800 ms）、网络（跨节点通信走 TCP/IP，延迟数值是占位符）。
四类场景：Agent RL 训练（并发创建数百沙箱）、代码沙箱、Agent Serving 长任务、多 Agent 协作。

**核心做法**

- **底座。** 鲲鹏超节点：灵衢（UB）总线、内存 / SSD / DPU 池化，统一编址与内存语义访问，称时延「百 ns」、带宽「百 GB」。
- **沙箱状态存储。** 快照模板按超节点缓存大小预热并均衡分发；镜像亲和调度到有缓存的节点；
  分布式缓存池挂在统一高速总线上，多节点并行拉取。幻灯片指出 Overlaybd / ublk / p2p 这类方案仍依赖单节点 IO。
- **资源调度。** NodeWatcher 上报状态，按实时 CPU / 内存使用率动态调超分比；跨节点快照迁移做再平衡；
  跨节点内存借用（冷内存迁往其他节点）。后两者依赖超节点内存池，硬件依赖强。
- **并发调度（两级分片）。** 集群分片预调度（拆分批量请求、资源预检、QoS 分级、分散到各超节点），
  再由超节点本地做 NUMA 亲和和快照位置感知的精准调度。
- **SandboxSched（开源组件）。** 接入层兼容 OpenSandbox SDK、E2B SDK 和 Sandbox CR；控制面有 Sandbox API Server、
  Sandbox Scheduler（Create / Delete、Pause / Resume、Snapshot / Fork，并行调度、超分、镜像亲和）、Sandbox Gateway；
  数据面是 SandboxAgent 资源池和 Sandbox Watcher，兼容 Containerd / Kata、E2B-orchestrator、AgentEnv-runtime、Cube-runtime。

**关键数据**

- 现状基线（幻灯片声称，无测试条件）：单机利用率不足 30%，传统冷启动 300–800 ms。
- **所有收益页都是占位符**：启动时延 `xxx ms`、密度 `xx%`、利用率 `xx%`、吞吐 `x 倍`、调度器 CPU `xx%`、跨沙箱通信 `xxx μs`。
  页面标注的就是「性能收益预估」，属设计目标，**没有任何实测**。「万级并发」「毫秒级调度」同样是目标。

**开源与链接**

- SandboxSched：<https://gitcode.com/openFuyao/SandboxSched>；社区站点 <https://www.openfuyao.cn>。
- 幻灯片称 SandboxSched 已加入 CNCF AI Native Landscape。（补充）这是 Landscape 收录，不是 CNCF 项目级别。
- 无版本号、KEP、PR。

**局限与待核实**

- 超节点规格、UB 在软件栈中如何暴露给沙箱、内存借用的实现机制（是否改内核）均未展开。
- SandboxSched 是否 GA、与 Kata / Cube runtime 的对接程度未验证。
- 超节点硬件通用背景见 [docs/hardware/supernode.md](../docs/hardware/supernode.md)，该文档以 NVIDIA 机柜级系统为主，
  与这里的鲲鹏超节点不是同一套硬件。

### Agent-06：Agent Sandbox 规模化，数据如何跟上弹性计算

**讲者与公司**：苏雅诗、葛瑛琦（阿里云），于清淼（JuiceData）。副标题「OpenKruise Agents × JuiceFS」。

**解决什么问题**

沙箱可以随时回收，但结果、checkpoint、工作区必须留下，并能跨 Region 共享，批量启动时挂载不能拖慢启动。
**预热池带来了新问题**：传统 Pod 创建时就知道要挂什么卷；预热池里的 Pod 先 Ready，任务和数据后分配。
在节点上预配存储只能挂父目录，工作空间不隔离、权限过宽，还有 Agent 回环拦截的风险。
所以存储配置的最佳时机是 **Sandbox 创建（分配）时**。

**核心做法**

- **控制链路与数据路径分离。** 挂载由 CSI `NodePublishVolume` 触发，文件读写由业务进程经 FUSE / JuiceFS 客户端
  直连元数据和存储服务，文件数据不经过 CSI 控制接口。

```text
E2B 请求 -> Manager/Controller -> 带鉴权的挂载 API -> Sandbox Pod 内 agent-runtime
        -> CSI NodePublishVolume -> 自定义 FUSE Sidecar (mount-proxy -> FS client)
        -> 挂载传播到业务容器
```

- **CUSTOMFUSE 接入。** 通过 ConfigMap 注册 Sidecar 模板，创建预热池时选 runtime `csi` 与 `csi-customfuse`；
  内置 mount-proxy server 可跑自定义挂载脚本并轮转凭证。JuiceFS 只是例子，文件系统实现可替换。
- **按沙箱授权。** 工作负载身份 → 可信身份服务 → 授权服务签发短期、限定资源 / 操作 / 时间的凭证。
  示例：读 `/datasets/project-a`、写 `/rollouts/run-123`，拒绝其他任务和工作区。
  OpenKruise Agents 的 AgentIdentity 模块自动渲染最小权限策略，无需为每个沙箱建 IAM 身份；阿里云 RAM 只是示例集成。
- **跨 Region（JuiceFS 企业版）。** 统一命名空间；训练所在 Region 是源文件系统，RL 沙箱所在 Region 是镜像文件系统
  （元数据本地读取，默认只读），元数据异步同步，RL 结果回写源端。
- **启动并行化。** 挂载存储的同时并行跑不依赖存储的初始化；若业务一启动就要外部数据，并行度有限。
- **研发方向（探索）。** 多个沙箱共享一个客户端、瘦客户端 / 瘦镜像、Guest 外共享挂载
  （由 OKA 管理租户身份绑定、复用组和引用计数；现有文件访问机制有 virtiofs、NFS 代理、gVisor Gofer）。
  幻灯片标「OKA」但未展开，据上下文可能是 OpenKruise Agents，未确认。

**关键数据**

**没有 benchmark。** 唯一的量级描述是客户端轻量化后挂载 / 启动时间「预期从 s 级降为 ms 级」，是目标不是结果。
Demo 是视频，只比较了北京和上海两地读取内容的 SHA256，没有耗时。「数以万计的 agents」是动机描述。

**开源与链接**

- OpenKruise Agents：<https://github.com/openkruise/agents>；JuiceFS：<https://github.com/juicedata/juicefs>。
- Fleet（多集群调度，用于把沙箱分散到上海和北京成员集群）无链接，开源状态未说明。
- JuiceFS 企业版的跨 Region 镜像是商业能力；社区版是否支持类似能力未说明。

**局限与待核实**

- 每沙箱一个客户端的资源占用、并发规模、串行与并行启动的对比，均无数据。
- FUSE 客户端在 microVM / Kata 沙箱里挂载在哪、隔离强度如何，未展开；Guest 外共享挂载仍是探索。
- 这是「数据层」的方案，沙箱内存状态不在它的范围里，和快照路线是互补关系。

### Agent-07：Duma 容器沙箱快照与内存分层共享

**讲者与公司**：Jiewen Hai、Zhiheng Tao，字节跳动（英文幻灯片）。

**解决什么问题**

生产负载的 CPU : Memory 是 1 : 10。会话等 LLM 输出时 CPU 可以复用，但 guest 和应用状态仍占着内存，
所以内存是超分瓶颈。做法是把空闲会话 checkpoint 后释放内存，需要时恢复。
一个采样 agent 沙箱的 RSS 里 Browser 占 586.3 MB，是最大头。
场景还包括 RL 训练（非确定性操作需要 VM 环境 checkpoint，恢复到可重复起点）和 vhost-user 后端
与 VMM 映射同一块 guest 内存。

**核心做法**

- **容器模板恢复。** 6 步：发 restore 请求、从 bootstrap 恢复设备与 VMM 状态、恢复 container / rootfs / volume 状态、
  启动 VMM 并初始化 agent RPC、RPC 通知 agent 更新 CID 与网络配置、初始化 stdio 完成启动。
- **KVM COW（自研 KVM 扩展）。** 为什么不用进程私有映射 COW：vhost-user 后端和 VMM 需要看到同一份字节，
  私有 COW 会让可写视图分叉。做法是成对 memslot：**C（只读 VMA，共享快照）和 W（可写 VMA）**，guest 地址相同，宿主地址分离。
  VMM 初始化走 `KVM_ENABLE_COW`、`KVM_SET_USER_MEMORY_REGION`、`KVM_SET_COW_BITMAP`；
  guest 写 fault 时 COW 拷贝 4 KiB 到 W；并发 fault 用原子 claim 选出唯一拷贝者。
  vhost-user 的 I/O buffer 在入队前由 guest virtio 驱动对每页触碰 1 字节，先把页准备到 W，后端只读写 W。
- **Strata 增量快照 + lazy restore。** 共享快照 chunk 映射到 C memslot，每 VM 的可写 backing 映射到 W。
  lazy restore 由 UFFD 触发，从远端存储取 chunk。RAM 记脏页，DAX 记稀疏 upper，
  未变更 chunk 保留对前一版本的引用；存储 / 拉取单位 2 MiB。

**关键数据**

| 指标 | 结果 | 条件 |
| --- | --- | --- |
| 1000 个空闲沙箱每个的内存 | Cold boot 322 MB，Snapshot restore + KVM COW 13.11 MB，总物理内存降低 95.9% | 宿主硬件、沙箱规格、「空闲」定义、322 MB 的口径均未说明；剩余占用主要是 VMM 内存 |
| agent workload 下的内存共享率 | 调用工具前 A 85.6% / B 84.4%，均值 85.0%；A 完成后 82.4% / 81.8%，均值 82.1% | 只采样 2 个沙箱、2 个时间点；workload 内容未给 |
| 恢复后首遍内存访问（ms） | 私有映射 COW 与 KVM COW 基本持平，如顺序读 165.772 对 154.177，随机写 210.724 对 218.335 | 2 vCPU / 4 GB，快照在本地盘，Intel Xeon Platinum 8336C @ 2.30 GHz；顺序是 256 MiB 全遍历，随机是 65,536 页各 8 B |

结论要读对：KVM COW 的收益是共享和 vhost-user 兼容，不是单次访问更快。

**开源与链接**

- 无仓库、版本、KEP。Duma VMM、Strata、KVM COW 内核补丁、fsx 的开源状态均未说明，内核版本和是否上游也未说明。
- 涉及的开源组件：Kata（kata-runtime / kata-agent）、KVM、UFFD、virtio-pmem、vhost-user-fs。
  （补充）nydus-pmem 里的 nydus 是开源的镜像按需加载项目，幻灯片未给链接。

**局限与待核实**

- 没有恢复延迟、checkpoint 耗时、快照体积、lazy restore 尾延迟和网络带宽收益。
- PVM 在栈里的角色幻灯片未解释。
- 跨 VM 共享页的侧信道和租户隔离没有讨论。
- 这是目前这批材料里对 Agent-02 所列「快照去重与共享」短板的唯一已落地回答，但属内部实现，难以直接复现。

## 主题演讲中的 Agent Infra 内容

### Keynote-02：招商银行，从 Agentic RL 到 Agent Infra

讲者 Peixiang Tan（招商银行），幻灯片：[Keynote-02][s-k02]。主线是 Train → Serve → Execute：
用「让模型学会修自家仓库的 bug」这一个任务，把训练、推理服务和 Agent 执行串在同一个 K8s 共享平台上。
起点是生产 harness（IDE 插件加对话）日活约 6,000。

流水线上和 Agent Infra 相关的部分：

- **Rollout 里放真实 harness。** Gym 的 `DevAgentEnv` 被 verl AgentLoop 调用，经 Sandbox Server 用 Playwright
  驱动 code-server 里的 harness 插件；HumanLM 模拟用户回复插件的追问；`reset()` / `step()` / `close()`
  对应 `POST /reset`、`/step`、`/close`。
- **异步采样加 policy lag 记录。** 每条轨迹记录由哪个 actor 版本产生。
  Gateway 收集轨迹，按 token 前缀对齐；缺失 CI 的处理规则是缺失 ≥ 50% 则 mask 整组，< 50% 则复制有效轨迹的中位数。
- **同一 K8s 底座，策略分离。** 训练侧 Kueue + Ray + Twinkle；在线推理侧 Inference Gateway + RBG + vLLM / SGLang + KEDA；
  设备用 HAMi，数据缓存用 Fluid。
- **执行侧的信任边界。** Agent → Agent Auth Center（决策，颁发范围受限的短期 ticket）→ Tool Gateway（执行点，
  校验 ticket、限流、脱敏）→ 资源（仓库与 CI 只读、PR / merge API、CubeSandbox MicroVM、Snapshot / S3 / Volume-NFS）
  → 证据（每任务 `task_id`、每步 `action_id`、append-only 可回放）。
  示例授权：读与测试、开 PR 是 allowed，合并到 main 是 blocked by policy；审计复盘里写明「The merge tool was never invoked」。
- **CubeSandbox。** 统一 sandbox API → CubeAPI / CubeMaster → Worker 上的 Cubelet / CubeShim → CubeHypervisor / MicroVM，
  从预制快照恢复；S3 兼容快照可在另一节点恢复运行态；Volume-NFS 跨沙箱生命周期持久化文件。
  （补充）这套命名与本仓库[沙箱全景](./sandbox-landscape-2026-11-zh.md)里的 CubeSandbox 一致，但幻灯片没给出处，是否同一项目请核实。

数字，原样记录：

| 项 | 数值 | 条件 |
| --- | --- | --- |
| CubeSandbox P99 启动延迟 | 254–270 ms | 50 并发，每镜像 500 次启动，两个业务镜像；有条件的实测 |
| 同沙箱并行多 harness | 轨迹吞吐 +20% | 对比串行生成；工具与 CI 等待仍影响吞吐 |
| fused loss | 峰值显存 64 到 45 GB，可训练上下文 128K 到 256K | 序列规模 `~128K × ~150K` 是概念值 |
| 加速器利用率 | 35% 到 60%+ | **基线、硬件、统计窗口均未给** |
| 推理单位成本 | 每百万 input+output token 降低 > 60% | **同上** |
| decode 吞吐 | 5× | MTP 投机解码 + cache-aware routing 等；rollout 在 NPU 上，型号和基线未给 |
| LoRA 训练密度 | 最高 8× | 多租户共享同一 base model；基线未给 |

**注意：** 35% 到 60%+、> 60% 成本下降、5× decode 都没有基线，只能当作招行的方向性自报，不能当作可比的优化幅度。

开源与内部：训练侧组件（verl、Kueue、Ray、KEDA、HAMi、Fluid、vLLM、SGLang）是开源栈；
Agent Auth Center、Tool Gateway、HumanLM、Gateway 清洗逻辑和上述指标为招行内部。
Twinkle、verl-SpeCo、RBG 的出处和版本幻灯片未说明，无仓库与版本号。

### Keynote-05：agent-sandbox 1.0 到 Dynamic Containers（只写新增）

讲者徐俊杰（本仓库维护者），幻灯片：[Keynote-05][s-k05]。大部分内容已在仓库里：
agent-sandbox 1.0 和 KEP-5972 的设计见
[Agent 沙盒十个月](../docs/blog/2026-09-30/2026-09-30-agent-sandbox-k8s-ecosystem-update_zh.md)和
[KEP-5972 Dynamic Containers](../docs/blog/2026-09-17/2026-09-17-kep-5972-dynamic-containers_zh.md)，
v1.38 的整体视角见
[Kubernetes v1.38 Agent 视角](../docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)，
各沙箱项目对比见[沙箱全景](./sandbox-landscape-2026-11-zh.md)。以下只记录相对这些文档的新增点，状态截至幻灯片数据点 2026-11-25。

- **agent-sandbox 补丁节奏。** v1.0.0（2026-08-28）之后每周补丁：1.0.1 TypeScript SDK、1.0.4 生命周期 Events、
  1.0.7 sandboxd 强制 token 鉴权、1.0.8 失败 Pod 可选自动恢复、1.0.9 至 1.0.12 suspend / resume 进入指标和三种 SDK。
  最新为 v1.0.12（2026-11-19）；本仓库[沙箱全景](./sandbox-landscape-2026-11-zh.md)记录的是 11-17 的 v1.0.11。
  1.0 的 PR：#1470（只留 v1beta1、去掉转换 webhook）、#1417（调和延迟平均降 55%）、#1454（预热候选轮询 500 到 100 ms）、
  #1446、#1347。**0.5 之前的版本不能直升 1.0，要先迁存储。** `spec.service` 改为 opt-in 的 PR #775（DaoCloud）已合并（2026-05-13）。
- **KEP-5972 精确状态。** `pods/dynamic` 改期望，`pods/allocated` 按需查询 kubelet 已分配状态；
  默认 admin / edit / view 角色都不含 `/dynamic`；覆盖不足的准入策略按设计 fail-closed。
  Alpha 边界：仅 Running 且 init 完成的 Pod、仅主容器、不改 QoS、不支持 Windows 与 swap、禁止新增特权容器与 HostPort。
  已合入：enhancements #6169（KEP）和 #6435（PRR）、kubernetes #143284 / #143294（kubelet 前置）、
  #143364（apiserver 子资源开关，11-12）、#143715（`pods/dynamic` + 准入，11-13）、#143714（kubelet 增删容器，11-14）、
  #143709（动态临时卷 KEP-6395，11-20）。**仍 open：** #142810（通用准入）、website#58202（文档占位）。
- **v1.38 日历（计划）。** 11-16 Code Freeze（已过）、12-03 Docs Freeze、12-16 v1.38.0 发布。
  Alpha 的 feature gate 默认关闭；sub-100 ms 只是 KEP 的性能目标，幻灯片没有实测。
  12-03 之后的实际结果幻灯片没有更新，发布后以 CHANGELOG 为准。
- **v1.38 当前状态（2026-12-12 核对）。** 最新 v1.38 tag 是 12-10 发布的预发布版
  [`v1.38.0-rc.1`](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1)，v1.38.0 尚未发布；
  最新稳定版是 [v1.37.4](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4)。
  rc.1 的 `pkg/features/kube_features.go` 中，`PodLevelResources` 与 `InPlacePodLevelResourcesVerticalScaling`
  为 GA 且锁定开启；`DynamicContainers`、`DynamicNodeLocalEphemeralVolumes`、`CgroupOptions` 为 Alpha、默认关闭，
  与下面的阶段描述一致。正式版仍可能变化。
- **前置原语的阶段。** KEP-1287 In-place Resize 1.35 GA；KEP-2837 Pod-level resources 与 KEP-5419 在 1.38 GA；
  KEP-5474 Writable Cgroups 1.38 Alpha；KEP-6395 动态临时卷 Alpha，独立 gate。
- **#126 议题的需求数字**（来自 Maintainer Summit Unconference，不是实测）：空闲 90–95%+、每主机 500–1000+ 微沙盒
  （对比传统约 110 Pod / 节点）、恢复 P95 ≤ 500 ms。
- **CNCF DAS 倡议。** cncf/toc #1746，TAG Workloads Foundation；目录 #2323 于 11-04 合并，各章初稿 PR 仍 open，
  v0.1.0 目标在 2027 年 3 月前。其中 6a「每次调用一条证据，缺失不算通过」为 proposed。
- **OpenKruise Agents 升级策略。** v0.6.0 已发布 Recreate 与 CheckpointRestore（含休眠实例升级）；
  InstallerUpdate 计划在 v0.7.0，仍是计划。

幻灯片内部的不一致，引用时注意：

- Agent Sandbox 版本：slide 4 / 26 写 v1.0.11，slide 7 写「现为 v1.0.12（11-19）」。
- Substrate 恢复数字：slide 5 讲者数据 < 400 ms，slide 9 写 < 500 ms（README、Google）；
  North Star 在正文是「十亿 Actor」，备注是「一亿个 Agent 同时在线」。
- 动态临时卷：slide 18 备注说同一个子资源还能挂工作目录、凭据和镜像卷，slide 17 又说有独立 gate，gate 名称未给。
- OpenShell「硬件边界落到硅片」是厂商宣传，备注自己指出开源文档只描述 Landlock、seccomp、NetworkPolicy 和独立 Supervisor Pod；
  Kubernetes 部署路径在 chart README 里标注为 Experimental。

## 对比：沙箱快照与恢复的几条路线

只列来源里明确写出的内容；没写的用「未说明」。

| 路线 | 快照对象 | 恢复语义 | 内存共享 / 去重 | 数据与镜像 | 成熟度与数据 |
| --- | --- | --- | --- | --- | --- |
| Agent-02 Kata Pod 级 C/R | 整个 Pod 的 VM 状态 + 可写 rootfs | 先 Frozen，再身份重绑定和 Task 接管，不重跑 entrypoint | 未做，自列为短板 | rootfs 随快照；GPU / 网络连接不承诺 | WIP，无性能数据 |
| Agent-07 Duma + Strata | VM 内存与 DAX 存储的增量 chunk | 从容器模板恢复，UFFD lazy restore | KVM COW 共享只读页，每 VM 私有写页；共享率 > 80% | virtio-pmem / DAX、erofs / ext4、远端存储 | 内部实现，内存数字有口径缺失，无恢复延迟 |
| Serving-01 Dragonfly + Nydus（[幻灯片][s-s01]） | VM 内存与磁盘作为 Blob 层，只产出 Diff 层 | 恢复时只拉元数据，访问时加载；延迟 Dump | 未变数据引用 Parent；同节点复用本地缓存 | Nydus V3 镜像数据面，runc 与 microVM 共用 | 快照部分只有设计描述，无数字，发布状态未说明 |
| Agent-06 数据层 | 不做内存快照，只保留 workspace | 新沙箱按需挂载同一 workspace | 共享文件系统缓存 | JuiceFS，创建时动态挂载，短期凭证 | 设计目标，无数据 |
| Agent-05 SandboxSched | 生命周期含 Snapshot / Fork | 快照模板预热分发，跨节点快照迁移 | 未说明 | 超节点缓存池 | 占位符，无实测 |
| Keynote-02 CubeSandbox | MicroVM 预制快照；S3 兼容快照 | 另一节点可恢复运行态 | 未说明 | Volume-NFS 持久化文件 | P99 启动 254–270 ms 有条件实测，快照恢复无单独数据 |
| 已有：Agent Substrate | actor 进程级内存快照 | 恢复 < 500 ms（项目自报；Keynote-05 另有 < 400 ms 讲者数据） | 未说明 | 快照可在对象存储 | 开源，CNCF Sandbox |
| 已有：E2B | 内存与磁盘差异写入对象存储 | 沙箱从模板快照恢复，可 fork | 未说明 | 对象存储 | 开源，自报 |
| 已有：CubeSandbox（landscape） | CubeCoW 快照、克隆、回滚 | 自动暂停恢复，跨节点恢复（预览） | CoW | 未说明 | 开源，自报 |
| 已有：OpenKruise Agents | `CheckpointRestore` 只保留 rootfs 可写层 | 内存和 IP 会变，不能改业务镜像 | 不适用 | 未说明 | 开源，v0.6.0 |
| 已有：Agent Sandbox（SIG） | 自身不做内存快照 | GKE 可配 Pod Snapshot | 不适用 | PVC | 开源，v1.0 |

读法：

- **是否保存内存状态**是第一个分界。Agent-06 和 OpenKruise 的 `CheckpointRestore` 只保数据或 rootfs，
  恢复后进程要重建；Agent-02、Agent-07、Substrate、E2B、CubeSandbox 保存运行态。
- **快照之后怎么省内存**是第二个分界。只有 Agent-07 给出了共享页的做法和数字；Agent-02 和 Serving-01 说的是增量与去重方向，没有实现数据。
- **谁负责释放源资源**是第三个分界。Agent-02 明确 Checkpoint 不释放源，释放是上层编排的事（Path A 里删 Pod）。
- 各家数字口径不同，本表不做横向排名。

## 与本仓库已有内容的关系

- [Agent Infra 总览](./README.md)：本文是 2026-11-28 现场材料的补充，不替代项目介绍。
- [Agent 沙箱项目全景（2026-11）](./sandbox-landscape-2026-11-zh.md)：该文按层归位项目，这里补了国内几家的内部形态。
  Agent-02 为 Kata 这类隔离运行时补出暂停恢复的语义和编排路径；Agent-05 的 SandboxSched 兼容 E2B 与 OpenSandbox 协议，
  可作为新的调度层调研对象；Keynote-05 补了 agent-sandbox v1.0.12 的补丁历史。
- [Agent 沙箱控制面（2026-10）](./sandbox-control-planes-zh.md)：该文讲 OpenKruise Agents v0.6.0 的 Pod 内 `traffic-proxy`、
  出口网关和凭证注入。Agent-03 是另一种取舍：节点级 L4 劫持加固定域名 LB，不用 sidecar，并加了动态 MITM 与 JA4；
  Agent-06 补上存储侧的按沙箱授权（AgentIdentity）和预热池下的动态挂载；Keynote-02 补上 Auth Center / Tool Gateway 的决策与执行分离。
- [AI Agent Infra 九层](./ai-agent-infra-9-layers-zh.md)（层次对应为（补充）判断）：Agent-01 和 Agent-05 落在 L0 基础资源与 L5 工具执行的交界；
  Agent-06 对应 L6 状态与记忆的存储部分；Agent-03 和 Keynote-02 的审计对应横切的治理与可观测。
- [Runtime benchmark](./runtime-benchmark.md)：那是 runc、gVisor、Kata、VM 的受控基准。
  本文各议题的数字没有同类受控条件，不能放进同一张表比较。
- [Isolation of AI Workloads](../docs/kubernetes/isolation.md)：Agent-04 的 K3K 在「Pod 到虚拟集群」之间补了一档隔离粒度；
  文中已有 Checkpoint and Restore 一节，Agent-02 和 Agent-07 是 VM 级路线的现场补充。
- [Supernode](../docs/hardware/supernode.md)：该文以 NVL72 等机柜级系统为主；Agent-05 的鲲鹏超节点是另一种池化硬件，
  且收益数字全是占位符。
- [kube-agentic-networking](../docs/inference/kube-agentic-networking.md)：Agent-03 是 Agent 网络治理在生产网关侧的参照；
  两者的具体对应关系需另行核实。
- [Kubernetes v1.38 Agent 视角](../docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)
  和 [KEP-5972 Dynamic Containers](../docs/blog/2026-09-17/2026-09-17-kep-5972-dynamic-containers_zh.md)：
  Keynote-05 补了 PR 时间线和 12-03 / 12-16 的发布日历，见上文。
- [GPU Pod 冷启动优化](../docs/kubernetes/gpu-pod-cold-start.md)：Serving-01 的 Nydus V3、Dragonfly 和快照章节，
  Agent-01 的预热池，是冷启动里「镜像与预热」一环的补充。

## 参考

幻灯片（cncf/presentations）：

- [Agent Infra 专场目录](https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/Agent%20Infra)
- [Agent-01][s-a01]、[Agent-02][s-a02]、[Agent-03][s-a03]、[Agent-04][s-a04]、[Agent-05][s-a05]、
  [Agent-06][s-a06]、[Agent-07][s-a07]
- [Keynote-02][s-k02]、[Keynote-05][s-k05]、[Serving-01][s-s01]

上游项目与提案（均出现在幻灯片中）：

- [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- [openkruise/agents](https://github.com/openkruise/agents)
- [juicedata/juicefs](https://github.com/juicedata/juicefs)
- [agent-substrate/substrate](https://github.com/agent-substrate/substrate)
- [ai-openshell/openshell](https://github.com/ai-openshell/openshell)
- [openFuyao/SandboxSched](https://gitcode.com/openFuyao/SandboxSched)、[openFuyao 社区](https://www.openfuyao.cn)
- [KEP-5972 Dynamic Containers](https://kep.k8s.io/5972)
- [cncf/toc TAG Workloads Foundation](https://github.com/cncf/toc/blob/main/tags/tag-workloads-foundation/)
