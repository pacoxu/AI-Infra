---
status: Active
maintainer: pacoxu
date: 2026-12-08
last_updated: 2026-12-08
tags: kcd-hangzhou, ai-infrastructure, inference, agent-sandbox, observability, checkpoint-restore, cncf
canonical_path: docs/blog/2026-12-08/2026-12-08-kcd-hangzhou-2026-ai-infra-takeaways_zh.md
source_urls:
  - https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28
---

# KCD Hangzhou 2026 AI Infra 速览：27 个议题里的六个信号

> 本文整理自 CNCF 公开的
> [KCD Hangzhou 2026 slides](https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28)
> （2026-11-28）。部分内容由 AI 辅助整理，数字取自讲者 slides，多数为厂商自报或单次实验；
> 引用前请对照原 slides 和上游仓库核实。

2026-11-28 的 KCD Hangzhou 公开了 27 份材料：5 个主题演讲和 3 个技术专场
（AI Infra & LLM Serving 8 个、AI Observability & Reliability 7 个、Agent Infra 7 个）。
本文只做导读：先给出跨议题的信号，再列出每个议题的一句话结论。
各专场的细节、数据和限制条件见三份专题笔记：

- [AI Infra & LLM Serving 笔记](../../inference/kcd-hangzhou-2026-serving-zh.md)
- [AI Observability & Reliability 笔记](../../observability/kcd-hangzhou-2026-observability-zh.md)
- [Agent Infra 笔记](../../../agent-infra/kcd-hangzhou-2026-agent-infra-zh.md)

## 六个信号

### 1. 冷启动被逐层拆开，每一层都在想办法“不重来”

同一个“起得慢”的问题，今年在四个层面都有对应的工作：

| 层 | 议题 | 做法 | 公开数字（条件见专题笔记） |
| --- | --- | --- | --- |
| 镜像 | Dragonfly + Nydus v3 | EROFS 格式 + Chunk Group + P2P + Ondemand Layer | PyTorch 镜像启动 41.2 s → 9.4 s；12 万+ SWE-rebench-v2 镜像缓存 71.7 TiB → 约 3 TiB |
| 进程与权重 | Fast Model Actuation（阿里云） | 常驻 Worker + pinned 权重快照，换模型不换 Pod | 单次实测 Qwen3-0.6B → Qwen2.5-1.5B-Instruct，完整响应 2.55 s |
| GPU 状态 | K8s GPU Checkpoint/Restore（DaoCloud） | CRIU + cuda-checkpoint，KEP-2008 → 5823 → 6274 | 讲者引用的冷启动约 90 s（0.6B，H100）到 7–9 min（大模型，B200） |
| 沙箱内存 | Duma（字节）、Kata Pod 级 C/R（蚂蚁） | KVM COW + 增量快照 + UFFD lazy restore；VM 快照 | 1000 个空闲沙箱平均每个 322 MB → 13.11 MB |

三点共识：热切换复用的是 Pod 和进程成本，权重搬运和就绪校验仍在；Sleep 释放显存不等于
Kubernetes 释放设备；快照恢复要同时回答“状态是否一致”和“失败后怎么办”。
这条线和仓库里的 [模型生命周期](../../inference/model-lifecycle.md)
与 [GPU Pod 冷启动](../../kubernetes/gpu-pod-cold-start.md) 直接相连。

### 2. 沙箱的重心从“启动快”转向“暂停、恢复、数据、网络、边界”

Agent Infra 专场的 7 个议题几乎没有再比启动延迟，而是在补沙箱周围的东西：

- 状态：Kata Pod 级 Checkpoint/Restore 与六维 Suspend/Resume 契约（设计中，无性能数据）；
  Duma 的内存分层共享。
- 数据：OpenKruise Agents × JuiceFS，创建沙箱时动态挂载并签发按沙箱的短期凭证。
- 网络：小红书的 Agent 网关，入口管注册发现，出口做零侵入劫持、分级访问控制和
  MITM + JA4 指纹审计。
- 边界：SUSE 的 K3K 让“一个 Agent 一个虚拟集群”，适用于 Agent 要操作 Kubernetes 本身的场景。
- 供给：蚂蚁的多集群 VNode 算力池；openFuyao 的超节点池化（收益数字为占位符，属设计目标）。

[Agent Infra 笔记](../../../agent-infra/kcd-hangzhou-2026-agent-infra-zh.md)
把这些路线放在同一张表里对比，补充 [Agent 沙箱项目全景](../../../agent-infra/sandbox-landscape-2026-11-zh.md)
没有覆盖的层。

### 3. 推理编排从“一个模型一个池”走向多模型、多版本、异构硬件

