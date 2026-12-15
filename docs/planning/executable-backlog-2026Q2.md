---
status: Active
maintainer: pacoxu
last_updated: 2026-12-12
tags: roadmap, backlog, execution, issues, ai-native
canonical_path: docs/planning/executable-backlog-2026Q2.md
---

# AI-Infra 可执行 Backlog（脱敏版，2026 Q2）

## 1. 文档目的

保留 Q2 的原始目标，并对照已合入的交付物记录进度。未完成项不自动顺延；本月优先级以
[#159](https://github.com/pacoxu/AI-Infra/issues/159) 为准。原计划的产物包括：

- 可提交的文档增量（`docs/*`、`agent-infra/*`、`case-study/*`）
- 可复用配置/脚本骨架（`scripts/*`、`configs/*`）
- 可追踪的 issue 列表（按条目 ID 拆分）

## 2. 脱敏规则

本版已执行以下脱敏：

- 移除检索痕迹、引用占位符、对话系统标记。
- 移除与仓库落地无关的外部上下文描述，仅保留可执行任务。
- 将“建议路径”重映射为当前仓库结构，不强制新增 `talks/` 顶层。
- 对“状态可能变化”的事实加上快照日期，避免长期误用。

## 3. 执行优先级（主题级）

| ID | 主题 | 优先级 | 目标产物 | 建议落位 | 状态与依据 |
| --- | --- | --- | --- | --- | --- |
| T01 | DRA GPU 身份治理 | High | 门禁说明 + RBAC/Webhook 样例 + 回收脚本 | `docs/kubernetes/` + `scripts/` | todo；单集群调度基线不含身份门禁 |
| T02 | LLM/SLM 混合路由 | Medium | 路由策略文档 + 最小 router demo | `docs/inference/` + `scripts/` | todo |
| T03 | Agent 可观测（OTel GenAI） | High | trace/metric 规范 + 回放脚本 | `docs/observability/` | [规范](../observability/agent-otel-genai.md) done；未交付回放脚本。SDK 埋点和看板转入 [#416](https://github.com/pacoxu/AI-Infra/issues/416) |
| T04 | Pre-generative Agent 设计 | Low | PRD 模板 + 设计评审清单 | `docs/` + `templates` 型文档 | todo |
| T05 | Air-gapped LLM 平台 | Medium | 离线部署与同步流程 | `docs/kubernetes/` + `scripts/` | in-progress：[模型分发链路](../inference/model-distribution-stack.md)已覆盖，缺离线同步脚本 |
| T06 | K8s 实验跟踪（MLflow） | Medium | 架构文档 + 最小部署样例 | `docs/training/` | in-progress：已有 [MLflow 客户端样例](../training/mlops.md#quick-start-mlflow-tracking-example)，不含服务端部署 |
| T07 | AI right-sizing 闭环 | Medium | case study + baseline 策略 | `case-study/` + `docs/observability/` | todo |
| T08 | SLM 训练推理一体 | High | QLoRA + serving + autoscaling 路径 | `docs/training/` + `docs/inference/` | todo |
| T09 | Agent 驱动 Terraform→Crossplane 迁移 | Medium | 迁移 PRD 模板 + loop 流程 | `docs/kubernetes/` + `scripts/` | todo |
| T10 | 平台内自治 Agent 治理 | High | 最小权限/隔离/审计基线 | `agent-infra/` + `docs/kubernetes/` | [隔离与零凭据基线](../kubernetes/isolation.md#6-agent-sandbox) done；准入策略另见 [#256](https://github.com/pacoxu/AI-Infra/issues/256) |
| T11 | MCP 授权与 CIMD | Medium | 授权流程说明 + 示例配置 | `agent-infra/` | todo |
| T12 | Agent Router（原 Envoy AI Gateway） | High | token/cost-aware 网关样例 | `docs/inference/` | todo：[上游 v1.3.0](https://github.com/theagentrouter/agent-router/releases/tag/v1.3.0) 已发布；[入口治理对照与样例](https://github.com/pacoxu/AI-Infra/issues/370)仍待交付 |
| T13 | 推理 Conformance 门禁 | High | preflight checklist + probes/gate 模板 | `docs/inference/` + `scripts/` | done：[上线检查与回滚清单](../inference/inference-conformance.md)、[preflight 脚本](../../scripts/conformance/preflight.sh) |

## 4. Top 12（Q2 原计划与交付状态）

以下条目按“先可观测/安全/评测，再扩展调度与多集群”的原则排序。

### Wave 1（第 1-4 周）：可观测 + 安全 + 评测

1. `[O01]` **done**：[OTel GenAI 规范](../observability/agent-otel-genai.md)已合入；不是已部署的看板。
2. `[O03]` **in-progress**：已有推理门禁的指标口径，[vLLM 基准与看板对齐](https://github.com/pacoxu/AI-Infra/issues/288)待完成。
3. `[H03]` **todo**：Agent 运行命名空间的 PSS 强制策略。
4. `[H04]` **in-progress**：[隔离指南](../kubernetes/isolation.md)已有 `RuntimeDefault` 示例，示例不等于集群默认。
5. `[E06]` **todo**：LLM 系统级 evals CI 门禁，与 T13 的服务上线检查不同。

### Wave 2（第 5-8 周）：调度 + 推理可靠性

1. `[C01]` **in-progress**：[DRA + Kueue 单集群基线](../kubernetes/dra-kueue-kwok-results.md)已用 KWOK 复现，不含真实 GPU。
2. `[C02]` **in-progress**：ResourceClaim 生命周期与驱动就绪条件由 [#388](https://github.com/pacoxu/AI-Infra/issues/388) 继续跟踪。
3. `[C07]` **todo**：已有 [P/D 方案对照](../inference/pd-disaggregation.md)，尚缺同负载的 TTFT/ITL 实测。
4. `[T13]` **done**：[preflight 门禁](../inference/inference-conformance.md)已交付，范围不含完整 benchmark。

### Wave 3（第 9-12 周）：跨集群 + 存储统一

1. `[N01]` **todo**：多集群虚拟节点池化的最小 PoC。
2. `[N04]` **todo**：[MultiKueue 验证](https://github.com/pacoxu/AI-Infra/issues/363)的单集群前置已满足，尚无跨集群结果。
3. `[D01]` **in-progress**：[模型分发链路](../inference/model-distribution-stack.md)已有文档，尚缺统一挂载基线。

## 5. Issue 切分格式（统一 DoD）

每个 issue 使用以下结构：

1. 背景与问题：当前失败模式、影响范围、为什么现在做。  
2. 目标与非目标：这次只交付什么，不交付什么。  
3. 交付物：文档/脚本/配置/示例输出路径。  
4. 验收标准：可执行命令 + 可观察结果 + 失败回滚路径。  
5. 风险与依赖：上游版本、CRD 稳定性、环境前置条件。  

Definition of Done（统一）：

- 至少 1 个主文档更新（含背景、方案、边界、风险）。
- 至少 1 个可运行入口（脚本或命令序列）。
- 至少 1 组验证步骤（成功与失败各 1 条）。
- 明确回滚/清理命令。

## 6. Q2 规划时的上游假设

以下为 `2026-04-03` 的历史快照，不作为当前选型依据；近期版本变化见
[RoadMap 的 issue 复核](../../RoadMap.md#current-issue-review)。

- DRA：按 Kubernetes 文档相关页面，设备分配能力处于稳定阶段。
- OTel GenAI Semantic Conventions：仍在 Development 阶段。
- MCP 授权中的 CIMD：规范鼓励 client/auth server 支持。
- Keycloak 在 MCP 场景下的 CIMD：以“计划支持”作为风险前提处理。

## 7. 仓库落地映射（原建议路径）

勾选仅表示该路径已存在，不代表整个主题通过验收。10 个建议路径中有 3 个已落地：

- [x] [docs/observability/agent-otel-genai.md](../observability/agent-otel-genai.md)
- [ ] `docs/kubernetes/dra-identity-governance.md`
- [ ] `docs/kubernetes/agent-runtime-guardrails.md`
- [x] [docs/inference/inference-conformance.md](../inference/inference-conformance.md)
- [ ] `docs/inference/envoy-ai-gateway.md`（原建议文件名，项目现名 Agent Router）
- [ ] `docs/training/slm-finetune-serving.md`
- [ ] `agent-infra/mcp-auth-cimd.md`
- [ ] `case-study/telco-rightsizing.md`
- [x] [scripts/conformance/preflight.sh](../../scripts/conformance/preflight.sh)
- [ ] `scripts/airgapped/sync-models.sh`

## 8. 维护方式

- RoadMap 只保留方向与阶段目标，本文件维护执行条目与拆分粒度。
- 每个条目状态建议采用：`todo` / `in-progress` / `done` / `blocked`。
- 保留原季度排序；只在有已合入的交付物或新的验收依据时更新状态。
