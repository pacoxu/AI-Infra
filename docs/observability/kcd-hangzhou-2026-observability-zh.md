---
status: Active
maintainer: pacoxu
date: 2026-12-08
last_updated: 2026-12-08
tags: kcd-hangzhou, observability, opentelemetry, genai-semconv, ttft, pd-disaggregation, sre-agent, energy-efficiency, agent-evaluation, post-training
canonical_path: docs/observability/kcd-hangzhou-2026-observability-zh.md
source_urls:
  - https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability
  - https://github.com/open-telemetry/semantic-conventions-genai/issues/609
  - https://github.com/open-telemetry/semantic-conventions-genai/issues/533
  - https://github.com/aitra-ai
  - https://github.com/aitra-ai/aitra-meter
  - https://github.com/antgroup/ai-vision
  - https://github.com/oceanbase/seekdb
  - https://github.com/NVIDIA/NeMo-Relay
  - https://github.com/langchain-ai/langchain
---

# KCD Hangzhou 2026：AI Observability & Reliability 专场速览

> **注意：** 本文部分内容由 AI 辅助整理。数字取自讲者 slides（厂商自报或单次运行，除非另有说明），
> 条件已尽量随数字写出。使用前请对照上游仓库和原始 slides 核实。

KCD Hangzhou 2026（2026-11-28）的 "AI Observability & Reliability" 专场共 7 个议题。
本文不逐页复述，只提炼每个议题的设计思路、可复用的部分和需要核实的地方。
Agent、工具、沙箱的 trace 关联规范见 [agent-otel-genai.md](./agent-otel-genai.md)，本文不重复。

## 先说结论

1. **观测单元从“请求”变成“轨迹”。** MiniMax（Obs-01）观测“任务 → 记录 → 轨迹”，
   并区分“完成”与“可用”；OTel GenAI（Obs-02）用 `invoke_workflow` / `invoke_agent` /
   `chat` / `execute_tool` 一棵树串起多 Agent；AI Vision（Obs-07）区分 Run / Trace /
   Thread / Trajectory。HTTP 200 加 `stop_reason=refusal` 这类“协议成功、语义失败”必须被表达出来。
2. **证据链是 Agent 可观测的第二个用途。** 税务 Agent（Obs-04）用 Span Links 表达“结论 ← 依据”，
   快手 Knsight（Obs-05）要求报告引用的证据 ID、工具和参数与实际采集一致。
   两者都强调：记录“做了什么”，不解释模型内部。
3. **TTFT 要沿 PD 请求路径拆开看。** DaoCloud（Obs-03）用 4 组 8 个入口信号定位“第一个异常边界”，
   再按需打开 Prefill / KV / 传输 / Decode / GPU 证据；案例里的瓶颈是队头阻塞、慢 Rank 和 GPU 假忙，
   而不是缺 GPU。每次只做一个可回滚的改动，回滚条件事先写好。
4. **能耗正在变成 SLO 之外的第二个维度。** Aitra（Obs-06）用 J/token 做目标，
   并提醒稳态 J/token 低估成本：256 请求场景下启动能耗占 57–85%。
   但其副本控制对比只是单次运行，且只有 Meter 已发布。
5. **Agent 评测要闭环，并防止“得分不可信”。** MiniMax 的 reward hacking 防护（Obs-01）、
   OTel 的“观测 → 评估 → 标注 → 实验”（Obs-02）、AI Vision 的 LLM Judge 加代码评测器双信号
   （Obs-07）都把评测接回 Badcase 复核和回归验证。
6. **确定性流程加 Agent 归因，是生产落地的共同做法。** 税务审核、Knsight、后训练平台的判定
   都是“规则做确定的、Agent 做需要判断的、人确认处置”；Knsight 推理阶段只读，记忆默认关闭。

## 议题速览

| ID | 讲者与公司 | 主题 | 一句话结论 |
| --- | --- | --- | --- |
| Obs-01 | Xuesen Cai，MiniMax | [面向后训练的 Agent 数据生产链路可观测性][s-obs01] | 观测“任务→记录→轨迹”，每层就地归因一次、判定仅一次，观测数据直接驱动准入、止损和重试 |
| Obs-02 | 饶子昊（Steve Rao），OTel Approver | [OpenTelemetry GenAI SemConv 的规范设计与实践][s-obs02] | 规范仍为 Development；一棵 trace 可表达多 Agent、Skill、A2A，并接入评估闭环 |
| Obs-03 | Jerry Zhang、Nicole Li，DaoCloud | [真假 TTFT：从 GPU 到 Token 的可观测性][s-obs03] | 沿 PD 路径用 8 个信号找到第一个异常边界，再取证，只做一个可回滚的改动 |
| Obs-04 | 刘丽，北京瞰略咨询 | [Trace 即审计底稿：Agent 证据链][s-obs04] | 用 Span Links 把结论与依据关联，双管道隔离敏感数据；运行记录不等于审计底稿 |
| Obs-05 | 吕波、魏冉，快手 | [Knsight：SRE Agent 故障诊断][s-obs05] | 只读诊断 Agent：Skill 加证据探索加多 Agent 编排，报告必须可回放校验 |
| Obs-06 | Jian Lin，华为 / Aitra 社区 | [从推理指标到可靠性决策：性能与能效][s-obs06] | 以 J/token 为目标做 SLO 内的副本控制，演示比 AIBrix 低 33.6%，仅单次运行 |
| Obs-07 | 张海立，LangChain / OceanBase 社区大使 | [从任务轨迹到质量改进：AI Vision][s-obs07] | 看得清、读得懂、改得好；在线评测加人工复核加回归验证 |