- AIBrix 用 `ModelClaim` CRD 把模型实例从 GPU Pod 中解耦，配合 kvcached 让长尾小模型共享
  一张卡，资源消耗从“托管的模型总数”降到“活跃的模型数”。
- vivo 的不停服升级方案围绕 P/D 分离推理的版本隔离路由、PreDelete 卡控摘流和批次指标验收，
  讲者明确说明其中不少机制仍是目标设计。
- 摩尔线程以标准硬件插件把国产 GPU 接入 vLLM（vLLM-MUSA），并复用上游 Mooncake Connector；
  在单机 4P4D 的 A/B 实验里，llm-d 的前缀亲和路由使 TTFT P50 从 213.8 ms 降到 145.6 ms
  （约 -32%），前缀缓存命中率从 23.9% 升到 45.0%，P99 基本不变。
- vLLM 团队讲了 GLM-5.3-Flash（KDA + NoPE Sparse MLA 混合 MoE）的适配与优化：4×GB300 上
  吞吐@150 tok/s/user 由 5.1k 提升到 23.2k tok/s/chip（图中估读）；专用 decode 执行器把并发 1 的
  ITL 从 5.15 ms 降到 2.93 ms，但只支持 GB300 + TP4 + FP8 KV。

对应仓库文档：[AIBrix](../../inference/aibrix.md)、[PD 分离](../../inference/pd-disaggregation.md)、
[LoRA](../../inference/lora.md)、[模型架构](../../inference/model-architectures.md)。

### 4. 可观测的单位在变：从“请求”到“轨迹、证据链、首个异常边界、每 token 能耗”

| 议题 | 观测单位 | 要点 |
| --- | --- | --- |
| MiniMax 后训练数据链路 | 任务 → 记录 → 轨迹 | 各层就地判定、失败只归因一次，区分“完成”与“可用” |
| OTel GenAI SemConv | 一棵 trace 串起多 Agent | `invoke_workflow` / `invoke_agent` / `chat` / `execute_tool`；规范仍为 Development |
| 真假 TTFT（DaoCloud） | PD 路径上的第一个异常边界 | 4 组 8 个入口信号；案例有长 prompt 队头阻塞、单个慢 Rank 使吞吐 16K → 10K tok/s |
| 税务 Agent 证据链 | Span + Span Links | 运行记录是证据的基础，但本身不等于审计底稿 |
| 快手 Knsight | 只读 SRE Agent 的证据 | 规则负责确定部分，Agent 负责判断，处置由人确认 |
| Aitra（华为） | J/token | 单次实验比 AIBrix 低 33.6%（0.1181 vs 0.1778 J/token）；目前只有 Meter 已发布 |
| AI Vision（蚂蚁 × OceanBase） | 轨迹的语义视图 | 看得清 → 读得懂 → 改得好 |

详见 [可观测性笔记](../../observability/kcd-hangzhou-2026-observability-zh.md)；与已有的
[Agent OTel GenAI](../../observability/agent-otel-genai.md) 互补。

### 5. 利用率和成本回到台面：在离线混部与跨集群算力池

- 千问 App 的在离线 LLM 混部选择“整卡借还”而不是 GPU 共享：在线侧用
  `Replica = Total TPS ÷ Pod MaxTPS` 提前 1 小时算出实例数，每小时取最大值；联邦侧的 HPASet
  统一决策，成员集群只执行；一旦延迟越线、指标消失或下发失败，立即回滚到最大实例数。
  释放出的整卡以 Spot 语义借给离线推理，整集群 GPU 日均利用率提升约 50%
  （“全天弹性提升 160%”与“1.6 倍”的口径在 slides 里不一致）。
- 招商银行把 Agentic RL（训练）、推理服务和 Agent Infra 放进同一个 Kubernetes 共享平台，
  报告加速器利用率 35% → 60%+、推理单位成本降低 60% 以上，但没有给出基线和硬件。
- 蚂蚁的多集群算力池和 openFuyao 的超节点池化是同一方向：把单集群供给升级成全局资源池。

### 6. 社区层面：推理成为生产负载，Agent 成为贡献者

- CNCF 更新给出的口径：CNCF 项目贡献者 35 万（同比 +17%），全球云原生开发者 2120 万
  （同比 +36%），Kubernetes AI Conformance 参与者从 18 增长到 42，2025 年调查中三分之二的
  GenAI 组织在 Kubernetes 上标准化。
- 蚂蚁开源的分享关注社区本身：全球 CVE 发布量 2026 Q2 20,696 条 → Q3 36,962 条（+78.6%，
  口径是全球已发布记录，不是 AI 新造出的漏洞数）；Agent 的贡献需要“公开意图与约束、让行为
  可验证”，由人解释、判断并承担后果。
- 徐俊杰（Paco）的主题演讲对应仓库已有的
  [KEP-5972 Dynamic Containers](../2026-09-17/2026-09-17-kep-5972-dynamic-containers_zh.md)
  和 [Kubernetes v1.38 Agent 视角](../2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)；
  新增细节收录在 [Agent Infra 笔记](../../../agent-infra/kcd-hangzhou-2026-agent-infra-zh.md)。

## 全部议题

### 主题演讲

| 议题 | 讲者 / 公司 | 一句话结论 |
| --- | --- | --- |
| Accelerating Open Intelligence at Scale: the CNCF update | Haoyang Li（CNCF Asia） | 推理已是云原生的生产负载；llm-d 1.0、KubeRay、OpenShell、Agent Substrate 等围绕“受限资源 + 控制与安全”展开 |
| 从 Agentic RL 到 Agent Infra | 谭培翔（招商银行） | Train → Serve → Execute 共用一个 Kubernetes 平台；Auth Center + Tool Gateway + CubeSandbox 构成执行侧 |
| 当 Agent 加入协作，云原生社区里什么在变 | 王旭（蚂蚁开源） | 自动化出产物和证据，人负责解释和承担后果；Agent 的六类运行期压力可作评估清单 |
| 千问 App 在离线 LLM 混部 | 石太彬（千问） | 实例级弹性 + 整卡借还 + Spot 语义，越线即回滚 |
| 从 agent-sandbox 1.0 到 Dynamic Containers | 徐俊杰（Paco） | Pod / Actor / VM / Wasm 都在绕开 Pod 契约，KEP-5972 在 v1.38 以 Alpha 回应 |

主题演讲中的 Agent 相关内容见 [Agent Infra 笔记](../../../agent-infra/kcd-hangzhou-2026-agent-infra-zh.md)；
CNCF 更新和千问混部目前只在本文收录，补充几个细节。

**CNCF 更新**（数字来自 slides，部分引自第三方报告）：

- 过去 12 个月 CNCF 活动参会者 82,000，覆盖 50+ 个国家。
- 引用 Cisco 的报告：同一任务下 AI Agent 产生的网络流量比人类多 450%，其中约 70% 来自推理；
  AI 推理流量 8 个月增长 4 倍。OpenRouter 的统计显示，9 月最后一周 agentic API key 消耗的
  token 约为人类 API key 的 7 倍。
- 毕业项目（按 slides logo 识别）：Buildpacks、Karmada、Kubeflow、KubeVirt、Kyverno、
  OpenTelemetry、NATS；晋升 Incubating：CloudNativePG、Confidential Containers、Fluid、HAMi、
  K8GB、Meshery、Microcks、Open Cluster Management、Tekton；新 Sandbox 包括 KubeRay、llm-d、
  OpenShell、KAI Scheduler、gVisor、Higress 等。状态和日期请以 CNCF 项目页为准。
- demo 栈：Agent Substrate 上跑 1,000 个 Hermes agent，llm-d 路由到 vLLM / SGLang 异构池，
  flow control 按会员等级排优先级。
- 2027 年 KubeCon + CloudNativeCon：Barcelona 3/15–18，Shanghai 5/12–13，Yokohama 8/25–26，
  Bengaluru 9/9–10，New Orleans 11/8–11。

**千问混部的可复用方法**：

- 容量基线用两种方法标定 Pod MaxTPS：在线指标法（真实但偏保守）和真实压测法（精确但占用 GPU）。
  示例中压测给出 MaxTPS 约 500（496 TPS 仍在 SLO 内，636 TPS 首包延迟越线）。
- 延迟 SLO 达成率目标 99.9%，“先守 SLO，再谈利用率”。
- Spot 语义介于 Guaranteed 与 BestEffort 之间：不被内核压制，但可随时被抢占回收。
- 这套机制是千问内部实现，slides 没有给出 GPU 型号、卡数和离线吞吐收益。

### AI Infra & LLM Serving

| 议题 | 讲者 / 公司 | 一句话结论 |
| --- | --- | --- |
| Dragonfly + Nydus v3 | 戚文博、严松（字节跳动） | 镜像格式、P2P 和 Ondemand Layer 逐项叠加，41.2 s → 9.4 s |
| 从冷启动到热切换 | 霍智鑫、尹航（阿里云） | 常驻 Worker 热切换 + FMA 控制面，交接协议 Withdraw → Drain → Activate → Verify → Publish |
| vLLM × GLM 模型适配与优化 | Jared Wen（Inferact）、Chauncey Jiang（DaoCloud） | 混合注意力的 Hybrid KV Cache、KDA prefill checkpoint 与低并发专用 decode |
| 一张 GPU 跑 N 个模型 | CYJiang（摩尔线程）、毛希（字节跳动） | `ModelClaim` + kvcached，按活跃模型数而不是托管模型数计资源 |
| LoRA 不只是两个低秩矩阵 | 周仁爽（DaoCloud） | vLLM 支持带完整分类头的 Multi-LoRA Adapter（PR #53555） |
| 大模型推理服务不停服升级 | 张荣（vivo） | 版本隔离路由 + PreDelete 卡控摘流 + 批次指标验收（多为目标设计） |
| llm-d × vLLM-MUSA | 叶晓冬、薛景智（摩尔线程） | 国产 GPU 作为标准插件接入，P/D 分离与 KV 感知路由 TTFT P50 -32% |
| K8s GPU 检查点与恢复 | 范宝发、李越（DaoCloud） | Dynamo Snapshot 验证路径，KEP-2008 → KEP-5823 → KEP-6274 做成原生能力 |