## 逐个议题

### Obs-01：面向后训练的 Agent 数据生产链路可观测性（MiniMax）

**讲者与公司**：Xuesen Cai，MiniMax，后训练工程平台数据面。

**解决什么问题**：后训练平台的采样（沙盒里批量跑任务，记录轨迹产 SFT 数据）与评测共用
“调度 → 沙盒 → Agent → 模型网关”链路。“请求成功”不够用：HTTP 200、SSE 有效、有内容，
仍可能是 `stop_reason = refusal`。讲者引用了 OTel GenAI 讨论 issues #609 和 #533。

**核心做法**：

- 观测单元是“任务 → 记录（任务 × 轮次）→ 轨迹”，覆盖调度、沙盒、Agent 编排、模型网关、评分。
- 观测直接驱动控制：
  - 准入：网关成功率、上游可用速率、推理集群负载、沙盒启动排队共同调节放行速度。
  - 止损：失败率超阈值自动停止并通知；模型部署被回收则原地等待，不消耗重试次数与预算。
  - 重试：平台故障自动重试，配置问题交用户，拒答和上下文超长不重试。
- 归因两条原则：在发生处只归因一次；真实原因不被后续环节的报错覆盖。
- 三态结论：成功、失败、完成但带标注（数据保留，由使用方决定是否采用）。
  网关内模型拒答、输出达到长度上限算“成功但需标注”，不计失败。
- 判定仅一次、写入后不可改；事件查询失败也出结论并注明“缺少事件”。
- 沙盒：创建成功不等于环境可用；进程被终止时综合终止事件、停止记录和退出码判断责任方。
- 评测：对象是 Model × Harness（Claude Code、Codex、mini-SWE-agent、Terminus 2 等）。
  四个难点的对策：
  - 题目与判分可靠：评分项从做错的地方反推，可程序判定的写成代码测试，其余交 judge。
  - 评测集长期有效：某评分项全部判 NO 则删除并重算；评分文件记录内容哈希，按日期区分模型别名。
  - 指标：Pass Avg、Pass@k、Pass^k，Token 与轮次的 P50/P90/P99，工具调用分布；得分要和 Token 一起看。
  - Reward hacking：拦截对上游仓库的访问，题目文件哈希校验，作答与判分分属不同沙箱，
    模型别名绑定（出现非目标模型调用即判 fail），检测 Agent 按 P0/P1/P2 审计整次轨迹。

**关键数据**：本讲以方法论为主，没有吞吐、成本、准确率类数字。slides 中的数字均为示例或截图：
执行时间线示例 30 个事件、5 次模型调用，`model.request` 耗时 43.22 s；
拒答示例为 HTTP 200、`stop_reason: "refusal"`、`input_tokens: 412`、`output_tokens: 0`。
Token 分布图是示意，Artificial Analysis 的图来自公开榜单，不是 MiniMax 数据。

**开源与链接**：

- 可复现：OTel GenAI 的 `invoke_agent` → `chat` → `execute_tool`、事件 `gen_ai.evaluation.result`、
  Pass@k 与 Pass^k 指标体系、reward hacking 防护思路。
- 内部实现：调度、沙盒、事件服务、模型网关，JFS、OSS、Kafka、SelectDB 存储，内部评测集和评分文件。
  事件 SDK 是否开源、是否直接导出 OTel，slides 未说明。