### AI Observability & Reliability

| 议题 | 讲者 / 公司 | 一句话结论 |
| --- | --- | --- |
| 面向后训练的 Agent 数据生产链路可观测性 | Xuesen Cai（MiniMax） | 观测对象是“任务 → 记录 → 轨迹”，观测数据驱动准入、止损、重试 |
| OpenTelemetry GenAI SemConv | 饶子昊（OTel Approver） | 一棵 trace 串起 workflow、agent、模型调用、工具与 A2A |
| 真假 TTFT | Jerry Zhang、Nicole Li（DaoCloud） | 先找第一个异常边界，再做单项可回滚改动 |
| Trace 即审计底稿 | 刘丽（瞰略咨询） | Span Links 串起取数、规则、模型和复核，但运行记录不等于审计底稿 |
| Knsight | 吕波、魏冉（快手） | 只读多 Agent 诊断，Skill 沉淀经验，证据校验加人工审批 |
| Aitra | Jian Lin（华为） | 以 J/token 为目标、在 SLO 约束下控制副本数 |
| AI Vision | 张海立（蚂蚁 × OceanBase） | 采集 → 语义视图 → LLM Judge + 人工复核 + 回归验证 |

### Agent Infra

| 议题 | 讲者 / 公司 | 一句话结论 |
| --- | --- | --- |
| Kubernetes 多集群弹性算力池 | 明廷樟、王连平（蚂蚁集团） | VNode + 意图驱动联邦调度 + 跨集群 Spot 额度 + 联邦预热池（无实测数据） |
| Agent Sandbox 的暂停与恢复 | 李亚南（蚂蚁集团 / Kata） | Pod 级 VM 快照（WIP）、六维 Suspend/Resume 契约、两条编排路径 |
| 从 Agent 注册到流量治理 | 小红书云原生网关团队 | 入口注册发现 + 出口零侵入劫持、分级策略、动态 MITM + JA4 审计 |
| 使用 K3K 为 AI Agent 构建隔离环境 | 王海龙（SUSE） | One Agent, One Cluster，独立 API Server 和 CRD |
| 超节点架构重构 Agent 沙箱 | 李爱华（openFuyao） | 超节点池化状态存储与两级并发调度（收益为占位符） |
| Agent Sandbox 规模化：数据如何跟上弹性计算 | 苏雅诗、葛瑛琦（阿里云）、于清淼（JuiceData） | 创建时动态挂载、按沙箱短期凭证、启动并行化 |
| Duma 容器沙箱快照与内存分层共享 | Jiewen Hai、Zhiheng Tao（字节跳动） | KVM COW + Strata + UFFD，1000 个空闲沙箱总物理内存 -95.9% |

## 怎么读这批材料

1. 先看数据条件。多数数字是单次实验、讲者引用或设计目标；Agent Infra 专场里有几份 deck
   只有设计意图或占位符。
2. 区分“上游开源能力”和“厂商内部实现”。vLLM、llm-d、AIBrix、Dragonfly、Nydus、OpenKruise
   Agents、K3K、OpenTelemetry 属于前者；HPASet、Duma、EdithAI 网关属于后者，
   slides 没有给出开源地址；FMA 的开源状态 slides 未说明。
3. 把议题映射回层：镜像 → 权重与进程 → GPU 状态 → 沙箱状态是同一条“冷启动”链上的不同环节，
   组合使用才有意义。
4. Kubernetes 原生化的进度要看 KEP 而不是演示：KEP-6274（GPU checkpoint 的多 GPU 语义）
   据 slides 推迟到 v1.39，KEP-5972 在 v1.38 为 Alpha。

## 参考

- [KCD Hangzhou 2026 slides（cncf/presentations）](https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28)
- [Agent 沙箱项目全景（2026-11）](../../../agent-infra/sandbox-landscape-2026-11-zh.md)
- [Agent 沙箱控制面（2026-10）](../../../agent-infra/sandbox-control-planes-zh.md)