- 上游讨论：[semantic-conventions-genai #609][gh-genai-609]、[#533][gh-genai-533]。

**局限与待核实**：没有规模、成功率、重试比例或前后对比，收益无法量化；准入与止损阈值未公开；
“参与 loss 的 token 占比”等指标口径未展开。

### Obs-02：OpenTelemetry GenAI SemConv 的规范设计与实践

**讲者与公司**：饶子昊（Steve Rao），OpenTelemetry Approver。slides 未标注所属公司，
但提到 LoongSuite 由阿里巴巴与蚂蚁联合建模、2026 年开源。

**解决什么问题**：多 Agent、Skill、跨服务委派场景需要统一的 span 命名与属性，
并需要跨语言、低侵入的采集工具。

> **规范状态：** GenAI 语义约定在讲者 slides 中标注为 **Development**，属性名可能变化。
> 下文标注“Development”的 span 与属性均不应写死在告警规则里。

**核心做法**：

- 演进（讲者给出的时间点）：OTel 2019.05 → 2021.08 进入 CNCF 孵化 → 2026.05 从 CNCF 毕业；
  GenAI 约定 2024.04 模型推理、2025.04 Agent 执行、2026.10 A2A 通信。
- 贯穿示例（包裹查询）：

```text
invoke_workflow parcel
└ invoke_agent coordinator
   ├ chat planner
   └ invoke_agent tracking
      ├ execute_tool order.lookup
      ├ execute_tool parcel.track
      └ chat reply
```

- Skill 不新增 span 类型，复用 `execute_tool`，用 `gen_ai.skill.*` 补充身份、来源和资源
  （均为 Development）：
  - `execute_tool load_skill`：`gen_ai.skill.name`、`gen_ai.skill.source.uri`
  - `execute_tool read_skill_resource`：`gen_ai.skill.name`、`gen_ai.skill.resource.name`
  - `execute_tool exec`：`gen_ai.skill.resource.name`、`process.executable.name`、`process.exit.code`
  - 敏感信息：`gen_ai.skill.description` 与 `source.uri` 可能含敏感信息，
    来源 URI 应去掉凭证，不记录临时物化路径。
- A2A（HTTP+JSON 绑定）：调用方 `invoke_agent <远程 Agent>`（CLIENT）→ `SendMessage`（CLIENT）→
  `POST /message:send`（CLIENT）；接收方 `SendMessage`（SERVER）→ `invoke_agent`（INTERNAL）→
  `chat <模型名>`（CLIENT）。HTTP 客户端注入 `traceparent`，服务端提取，两端进入同一条 trace。
  属性：`a2a.method.name`（必填）、`a2a.message.id`、`a2a.task.id`、`a2a.task.state`、
  `gen_ai.conversation.id`、`gen_ai.agent.name`；后几项有“仅出现一个不同值时才记录”的条件。
  流式调用的 `SendStreamingMessage` 要在响应流消费结束时才关闭 span。
- 采集分层：探针截获 SDK 或框架调用，GenAI Utils 公共层统一生命周期与语义映射：
  Python `opentelemetry-util-genai`（`TelemetryHandler`），Java `com.alibaba.loongsuite:otel-util-genai`，
  Node.js `@loongsuite/otel-util-genai`，Go 用 `otel go build` 编译期注入（当前主干要求 Go 1.25+，
  普通 `go build` 不会获得探针）。
- 优化闭环：观测（trace 整理为 ATIF 执行轨迹）→ 评估 → 标注（回写 Dataset）→ 实验
  （固定数据集与评估器，只替换 Agent、Prompt 或 harness 版本）。

**关键数据**：本讲无性能 benchmark。示例：评估器“包裹签收状态与工具证据一致性”，
故障版 0 分、修复版 1 分（故障原因是 `description.contains("签收")` 把“尚未签收”也命中；
修复为 `status == IN_TRANSIT`）。平台截图中 `invoke_workflow parcel` 20 s、
`invoke_agent tracking` 17.8 s、`parcel.track` 12 s，与另一页的“10 秒”不是同一次运行。

**开源与链接**：OTel GenAI Semantic Conventions（Development）、`opentelemetry-util-genai`、
`opentelemetry-python-genai`、`otel go build`、OpenAI Java SDK instrumentation 属上游；
LoongSuite 属阿里与蚂蚁的发行版扩展；评估、标注、实验的演示平台未具名。slides 未给出 GitHub 链接。

**局限与待核实**：Skill 页写 `agent.name`、`conversation.id`，A2A 页写 `gen_ai.agent.name`、
`gen_ai.conversation.id`，slides 未说明是否同指；`gen_ai.skill.*` 与 A2A 属性是否已合入
上游正式版本未说明；ATIF 未展开定义；截图里的 `gen_ai.model_name`、`gen_ai.span.kind`
是否属于规范 slides 也未说明。

### Obs-03：真假 TTFT——LLM 推理从 GPU 到 Token 的可观测性（DaoCloud）

**讲者与公司**：Jerry Zhang（SRE）、Nicole Li（推理加速团队），DaoCloud。所讲问题来自生产的
PD 分离集群。

**解决什么问题**：2026-08-18 前后一次事故中，TTFT P95 告警（阈值 > 800 ms）持续 11:00–13:05，
12 块面板每块都对，却没有一块告诉你下一步看哪里。TTFT = 网关耗时 + Prefill 耗时 + KV 传输耗时 +
Decode 首个 Token 耗时，PD 分离多出一个 KV 交接边界。

**核心做法**：沿 Gateway → PD Router → Prefill → KV Handoff → Decode 的路径，先看 4 组信号：

| 步骤 | 指标（原样） | 判断 |
| --- | --- | --- |
| 1 入口健康 | `llm_d_epp_ready_endpoints`、`llm_d_epp_request_error_total` | 就绪端点下降且 5xx 上升查端点容量；稳定且 429 上升查准入与限额；稳定但变慢则往下 |
| 2 请求负载 | `rate(vllm:request_success_total)`、`vllm:*_tokens_total` | RPS 相同，1K 与 16K prompt 工作量不同；输入 TPM 上升且 TTFT 上升先查 Prefill |
| 3 用户 SLO | `vllm:time_to_first_token_seconds`、`vllm:time_per_output_token_seconds` | TPOT 上升且输出并发上升先查 Decode |
| 4 PD 阶段 | `vllm:num_requests_waiting{role=P}`、`vllm:num_requests_waiting{role=D}` | TTFT 上升且 P 等待上升查 Prefill；P/D 队列都平且传输 P99 上升查 KV 交接 |

- 这些信号只负责定位“下一张 proof”，KV、GPU、NIXL、拓扑仅在边界指向它们时才打开；
  不把信号压成单一健康分。
- 改动纪律：观察 → 假设 → 单项改动 → 持续观测 → 验证。保留条件（P 队列趋稳、TTFT 尾部改善、
  下游无新增压力）和回滚条件（Decode 或 KV 压力上升、总 Token/s 下降）必须在改动前写下，
  即使 TTFT 改善也要回滚。
- Prefill TTFT 的四个因素：未缓存 Token 数；靠后分块计算更贵；队头阻塞（分离 `request_queue_time`
  与 `request_prefill_time` 取证）；分块大小取舍。
- KV 传输为零时延迟也会“正常”：检查顺序为传输字节（`agent_tx_bytes`）→ 传输耗时
  （`agent_xfer_time_us` P99 加每次传输字节数）→ 失败与过期（`agent_errors_total` 加过期请求数）；
  静默过期可能表现为 Prefill 排队而错误计数仍为 0。
- 面板演进：V1 按组件、V2 沿 PD 路径、V3 按行动路径（信号 → 取证 → 一个可回滚的动作加验证条件）。

**三个生产案例**：

1. 长提示词挡住已命中缓存的请求：入口稳定，TTFT P95 上升、TPOT P95 持平，前缀命中率不变，
   Prefill 等待 1 → 150，排队耗时远大于计算耗时。结论是队头阻塞，不是容量不足；
   动作是在路由层按前缀命中预估和 prompt 长度分队列并限制队深。
2. 一个慢 Rank 拖低整个 TP 组：TTFT 持平、TPOT 上升，KV 压力与排队随后升高（讲者标注为机制推断）。
   用 DCGM 找异常 GPU，再用 NCCL 初始化日志把 Rank 映射到物理卡（重启后须重新映射）。
3. GPU 假忙：利用率 90% 但 SM Occupancy 偏低，GPU 数量翻倍吞吐仅提升 15%。

**关键数据**：

- 开场事故（生产，面板截图）：TTFT 均值面板仍显示 681 ms；TTFT Max 面板 P95 41.1 分钟、P99 42.3 分钟；
  TPOT Max 面板 P50 25 ms、P95 145 ms、P99 149 ms；`local_evictions` 峰值 689 ops/s。
- 案例 2（实测）：输出吞吐 16K → 10K Token/s，TPOT 21 ms → 47 ms，GPU 数量不变；
  同组 4 个 Rank 的 GPU 利用率为 88% / 91% / 34% / 89%，均值约 75%，掩盖了慢 Rank。
- 案例 3：GPU 利用率 90%，GPU 数量 ×2 时吞吐仅 +15%（notes 口述为“不到 15%”）；
  “单卡比同组中位数慢 1 秒以上即视为拖慢整体”是经验规则。
- 讲者明确说明的非实测算例：队头阻塞示例 9.0 s → 1.1 s 是算例，不是改后实测；
  144K prompt 下 512 token 分块 72.7 s、8192 token 分块 35.8 s 来自公开基准。

**开源与链接**：vLLM、SGLang、llm-d（`llm_d_epp_*`）、NIXL、DCGM、NCCL 的指标与诊断逻辑可直接复现；
GAIE 在 slides 中未展开（补充：通常指 Gateway API Inference Extension）。V1–V3 面板和路由分流实现为
DaoCloud 内部实践，未公开。slides 未给出版本号或 KEP 链接。

**局限与待核实**：

- 开场事故的 TTFT 口径不一致（“41.1 分钟”“856 ms → 41 分钟”，notes 还有“800 ms → 10 min → 最高 41 min”）。
- 689 次/秒的 KV 驱逐与队头阻塞根因的关系没有给出改后实测。
- `vllm:num_requests_waiting{role=P/D}` 的 `role` 标签和 `agent_*` 指标来源版本、是否需要自行打标，slides 未说明。

### Obs-04：Trace 即审计底稿——Agent 证据链（税务审核）

**讲者与公司**：刘丽，北京瞰略咨询管理有限公司 CEO（注册会计师、注册税务师），税务审核智能体团队。

**解决什么问题**：税务审核是“大数据加强规则”场景（18 个税种，单企业单年度可达上百万条数据）。
生成式 AI 带来三项风险：幻觉、过程不可见、结果不稳定（同一数据、提示词、模型重跑，取数出现多处差异，
未给次数）。设计原则是敏感数据受控、过程留痕、规则可审阅。

**核心做法**：

- 分工：程序做强规则与强计算，AI 做识别归类与分析判断，人工复核并留痕。
  AI 不直连数据库，所有数据经接口调取。
- 每一步由 OpenTelemetry 记录：调取了哪些数据、用了哪版规则和模型、产出什么、谁复核。
  收益：可观测、可追踪、可评估（调整规则或模型后自动找出受影响的结论）。
- 证据图：用 Span Links 把结论与依据关联，终点是“经复核确认的应补税额”；节点分模型判断、程序计算、
  人工复核、数据记录四类，连线宽度表示金额贡献比例。讲者强调 OTel 只提供关联机制，
  证据类型与关系由业务自己定义。
- 双管道：同一条记录，明文进受控证据库（如 `tax.amount`），脱敏后进观测后端；
  Collector 脱敏，HMAC 指纹用于核对而不留原文，RFC 3161 可信时间戳用于第三方时间证明。
  已知限制：link 属性 `provenance.weight` 不进入观测管道（Collector 不能处理 link 属性）。

**关键数据**：

- 印花税审核智能体：单企业单年度审核用时约 1 个工作日 → 约 1 小时（未给样本量和基线口径）。
- 一次完整审核记录有 852 条依据关联，全部可解析（统计口径未说明）。
- 演示样例（`execute_tool recalc`，确认第 10 项）：`tax.amount` 16,402.72、`tax.declared` 11,159.38、
  `tax.variance` 5,243.34，`provenance.weight` 91.36%；观测侧 `redaction.masked.count` = 5。
- 时间戳验证：证据批次 EV-0020 原件核验成功，同批次改动 1 个字节后核验失败。
- 演示环境为复制项目、数据已脱敏。

**开源与链接**：OTel Span、Span Links、Collector 加 HMAC 加 RFC 3161 的模式可用开源组件复现；
`tax.*` 属性和证据类型是税务业务语义。个人主页 github.com/liulisunshine。

**局限与待核实**：题目写“OTel GenAI 规范”，但 slides 没有展示任何 `gen_ai.*` 属性或版本；
Collector 用哪个 processor、后端、采样策略未说明；准确率、漏报率未给出；
讲者明确说明运行记录本身不等于审计底稿，仍需证据留存、复核和时间戳。

### Obs-05：Knsight——快手 SRE Agent 故障诊断

**讲者与公司**：吕波、魏冉，快手。论文：Bo Lyu, Hongge He, Xueqi Wang,
"Knsight: Self-Evolving Agentic System for Production Cloud Root Cause Analysis"，
EMNLP 2026 Industry Track（slides 结束页只有图片入口，无文本 URL）。

**解决什么问题**：诊断三问：异常从何时开始、哪个组件先出问题、原因是什么。
slides 图中的痛点数字（专家 70% 时间碎片化诊断、同类问题重复排查 5+ 次、80% 知识未沉淀、
98% 团队无共享机制）来源未说明，speaker notes 写有“未经核实数值删除”，本文不作依据。

**核心做法**：

- 总体：专家经验沉淀为 Skill，用指标、日志、调用链验证原因，主 Agent 编排领域 Agent 与工具；
  输出“异常时间 + 故障组件 + 原因”，附可回放证据。推理阶段只读，一期不开放重启、回滚。
- 多模态：Visioner（VLM）看热力图、延迟叠加曲线和 7 天基线对比；调用链图配 JSON 统计值，
  避免模型凭图估数。案例：Bank 数据 120 分钟窗口、18 个候选组件，热力图加局部放大把起点标为第 47 分钟；
  讲者提醒热区不等于根因。
- RoT（Recursive Observation and Thinking）：三个动作 refine（缩小候选组件）、zoom（缩短时间窗）、
  stop（汇总证据与未解决问题）；程序校验新范围必须在原范围内、总步数有上限；
  触顶停止时报告必须写明未解决项，不能声称已确认根因。
- Skill 自演进（论文图）：人工确认 → 别名替换（租户隔离）→ 源故障回放校验 → 提交 → Skill 库。
  检索阈值 Jaccard ≥ 0.6 或 cos ≥ 0.85，top-K = 3，Faiss 按租户 ACL；
  漂移检测窗口 N = 500，成功率 < 50% 自动下线。副标题强调无权重更新。
- 证据校验（内部 Go 代码）：按 SessionID + RunID 查证据 ID；来源未被采集则报错；
  `VerifyDigest()` 不匹配报错；工具名与参数必须与被采集的一致。通过校验不等于结论正确。
- 记忆默认关闭：读写是两个独立开关，要求历史才允许读，明确“记住”才允许写，
  被拦截返回 `[MEMORY_READ_BLOCKED]`；历史只提供线索，不能替代本次工具数据。
- 人工审批：`ApprovalTool` 触发中断，Checkpoint 保存进度，审批后恢复。

**关键数据**：没有整体准确率、MTTR 或覆盖率。Fig.1 的 incident @1 为 23 步 / 13.9 min MTTA、
@2 为 13 步 / 6.9 min MTTA，只是个案示意。论文中 100 个 Bank 错误或部分正确案例的失败模式分布
（不是发生率）：定位到相邻服务 31%，图表误读 28%，过早停止 24%，选错领域 Agent 17%。

**开源与链接**：评测使用 OpenRCA 评测接口（来自 notes），向量检索用 Faiss；平台代码为快手内部，
未给 GitHub 链接、版本或 CNCF 状态。

**局限与待核实**：slide 写“基于 RL 反馈的在线动态图变更”，而 notes 与论文强调无权重更新，
应以论文为准；平台图是架构示意而非线上现状；上线规模和节省人力未给出。

### Obs-06：Aitra——从推理指标到可靠性决策（性能与能效）

**讲者与公司**：Jian Lin 博士，SODA Foundation 与 Aitra 社区高级技术专家，华为。
Aitra 为 Apache 2.0，SODA Foundation 是 Linux Foundation 项目。

**解决什么问题**：调度器看不到电力，电力系统看不到工作负载。讲者引用微软 OCP Global Summit 2026
演讲和 ASPLOS 2024 论文：微软 LLM 推理集群实测约 21% 电力余量未使用；
功率超卖最多可再提升 20%（Azure Cobalt 200，保护关键 VM 的前提下，微软自报）。

**核心做法**：

- 定位为“AI 基础设施的开放智能层”：Meter 观测 → Insights / Advisor 决策 → Pilot 执行 → Meter 验证。
  Meter 是节点 agent，读取 GPU、CPU、PDU 能耗与 token 数得到 J/token；
  Graph 建模工作负载到供电域的关系；Pilot 经现有控制面在策略内执行已批准的建议。
- 计算-功率协同 Agent（CPCA）范围严格限定：vLLM 文本生成、每 Pod 独占 GPU、仅副本控制，
  不声称支持 GPU power-cap 或通用生产优化。闭环为 Prepare（冻结负载、封存 profile）→ Observe →
  Decide → Approval gate（Grant / Lease，不是 K8s RBAC）→ Execute → Verify。
  注意 scale 写入不能证明 GPU 已释放。
- 与 Kthena 的集成仅是未来提案，未实现：每个目标只有一个副本决策所有者，
  ModelServing 的 replicas 是 ServingGroup 数，不是 Pod 或 GPU 数。

**关键数据**：

动态负载实验条件：Qwen2.5-7B-Instruct 文本问答，vLLM BF16，最大输出 256 tokens，
共享 720 s Poisson trace、15036 个请求、计划 QPS 12/21/30、初始 4 副本。
SLO：TTFT p99 ≤ 2000 ms，TPOT p99 ≤ 100 ms/token，完成率 ≥ 99%，goodput ≥ 95%。

| 策略 | J/token | GPU 能耗 kJ | TTFT p99 ms | TPOT p99 ms/token | Goodput | 副本路径 |
| --- | --- | --- | --- | --- | --- | --- |
| Aitra CPCA | 0.1181 | 392.5 | 178.4 | 28.2 | 99.993% | 4→1→2→1 |
| AIBrix | 0.1778 | 591.0 | 126.4 | 14.9 | 100.00% | 4→1→2→3→2 |
| KEDA/HPA 按 `num_requests_waiting` | 0.1501 | 498.5 | 11,435.4 | 46.1 | 81.56% | 4→3→2→1→2→3→4→3→2→1 |
| KEDA/HPA 按 `gpu_power_watts` | 0.2369 | 787.4 | 107.6 | 13.2 | 100.00% | 4→3 |

- Aitra 的 J/token 比 AIBrix 低 33.6%，比 GPU 功率基线低 50.1%；队列基线未达 SLO（18/23 窗口通过），
  不能做等质量比较。Aitra 不是延迟最低的策略。
- 该结果是单次运行的描述性证据（`historicalComparisonQualified=false`），能耗为归因中点而非整机能耗，
  AIBrix 使用的是成功的重跑结果（原失败运行被排除）。

Benchmark（harness ml-energy/benchmark v3.0，单台 8×H100，2026 年 4–9 月共 185 次有效运行，
16 个开源权重模型、vLLM 与 SGLang，“参考数据，不是排名”）：

- 生命周期能耗：生命周期 J/token = （启动 + 256 个请求 + 释放能耗）÷ 输出 token。
  启动耗时 144–832 s、42–293 Wh，占该场景每次运行 GPU 能耗的 57–85%。
  例：gpt-oss-120b 稳态 0.323 J/token，生命周期 2.31 J/token（7.1×）；
  DeepSeek-V4-Flash-0731 稳态 3.848，生命周期 8.29（2.2×）。
- 并发扫描（text chat，并发 8 → 128）：8 条扫描中 7 条 J/token 降到 1/3–1/7，
  同时每 token 时间从 8–15 ms 升到 21–54 ms；DeepSeek-V4-Flash 的 vLLM 配置仅降到 1/1.3，
  每 token 时间从 13 ms 升到 237 ms。
- 7B / 单 GPU 的 CPCA 实验与 8 GPU 大模型 benchmark 数字不可直接比较。

**开源与链接**：[github.com/aitra-ai][gh-aitra]；`aitra-meter` 单个 Helm chart 安装，
Meter v0.3.0 是目前唯一发布的组件，Graph、Insights、Advisor、Pilot 为设计阶段。
路线图（计划，非承诺）：Meter 1.0 在 Q4 2026，Aitra 1.0 打包于 2027 年 12 月 Open Source Summit Japan，
讲者表述为“到 2027 年 12 月 Aitra 测量并推荐，Pilot 自 2028 年起执行”。
DCGM 的 `DCGM_FI_DEV_POWER_USAGE` 用作功率基线指标。

**局限与待核实**：单次运行无重复和置信区间；Kthena 集成、Pilot 均未实现；
slides 未给 CNCF 状态；EMS 标签含义不明。

### Obs-07：从任务轨迹到质量改进——Ant AI Vision

**讲者与公司**：张海立（沧海九粟），LangChain 与 OceanBase 社区大使；产品为 Ant AI Vision
（蚂蚁可观测团队与 OceanBase，仓库 antgroup/ai-vision）。

**解决什么问题**：Agent 的任务轨迹很长，需要“看得清”原始运行、“读得懂”其中的 MCP、Skill、决策、
记忆行为，并把发现变成可验证的改进。引用 LangChain《State of Agent Engineering》（2025-11-18 至
12-02，n = 1,340，自报）：57.3% 已在生产运行 Agent，89% 有某种观测，52.4% 做离线评测，
37.3% 做在线评测。

**核心做法**：

- 概念辨析：Run 是一次工作单元，Trace 是一次操作的 Run 树，Thread 聚合多轮 Trace，
  Trajectory 是跨轮消息序列，是同一份数据的另一种视图，不是 Trace 之下的一层。
- 看得清：SDK、Callback、OTLP 三种接入；12 个框架有集成示例，复用 Langfuse SDK 与 NeMo Relay；
  按状态、耗时、token、成本、模型、工具、节点类型过滤，命中节点保留祖先。
- 读得懂：在原始 span 属性（如 `agentic.tool.type = mcp`）之上增强出执行过程、MCP、Skill、决策、
  记忆视图，并可回到源 Run；能力取决于实际采集到的字段。
- 改得好：LLM-as-Judge 加 CodeEvaluator 对已采集 trace 异步评测，再经人工复核（“已成立”不等于已修复）
  和回归验证。
- 演示：Deep Agents 研究任务，基线检索器没有版本过滤，返回 1.x 证据，模型诚实拒绝；
  修复是在 MCP 检索前按 `target_major` 过滤。LLM Judge 给出 `answer_evidence_fit=good`，
  而 CodeEvaluator `retrieved_version_match` 判基线 BAD、修复后 GOOD，两个信号分开保留。
  根因在检索层，不在模型。

**关键数据**：

- 演示：每个版本 9 次真实模型调用、51 个 span；单次对比是集成演示，不是质量 benchmark。
- 成本（DeepSeek-V3.2 on SiliconFlow，估算，非厂商账单）：总计 USD 0.00463486；
  输入 13,020 token（6,748 普通加 6,272 缓存命中）、输出 272。
  调用 2（6,909 tokens，USD 0.000807015）比调用 1（6,383 tokens，USD 0.00382784）更便宜，
  因为命中缓存。价格规则可对已有 trace 重算，无需重跑模型。
- 质量看板（72 条轨迹、5 项检查等）和增强视图截图均为本地模拟数据，不是真实质量数字。

**开源与链接**：[antgroup/ai-vision][gh-aivision]（GA 状态未说明）；存储为 OceanBase（团队）与
[seekdb][gh-seekdb]（个人或本地）；接入 Langfuse 协议、OTLP、[NVIDIA/NeMo-Relay][gh-nemorelay]；
LangSmith 协议与 Lakebase 标为后续。OTel GenAI 命名只出现了 `gen_ai.tool.call.result.content`
（Development 阶段），`agentic.tool.type`、`arguments.target_major`、`result.major` 为产品自定义属性。

**局限与待核实**：没有采集开销、吞吐或存储规模数据；评测链路中数据库驱动多返回
`updated_at`（datetime）列，导致沙箱 JSON 传输失败，用 SQL 视图规避，修复计划未说明；
slides 中的 notes 路径为讲者本地路径，应忽略。

## 可复用的检查清单

1. **TTFT 回归先分诊**：按 Gateway → PD Router → Prefill → KV Handoff → Decode 的顺序，
   先看入口健康（就绪端点、错误）、请求负载（用 token 而不是 RPS）、TTFT 与 TPOT 是否分叉、
   P/D 等待数，再决定打开哪一类证据。（Obs-03）
2. **把排队时间和计算时间分开记**：同时采集 `request_queue_time` 与 `request_prefill_time`，
   命中率高也不能救排在长 prompt 后面的请求。（Obs-03）
3. **PD 分离先确认“有没有传”**：传输字节、传输耗时、失败与过期，按这个顺序检查；
   错误计数为 0 不代表没有静默过期。（Obs-03）
4. **看每个 Rank，不只看均值**：TP 组速度由最慢成员决定；用 DCGM 加 NCCL 日志把 Rank 映射到物理卡，
   重启后重做；GPU 利用率要配合 SM Occupancy。（Obs-03）
5. **一次只改一项，改前写回滚条件**：回滚条件要包含总 Token/s 和下游压力，即使 TTFT 改善也要回滚。
   （Obs-03）
6. **Agent trace 的最小 span 集**：`invoke_workflow` / `invoke_agent`、`chat`、`execute_tool`；
   Skill 复用 `execute_tool` 加 `gen_ai.skill.*`，A2A 用 CLIENT / SERVER 成对 span 加 `traceparent`。
   这些属性属 Development，告警规则不要写死字段名。（Obs-02、Obs-03）
7. **失败只归因一次**：在发生处归因，上层沿用，真实原因不被后续报错覆盖；“完成但带标注”单独成态，
   把 `refusal`、长度截断等语义失败显式记录。（Obs-01）
8. **证据链要能回放**：保存工具调用、查询范围、返回结果和摘要；报告引用的证据 ID、工具名、参数
   必须与采集一致；规则版本和模型版本写入记录，便于做影响面分析。（Obs-04、Obs-05）
9. **敏感数据走双管道**：明文进受控证据库，观测后端只收脱敏数据加 HMAC 指纹；
   注意 Collector 不处理 link 属性。（Obs-04）
10. **报告 J/token 要带条件**：写明模型、引擎、并发、副本数、GPU 数和能耗口径（GPU 还是整机），
    并把冷启动和释放能耗计入生命周期 J/token；节能结论必须同时给出 SLO 达成情况。（Obs-06）
11. **评测给出两种信号**：LLM Judge 与代码评测器分别保留，评分文件记内容哈希，模型别名按日期区分；
    作答与判分分沙箱，防止答案泄漏。（Obs-01、Obs-07）
12. **Agent 默认只读、记忆默认关闭**：处置动作走审批与 Checkpoint，历史记忆只作线索。（Obs-05）

## 与本仓库已有内容的关系

- [agent-otel-genai.md](./agent-otel-genai.md) 定义了 `invoke_agent`、`agent_step`、`execute_tool`、
  `mcp.request`、`sandbox.operation` 的拓扑、字段契约与采样策略。本文的补充：
  - Obs-02 把语义约定扩展到 `invoke_workflow`、`gen_ai.skill.*` 和 A2A span，且明确这些仍为 Development；
    原文使用的 `agent_step`、`mcp.request`、`sandbox.operation` 是本仓库的扩展命名，不是 slides 中的上游规范。
  - Obs-01 的“三态结论、归因一次、判定仅一次”与原文的 `is_root_cause` 思路一致，
    并补充了 `refusal` 这类协议成功、语义失败的场景。
  - Obs-04 用 Span Links 表达证据贡献，与原文“不要制造不存在的父子关系”一致；
    原文建议避免把用户内容放进 attribute，Obs-04 的双管道是其具体落地。
  - 没有发现与原文冲突的做法；原文未覆盖评测闭环（Obs-02、Obs-07）和成本重算（Obs-07）。
- [README.md](./README.md)：可观测性总览，GPU、推理、调度、应用四层。Obs-03 补充了推理层的 PD 路径排障顺序，
  Obs-06 补充了能效维度。
- [../inference/performance-testing.md](../inference/performance-testing.md)：TTFT、TPOT 的定义与压测方法；
  Obs-03 的“真假 TTFT”是线上定位的补充，Obs-06 的并发扫描提示测试时要同时记录能耗和每 token 时间。
- [../inference/pd-disaggregation.md](../inference/pd-disaggregation.md)：PD 分离的架构与 KV 传输；
  Obs-03 的 KV 交接检查顺序与 Obs-06 的 phase split 能耗视角可作为运维补充。
- [../inference/README.md](../inference/README.md)：推理引擎与平台索引（vLLM、SGLang、llm-d、AIBrix 等）。
- [../../agent-infra/README.md](../../agent-infra/README.md)：Agent 平台与沙箱；
  Obs-01 的沙箱归因和 Obs-05 的只读加审批做法可与其中的沙箱内容对照。
- [../kubernetes/gpu-fault-detection.md](../kubernetes/gpu-fault-detection.md)：GPU 故障检测；
  Obs-03 案例 2 的慢 Rank 与“GPU 假忙”可与其中的 GPU 健康检测对照阅读（补充：这是本文的归类，
  slides 未提及），定位时可用 DCGM 加 NCCL 日志。

## 参考

幻灯片（均位于 `cncf/presentations` 的 KCD Hangzhou 2026-11-28 目录）：

- 专场目录：[AI Observability & Reliability][s-dir]
- [Obs-01][s-obs01]、[Obs-02][s-obs02]、[Obs-03][s-obs03]、[Obs-04][s-obs04]、
  [Obs-05][s-obs05]、[Obs-06][s-obs06]、[Obs-07][s-obs07]

上游与项目：

- OTel GenAI 讨论：[#609][gh-genai-609]、[#533][gh-genai-533]
- Aitra：[github.com/aitra-ai][gh-aitra]、[aitra-meter][gh-aitra-meter]
- AI Vision：[antgroup/ai-vision][gh-aivision]、[oceanbase/seekdb][gh-seekdb]、
  [NVIDIA/NeMo-Relay][gh-nemorelay]、[langchain-ai/langchain][gh-langchain]

[s-dir]: https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability
[s-obs01]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/01-%E9%9D%A2%E5%90%91%E5%90%8E%E8%AE%AD%E7%BB%83%E7%9A%84%20Agent%20%E6%95%B0%E6%8D%AE%E7%94%9F%E4%BA%A7%E9%93%BE%E8%B7%AF%E5%8F%AF%E8%A7%82%E6%B5%8B%E6%80%A7%E5%AE%9E%E8%B7%B5.pptx
[s-obs02]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/02-%E4%BB%8E%E6%A8%A1%E5%9E%8B%E8%B0%83%E7%94%A8%E5%88%B0%E5%A4%9A%20Agent%20%E5%8D%8F%E5%90%8C%EF%BC%9AOpenTelemetry%20GenAI%20SemConv%20%E7%9A%84%E8%A7%84%E8%8C%83%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E8%B7%B5%E4%BB%8B%E7%BB%8D.pptx
[s-obs03]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/03-%E7%9C%9F%E5%81%87%20TTFT%20%E2%80%94%E2%80%94%20LLM%20%E6%8E%A8%E7%90%86%E4%BB%8E%20GPU%20%E5%88%B0%20Token%20%E7%9A%84%E5%8F%AF%E8%A7%82%E6%B5%8B%E6%80%A7%E5%AE%9E%E8%B7%B5.pptx
[s-obs04]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/04-Trace%20%E5%8D%B3%E5%AE%A1%E8%AE%A1%E5%BA%95%E7%A8%BF%EF%BC%9A%E7%94%A8%20OpenTelemetry%20GenAI%20%E8%A7%84%E8%8C%83%E6%9E%84%E5%BB%BA%E7%A8%8E%E5%8A%A1%20Agent%20%E8%AF%81%E6%8D%AE%E9%93%BE.pptx
[s-obs05]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/05-Knsight%EF%BC%9A%E5%BF%AB%E6%89%8B%E5%A4%A7%E8%A7%84%E6%A8%A1%E7%94%9F%E4%BA%A7%E7%8E%AF%E5%A2%83%E4%B8%8B%20SRE%20Agent%20%E6%95%85%E9%9A%9C%E8%AF%8A%E6%96%AD%E5%AE%9E%E8%B7%B5.pptx
[s-obs06]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/06-%E4%BB%8E%E6%8E%A8%E7%90%86%E6%8C%87%E6%A0%87%E5%88%B0%E5%8F%AF%E9%9D%A0%E6%80%A7%E5%86%B3%E7%AD%96%EF%BC%9A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%9C%8D%E5%8A%A1%E7%9A%84%E6%80%A7%E8%83%BD%E4%B8%8E%E8%83%BD%E6%95%88%E5%8F%AF%E8%A7%82%E6%B5%8B%E5%AE%9E%E8%B7%B5.pptx
[s-obs07]: https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Observability%20%26%20Reliability/07-%E4%BB%8E%E4%BB%BB%E5%8A%A1%E8%BD%A8%E8%BF%B9%E5%88%B0%E8%B4%A8%E9%87%8F%E6%94%B9%E8%BF%9B%EF%BC%9AAI%20Vision%20%E7%9A%84%20Agent%20%E8%A7%82%E6%B5%8B%E4%B8%8E%E8%AF%84%E6%B5%8B%E5%AE%9E%E8%B7%B5.pptx
[gh-genai-609]: https://github.com/open-telemetry/semantic-conventions-genai/issues/609
[gh-genai-533]: https://github.com/open-telemetry/semantic-conventions-genai/issues/533
[gh-aitra]: https://github.com/aitra-ai
[gh-aitra-meter]: https://github.com/aitra-ai/aitra-meter
[gh-aivision]: https://github.com/antgroup/ai-vision
[gh-seekdb]: https://github.com/oceanbase/seekdb
[gh-nemorelay]: https://github.com/NVIDIA/NeMo-Relay
[gh-langchain]: https://github.com/langchain-ai/langchain
