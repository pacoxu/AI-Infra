---
status: Active
maintainer: pacoxu
last_updated: 2026-12-14
tags: ai-infrastructure, kubernetes, learning-path, landscape
---

# AI-Infra 全景图与学习路径 🚀

<img width="256" height="256" alt="image"
  src="https://github.com/user-attachments/assets/fe685204-ea88-4ab6-b252-451aacb1c48a" />

中文版 | [English](./README.md)

欢迎来到 **AI-Infra** 仓库！本项目为工程师提供了精心策划的全景图和结构化学习路径，
帮助您在 Kubernetes 和云原生生态系统中构建和运营现代 **AI 基础设施**。

## 🤖 2026 年 Agent 走向基础设施

2025 年常被称为 Agent 元年。到了 2026 年，Agent 成了平台必须承载的生产负载，AI coding 也成了写代码的默认方式之一：

- **Agent 出圈**：[OpenClaw](https://openclaw.ai/blog/introducing-openclaw)（「龙虾」）2026-01-29 正式发布，
  官方称一周内超过 10 万 GitHub star。Codex、Claude Code 等 Coding Agent 逐渐成熟。
- **AI coding 占比**：Google 75% 的新代码由 AI 生成并经工程师批准
  （[2026-04](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/)）；
  GitHub 上 2026 年 9 月超过 40% 的 PR 由 Agent 起草首稿
  （[Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)）。
- **云原生跟上**：agent-sandbox 发布 v1.0；Agent Substrate、gVisor、OpenShell 进入 CNCF Sandbox；
  KubeCon 北美 2026 约四分之一的主会议题属于 AI 推理与 Agentic 赛道。
- **Kubernetes v1.38**（计划 2026-12-16 发布）补齐 Agent 原语：Dynamic Containers、网络隔离 Pod、
  Pod 级 PID 限制、工作负载服务端证书和条件授权。

从这里开始：

- [AI 智能体平台与框架](./agent-infra/README.md)
- [Kubernetes v1.38 与 Agent：门控速查与落地清单](./agent-infra/kubernetes-v1.38-agent-primitives-zh.md)
- [生产级 Agent Infra：9 层 + 4 横切能力](./agent-infra/ai-agent-infra-9-layers-zh.md)
- [Agent 沙箱项目全景（2026-11）](./agent-infra/sandbox-landscape-2026-11-zh.md)

## 🌐 概述

本全景图可视化了 AI 基础设施栈的关键组件，映射方式如下：

- **横轴 (X):**
  - 左侧: 原型 / 早期阶段项目
  - 右侧: 内核与运行时成熟度

- **纵轴 (Y):**
  - 底部: 基础设施层（内核/运行时）
  - 顶部: 应用层（AI/推理）

我们的目标是揭开不断发展的 AI 基础设施栈的神秘面纱，
引导工程师关注学习的重点。

## 📑 目录

- [2026 年 Agent 走向基础设施](#-2026-年-agent-走向基础设施)
- [AI-Infra 全景图](#-ai-infra-全景图-2026年11月)
- [AI Infra 定义](#-ai-infra-定义)
- [AI 基础设施工程师学习路径](#-ai-基础设施工程师学习路径)
  - [0. 内核与运行时](#-0-内核与运行时底层内核)
  - [1. 调度与工作负载](#-1-调度与工作负载调度与工作负载)
  - [2. 模型推理与运行时优化](#-2-模型推理与运行时优化推理优化)
  - [3. AI 网关与智能体工作流](#-3-ai-网关与智能体工作流)
  - [4. Kubernetes 上的训练](#-4-kubernetes-上的训练)
  - [5. AI 工作负载的可观测性](#-5-ai-工作负载的可观测性)
  - [6. 生态系统倡议](#6-生态系统倡议)
- [路线图](#roadmap)
- [贡献](#-贡献)
- [参考资料](#-参考资料)
- [会议](#会议)
- [许可证](#-许可证)

## 🧩 AI Infra 定义

本仓库采用以下 AI Infra 长期边界定义：

1. **训练**：分布式训练系统设计与执行
   （`DP`/`TP`/`EP`/`SP`/`PP`），以及调度、运行时与可靠性。
2. **推理（P/D）**：面向 prefill/decode 的服务栈，包括 `KVCache`、
   PD 分离、模型路由与效率优化。
3. **RL（训推一致性）**：策略闭环、在线/离线效率与 agentic
   workflow 在训练与推理之间的协同。

参考图：

<img width="900" alt="AI infra software stack definition"
src="https://github.com/user-attachments/assets/dcdb9f6a-c554-4878-b4b6-1be294981220" />

### 📂 文档文件

#### AI 智能体

- [AI 智能体平台与框架](./agent-infra/README.md)
- [Kubernetes v1.38 与 Agent：门控速查与落地清单](./agent-infra/kubernetes-v1.38-agent-primitives-zh.md)
- [生产级 Agent Infra：9 层 + 4 横切能力](./agent-infra/ai-agent-infra-9-layers-zh.md)
- [Agent 沙箱控制面（2026-10）](./agent-infra/sandbox-control-planes-zh.md)
- [Agent 沙箱项目全景：12 个项目按层对比（2026-11）](./agent-infra/sandbox-landscape-2026-11-zh.md)
- [Agent Sandbox 运行时基准：runc / gVisor / Kata / VM](./agent-infra/runtime-benchmark.md)
- [Kubernetes v1.38 Agent 视角：Pod 成为可复用的执行环境](./docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)
- [KCD Hangzhou 2026：Agent Infra 专场笔记](./agent-infra/kcd-hangzhou-2026-agent-infra-zh.md)
- [KCD Hangzhou 2026 速览：27 个议题里的六个信号](./docs/blog/2026-12-08/2026-12-08-kcd-hangzhou-2026-ai-infra-takeaways_zh.md)

#### Kubernetes

- [Kubernetes 概述](./docs/kubernetes/README.md)
- [Kubernetes 学习计划](./docs/kubernetes/learning-plan.md)
- [Pod 生命周期](./docs/kubernetes/pod-lifecycle.md)
- [Pod 启动速度](./docs/kubernetes/pod-startup-speed.md)
- [GPU Pod 冷启动](./docs/kubernetes/gpu-pod-cold-start.md)
- [调度优化](./docs/kubernetes/scheduling-optimization.md)
- [LWS 高优先级 KEP 学习路径](./docs/kubernetes/lws-keps-learning-path.md)
- [TAS 验证报告](./docs/kubernetes/tas-validation.md)
- [Swap 内存管理](./docs/kubernetes/swap-memory-management.md)
- [工作负载隔离](./docs/kubernetes/isolation.md)
- [动态资源分配 (DRA)](./docs/kubernetes/dra.md)
- [DRA Driver 特性矩阵](./docs/kubernetes/dra-driver-feature-matrix.md)
- [DRA 性能测试](./docs/kubernetes/dra-performance-testing.md)
- [DRA + Kueue KWOK 控制面 PoC](./docs/kubernetes/dra-kueue-kwok-poc.md) 与
  [结果](./docs/kubernetes/dra-kueue-kwok-results.md)
- [NVIDIA GPU Operator](./docs/kubernetes/nvidia-gpu-operator.md)
- [HAMi / MIG / GPU 共享](./docs/kubernetes/hami-gpu-sharing.md)
- [NVIDIA AI 集群运行时 (AICR)](./docs/kubernetes/nvidia-aicr.md)
- [GPU 故障检测与自愈](./docs/kubernetes/gpu-fault-detection.md)
- [节点资源接口 (NRI)](./docs/kubernetes/nri.md)
- [大规模集群 (130K+ 节点)](./docs/kubernetes/large-scale-clusters.md)
- 版本解读：
  [v1.37 DRA 与 WAS](./docs/kubernetes/sig-release/v1.37/release.md) |
  [v1.36 正式发布](./docs/kubernetes/sig-release/v1.36/release.md) |
  [v1.36 AI Infra 要点（英文）](./docs/kubernetes/v1.36-ai-infra-highlights.md)

#### 硬件

- [超节点（Vera Rubin NVL72、Shanghai Cube）](./docs/hardware/supernode.md)

#### 推理

- [推理概述](./docs/inference/README.md)
- [模型架构](./docs/inference/model-architectures.md)
- [DeepInfer 与 deepseek-recipe](./docs/inference/deepseek-serving.md)
- [NVIDIA Dynamo 全景架构](./docs/inference/dynamo.md)
- [LoRA: 低秩适应](./docs/inference/lora.md)
- [Grove：Kubernetes 推理编排](./docs/inference/grove.md)
- [kube-agentic-networking：智能体网络治理](./docs/inference/kube-agentic-networking.md)
- [AIBrix 平台](./docs/inference/aibrix.md)
- [OME 平台](./docs/inference/ome.md)
- [无服务器 AI 推理](./docs/inference/serverless.md)
- [模型切换与动态调度](./docs/inference/model-switching.md)
- [预填充-解码分离](./docs/inference/pd-disaggregation.md)
- [缓存策略](./docs/inference/caching.md)
- [内存与上下文数据库](./docs/inference/memory-context-db.md)
- [大规模 MoE 模型](./docs/inference/large-scale-experts.md)
- [模型生命周期管理](./docs/inference/model-lifecycle.md)
- [模型分发全景](./docs/inference/model-distribution-stack.md)
- [KCD Hangzhou 2026：AI Infra & LLM Serving 专场笔记](./docs/inference/kcd-hangzhou-2026-serving-zh.md)
- [性能测试](./docs/inference/performance-testing.md)
- [推理 Conformance 与 Preflight 门禁](./docs/inference/inference-conformance.md)

#### 训练

- [训练概述](./docs/training/README.md)
- [Transformers](./docs/training/transformers.md)
- [PyTorch 生态系统](./docs/training/pytorch-ecosystem.md)
- [预训练](./docs/training/pre-training.md)
- [并行策略](./docs/training/parallelism.md)
- [Kubeflow 训练](./docs/training/kubeflow.md)
- [ArgoCD GitOps](./docs/training/argocd.md)
- [MLOps](./docs/training/mlops.md)

#### 可观测性

- [可观测性概述](./docs/observability/README.md)
- [Agent、Tool 与 Sandbox 可观测性（OTel GenAI）](./docs/observability/agent-otel-genai.md)
- [KCD Hangzhou 2026：AI Observability & Reliability 专场笔记](./docs/observability/kcd-hangzhou-2026-observability-zh.md)

#### 案例研究

- [按厂商整理的云原生案例](./case-study/README.md)：NVIDIA、DaoCloud、字节跳动、
  华为、阿里巴巴、蚂蚁集团、腾讯、Google、Azure、AWS、Red Hat、Solo.io

#### 规划

- [路线图](./RoadMap.md)
- [可执行 Backlog（2026 Q2）](./docs/planning/executable-backlog-2026Q2.md)

#### 博客

- [博客列表（含最近文章）](./BLOG.md)
- [完整博客索引](./docs/blog/README.md)

## 📊 AI-Infra 全景图 (2026年11月)

**图例:**

> - 虚线轮廓 = 早期阶段或正在探索中
> - 右侧标签 = 功能类别

![AI-Infra 全景图](./diagrams/ai-infra-landscape.svg)

维护方式：

- 数据源：`./diagrams/ai-infra-landscape.data.json`
- 生成 SVG：`node ./scripts/generate-landscape-svg.js`

## 🎯 云原生 AI 架构师目标达成图

灵感来自大谷翔平的目标达成方法论，此图表概述了成为成功的云原生 AI
基础设施架构师的关键实践和习惯。该图表围绕九大核心支柱组织：
**Kubernetes 核心功力**、**AI 工作负载 & GPU**、**AI 平台架构**、
**行业影响力**、**架构视野**、**技术领导力**、**自我管理**、**家庭陪伴**
和 **长期主义**。

| | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Agent Sandbox | 新子项目更新了解 | DRA + NRI | GPU CUDA | 预留和回填 | 模型切换 | 推理编排 | 训练故障恢复 | 考虑多租户隔离方案 |
| API Server & ETCD & DRA 性能 | **Kubernetes 核心功力(KEPs & Coding)** | 安全升级 | KV-cache / Prefill-Decode 归纳 | **AI 工作负载 & GPU** | 冷启动/预热池 | Cluster AutoScaler | **AI 平台架构** | 拓扑管理 |
| Node/GPU 自愈能力探索 | Steering | kubeadm | 关注新模型与算子趋势 | LPU/TPU/NPU 等 | 加速方案矩阵 | Co-Evolving | 公有云私有云差异 | 可观测性 |
| AI-Infra Repo 路线图维护 | 顶会 Talk 2–3 场/年 | 每月发表一篇技术长文 | **Kubernetes 核心功力** | **AI 工作负载 & GPU** | **AI 平台架构** | 成本多维度评估 | 性能量化/优化 | SLA 稳定性 |
| 英文能力（Blog） | **行业影响力** | 一致性认证 | **行业影响力** | **Cloud Native AI Infra on Kubernetes Lead** | **架构视野** | 多集群方案 | **架构视野** | 超大规模 |
| 新贡献者引导 | CNCF Ambassador | | **技术领导力** | **自我管理** | **家庭陪伴** | 思考 3 年演进路线图 | Agentic / 模型生态趋势 | 与外部行业领导者保持沟通 |
| 推动跨公司协作任务 | 学会温和但清晰地反对 | 跨部门影响力提升 | 保证 7–8 小时睡眠 | 每周 3 次运动保持体能 | 季度 OKR/月度复盘/Top 5 Things | 每天女儿 1h 陪伴 | 每月夫妻一次约会/长谈 | 支持老婆个人时间/兴趣 |
| Mentor 核心贡献者梯队建设 | **技术领导力** | 长期主义 | 控制信息输入与刷屏时间 | **自我管理** | 长假防 burn-out | 节日/纪念日提前规划 | **家庭陪伴** | 女儿成长记录 / 季度回顾 |
| 跨项目依赖治理，架构协同 | Governance | TOC | 读书 + 知识库积累 | 减少含糖饮料 | 像高效 Agent 一样工作 | 季度家庭旅行预算(10%) & 计划 | 预留家庭与休息时间 | 每年1次全家活动（含父母） |

## 🧭 AI 基础设施工程师学习路径

### 📦 0. 内核与运行时（底层内核）

核心 Kubernetes 组件和容器运行时基础知识。如果使用托管的 Kubernetes 服务，
可以跳过此部分。

- **关键组件:**
  - **核心**: Kubernetes, CRI, containerd, KubeVirt
  - **网络**: CNI（重点：RDMA，专用设备）
  - **存储**: CSI（重点：检查点、模型缓存、数据管理）
  - **工具**: KWOK（GPU 节点模拟）, Helm（包管理）

- **学习主题:**
  - 容器生命周期与运行时内部机制
  - Kubernetes 调度器架构
  - 资源分配与 GPU 管理
  - 详细指南请参见 [Kubernetes 指南](./docs/kubernetes/README.md)

---

### 📍 1. 调度与工作负载（调度与工作负载）

Kubernetes 集群中 AI 工作负载的高级调度、工作负载编排和设备管理。

- **关键领域:**
  - **批处理调度**: Kueue, Volcano, koordinator, Godel, YuniKorn
    ([Kubernetes WG Batch](https://github.com/kubernetes/community/blob/master/wg-batch/README.md))
  - **GPU 调度**: HAMI, NVIDIA Kai Scheduler
  - **推理编排**: Grove（层次化 Gang 调度、拓扑感知放置）
  - **GPU 管理**: NVIDIA GPU Operator, NVIDIA DRA Driver, Device Plugins,
    NVIDIA AICR
  - **工作负载管理**: LWS (LeaderWorkset), Pod Groups, Gang Scheduling,
    WAS（Workload Aware Scheduling）
  - **设备管理**: DRA, NRI
    ([Kubernetes WG Device Management](https://github.com/kubernetes/community/blob/master/wg-device-management/README.md))
  - **检查点/恢复**: GPU 检查点/恢复用于容错和迁移（NVIDIA cuda-checkpoint,
    AMD AMDGPU plugin via CRIU）

- **学习主题:**
  - Job 与 pod 调度策略（binpack, spread, DRF）
  - 队列管理与 SLO
  - 多模型与多租户调度

**详细内容请参见 [Kubernetes 指南](./docs/kubernetes/README.md)**，
包含 Pod 生命周期、调度优化、工作负载隔离和资源管理的全面介绍。详细指南：
[Kubernetes 学习计划](./docs/kubernetes/learning-plan.md) |
[Pod 生命周期](./docs/kubernetes/pod-lifecycle.md) |
[Pod 启动速度](./docs/kubernetes/pod-startup-speed.md) |
[调度优化](./docs/kubernetes/scheduling-optimization.md) |
[隔离](./docs/kubernetes/isolation.md) |
[DRA](./docs/kubernetes/dra.md) |
[DRA 性能测试](./docs/kubernetes/dra-performance-testing.md) |
[NVIDIA GPU Operator](./docs/kubernetes/nvidia-gpu-operator.md) |
[NVIDIA AICR](./docs/kubernetes/nvidia-aicr.md) |
[NRI](./docs/kubernetes/nri.md)

- **路线图:**
  - Kubernetes v1.35 WAS 介绍:
    [Introducing Workload Aware Scheduling](https://kubernetes.io/blog/2025/12/29/kubernetes-v1-35-introducing-workload-aware-scheduling/)
  - Kubernetes v1.37（2026-08-26 发布）：Gang 调度与工作负载感知抢占进入 Beta，
    DRA Extended Resource 与设备污点 GA。详见
    [v1.37 DRA 与 WAS 发布解读](./docs/kubernetes/sig-release/v1.37/release.md)
  - Kubernetes 中的 Gang 调度 [KEP-4671](https://kep.k8s.io/4671)
  - LWS Gang 调度 [KEP-407](https://github.com/kubernetes-sigs/lws/blob/main/keps/407-gang-scheduling/README.md)

---

### 🧠 2. 模型推理与运行时优化（推理优化）

LLM 推理引擎、平台和优化技术，用于大规模高效模型服务。

- **关键主题:**
  - 模型架构（Llama 3/4, Qwen 3, DeepSeek-V3, Flux）
  - 高效 Transformer 推理（KV Cache, FlashAttention, CUDA Graphs）
  - LLM 服务和编排平台
  - 无服务器 AI 推理（Knative, AWS SageMaker, 云平台）
  - 多加速器优化
  - MoE（专家混合）架构
  - 模型生命周期管理（冷启动、休眠模式、卸载）
  - AI 智能体内存和上下文管理
  - 性能测试和基准测试

- **路线图:**
  - [Serving WG（已归档）](https://github.com/kubernetes/community/blob/main/archive/wg-serving/README.md)

**详细内容请参见 [推理指南](./docs/inference/README.md)**，
包含引擎（vLLM, SGLang, Triton, TGI, DeepInfer）、平台（Dynamo, AIBrix, OME,
Kthena, KServe）、无服务器解决方案（Knative, AWS SageMaker）的全面介绍，以及深入主题：
[模型架构](./docs/inference/model-architectures.md) |
[DeepInfer 与 deepseek-recipe](./docs/inference/deepseek-serving.md) |
[AIBrix](./docs/inference/aibrix.md) |
[无服务器](./docs/inference/serverless.md) |
[P/D 分离](./docs/inference/pd-disaggregation.md) |
[缓存](./docs/inference/caching.md) |
[内存/上下文数据库](./docs/inference/memory-context-db.md) |
[MoE 模型](./docs/inference/large-scale-experts.md) |
[模型生命周期](./docs/inference/model-lifecycle.md) |
[性能测试](./docs/inference/performance-testing.md)

---

### 🧩 3. AI 网关与智能体工作流

AI 网关为 LLM API 提供路由、负载均衡和管理，
而智能体工作流平台使构建能够感知、推理和行动的自主 AI 系统成为可能。

- **学习项目:**
  - AI 网关:
    - [`Gateway API Inference Extension`](https://github.com/kubernetes-sigs/gateway-api-inference-extension)
    - [`Agent Router`](https://github.com/theagentrouter/agent-router): 原 Envoy AI
      Gateway，2026-09 起为 Agentic AI Foundation（AAIF）项目
    - [`Istio`](https://github.com/istio/istio)
    - [`KGateway`](https://github.com/kgateway-dev/kgateway): 前称 Gloo
    - [`DaoCloud knoway`](https://github.com/knoway-dev/knoway)
    - [`Higress`](https://github.com/higress-group/higress): 阿里巴巴；2026-03 起为
      CNCF Sandbox
    - [`Kong`](https://github.com/Kong/kong)
    - [`Semantic Router`](https://github.com/vllm-project/semantic-router): vLLM 项目
  - 原生智能体套件:
    - **火山引擎原生 AI 智能体套件** (字节跳动): 全面的平台，支持 MCP、
      弹性扩缩容、内存管理和全链路可观测性
  - Kubernetes 原生智能体平台:
    - [`KAgent`](https://github.com/kagent-dev/kagent): CNCF Sandbox - K8s 原生
      智能体编排
    - [`Volcano AgentCube`](https://github.com/volcano-sh/agentcube): 面向 Agent
      会话与代码解释器的路由和 Kubernetes 沙箱生命周期管理
    - [`Volcano Kthena`](https://github.com/volcano-sh/kthena): Volcano 中的高级智能体调度
    - [`KubeEdge Sedna`](https://github.com/kubeedge/sedna): 边云协同 AI 与联邦学习
    - [`Kubernetes SIG Agent Sandbox`](https://github.com/kubernetes-sigs/agent-sandbox):
      AI 智能体的安全沙箱
    - [`K8E`](https://github.com/xiaods/k8e): 自托管、单二进制的
      Kubernetes 沙箱发行版，提供 Warm Pool，并可接入 gVisor、
      Kata Containers 或 Firecracker 隔离
    - [`Agent Substrate`](https://github.com/agent-substrate/substrate):
      面向有状态智能体会话的核心系统和高密度 Kubernetes 运行时，支持
      suspend/resume 与实时流量路由。v1.0.0，2026-11 起为 CNCF Sandbox。
      专题：[Agent 沙箱项目全景](./agent-infra/sandbox-landscape-2026-11-zh.md)
    - [`Google AX`](https://github.com/google/ax): 跑在 Agent Substrate 上的
      智能体平台（`Task`、`Workspace`、`Gateway`、`Model`），v0.3.x 预览
    - [`Agent Infra Sandbox`](https://github.com/agent-infra/sandbox): 社区
      沙箱基础设施
    - [`OpenKruise Agents`](https://github.com/openkruise/agents): Agent Sandbox
      全生命周期，以及集群内数据面（L4/L7 策略、凭证注入、预热池弹性、休眠唤醒）。
      v0.6.0 专题：
      [中文简报](./agent-infra/sandbox-control-planes-zh.md)
    - [`ArgoCD Agent`](https://github.com/argoproj-labs/argocd-agent): 基于智能体
      的 GitOps 部署
  - 智能体开发框架:
    - [`LangChain DeepAgents`](https://github.com/langchain-ai/deepagents): 深度推理与多智能体系统
    - [`Dify`](https://github.com/langgenius/dify): 智能体应用的 LLMOps 平台
    - [`AgentScope`](https://github.com/agentscope-ai/agentscope): 多智能体
      开发框架
    - [`Dapr Agents`](https://github.com/dapr/dapr-agents): 使用 Dapr 的
      云原生智能体原语
    - [`Coze Studio`](https://github.com/coze-dev/coze-studio): 可视化
      智能体设计环境
    - [`Open-AutoGLM`](https://github.com/zai-org/Open-AutoGLM): 自主
      智能体框架
    - [`Spring AI Alibaba`](https://github.com/alibaba/spring-ai-alibaba):
      Spring Boot 智能体集成
    - [`Google ADK-Go`](https://github.com/google/adk-go): Go 原生智能体
      开发工具包
    - [`Dagger`](https://github.com/dagger/dagger): 智能体的可编程 CI/CD
  - 智能体基础设施:
    - [`kube-agentic-networking`](https://github.com/kubernetes-sigs/kube-agentic-networking):
      Kubernetes 中智能体和工具的网络策略与治理
    - [`Microsoft Execution Containers`](https://github.com/microsoft/mxc):
      已 GA 的策略沙箱。一份 JSON 映射到进程、会话、WSL 和实验性微 VM。
      专题：[中文简报](./agent-infra/sandbox-control-planes-zh.md)
    - [`Strands Box`](https://github.com/strands-agents/box): 本地 macOS 预览。
      Seatbelt 隔离加上 Dogwood 条件策略
    - [`Anthropic Sandbox Runtime`](https://github.com/anthropics/sandbox-runtime):
      不依赖容器或虚拟机的操作系统级文件与网络限制（`srt`：macOS Seatbelt、
      Linux bubblewrap、Windows Filtering Platform）
    - [`Microsoft NVX`](https://github.com/microsoft/nvx): 研究原型。基于 OpenVMM
      的跨平台微 VM 沙箱（KVM、MSHV、WHP）
    - **ACK Agent Sandbox 容器版**: 阿里云上的身份、出口策略、基线巡检和运行时
      防护，叠在 OpenKruise Agents 数据面上。专题：
      [中文简报](./agent-infra/sandbox-control-planes-zh.md)
    - **模型上下文协议 (MCP)**: 智能体间通信标准 (CNCF Tech Radar 2025: Adopt)
    - **Agent2Agent (A2A)**: 直接智能体通信模式
    - **ACP (智能体通信协议)**: 多智能体通信标准
  - 无服务器:
    - [`Knative`](https://github.com/knative/serving): 无服务器解决方案，
      如 [llama stack 用例](https://github.com/knative/docs/blob/071fc774faa343ea996713a8750d78fc9225356c/docs/blog/articles/ai_functions_llama_stack.md)

- **学习主题:**
  - LLM 的 API 编排
  - 提示词路由和 A/B 测试
  - RAG 工作流、向量数据库集成
  - 智能体架构模式（感知、推理、行动、记忆）
  - **智能体四阶段演进**（人类目标/规划 → AI 辅助规划 →
    AI 学习规划 → 完全自治）
  - 多智能体协作与通信
  - 智能体安全与沙箱
  - MCP 和智能体协议标准
  - 智能体可观测性与监控
  - 边云协同 AI 与联邦学习

- **社区倡议:**
  - [CNCF 智能体系统倡议](https://github.com/cncf/toc/issues/1746)
  - [WG AI Integration 章程（已归档）](https://github.com/kubernetes/community/blob/main/archive/wg-ai-integration/charter.md)
  - [CNCF Tech Radar 2025](https://radar.cncf.io/) - 智能体 AI 平台部分

**参见 [AI 智能体平台指南](./agent-infra/README.md)**，全面了解智能体平台、
框架、MCP 协议、智能体基础设施组件，以及在 Kubernetes 上构建和部署
AI 智能体的详细学习路径。生产级分层架构请参见
[Agent Infra 9 层 + 4 横切能力](./agent-infra/ai-agent-infra-9-layers-zh.md)。

---

### 🎯 4. Kubernetes 上的训练

在 Kubernetes 上进行大型 AI 模型的分布式训练，包含容错、Gang 调度和高效资源管理。

- **关键主题:**
  - **Transformers: 在 PyTorch 生态系统中标准化模型定义**
  - PyTorch 生态系统和加速器集成（DeepSpeed, vLLM, NPU/HPU/XPU）
  - 分布式训练策略（数据/模型/流水线并行）
  - Gang 调度和作业队列
  - 容错和检查点
  - GPU 错误检测和恢复
  - 训练效率指标（ETTR, MFU）
  - 训练管理的 GitOps 工作流
  - 检查点的存储优化
  - **预训练大型语言模型（MoE, DeepseekV3, Llama4）**
  - **扩展实验和集群设置（AMD MI325）**
  - **MLOps: 可重复、可审计、可回滚的机器学习生命周期**

**详细内容请参见 [训练指南](./docs/training/README.md)**，
包含训练算子（Kubeflow, Volcano, Kueue）、ML 平台（Kubeflow Pipelines,
Argo Workflows）、GitOps（ArgoCD）、容错策略、字节跳动的训练优化框架以及行业最佳实践的全面介绍。
详细指南：[Transformers](./docs/training/transformers.md) |
[PyTorch 生态系统](./docs/training/pytorch-ecosystem.md) |
[预训练](./docs/training/pre-training.md) |
[并行策略](./docs/training/parallelism.md) |
[Kubeflow](./docs/training/kubeflow.md) | [ArgoCD](./docs/training/argocd.md) |
[MLOps](./docs/training/mlops.md)

---

### 🔍 5. AI 工作负载的可观测性

跨 AI 基础设施栈的全面监控、指标和可观测性，用于生产运营。

- **关键主题:**
  - **基础设施监控**: GPU 利用率、内存、温度、功率
  - **GPU 故障检测**: XID 错误、显卡掉线、链路故障、自动恢复
  - **推理指标**: TTFT, TPOT, ITL, 吞吐量, 请求延迟
  - **调度器可观测性**: 队列深度、调度延迟、资源分配
  - **LLM 应用追踪**: 请求追踪、提示词性能、模型质量
  - **成本优化**: 资源利用率分析和合理配置
  - **多租户监控**: 每租户指标和公平共享执行

**详细内容请参见 [可观测性指南](./docs/observability/README.md)**，
包含 GPU 监控（DCGM, Prometheus）、推理指标（OpenLLMetry, Langfuse,
OpenLit）、调度器可观测性（Kueue, Volcano）、分布式追踪（DeepFlow）和
LLM 评估平台（TruLens, Deepchecks）的全面介绍。

关于 GPU 故障检测与自愈，请参见
[GPU 故障检测指南](./docs/kubernetes/gpu-fault-detection.md)。

- **特色工具:**
  - OpenTelemetry 原生: <a href="https://github.com/openlit/openlit">`OpenLit`</a>,
    <a href="https://github.com/traceloop/openllmetry">`OpenLLMetry`</a>
  - LLM 平台: <a href="https://github.com/langfuse/langfuse">`Langfuse`</a>,
    <a href="https://github.com/truera/trulens">`TruLens`</a>
  - 模型验证: <a href="https://github.com/deepchecks/deepchecks">`Deepchecks`</a>
  - 网络追踪: <a href="https://github.com/deepflowio/deepflow">`DeepFlow`</a>
  - 基础设施: <a href="https://github.com/okahu">`Okahu`</a>

---

### 6. 生态系统倡议

- **学习项目:**
  - [`Model Spec`](https://github.com/modelpack/model-spec): CNCF Sandbox
  - [`ImageVolume`](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/4639-oci-volume-source)
  - [`Pod In-place Resize`](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources)

---

<a name="roadmap"></a>

## 🗺️ 路线图

有关计划功能、即将推出的主题以及关于此仓库可能包含或不包含内容的讨论，
请参见 [路线图](./RoadMap.md)。

路线图现已更新，重点关注 **AI Native 时代**（2025-2035）的核心挑战，包括：

- AI Native 平台：Model/Agent 一等公民，统一抽象与治理
- 资源调度：DRA、异构算力、拓扑感知、功耗与成本优化
- 运行时：容器 + WASM + Nix + Agent Runtime
- 平台工程 2.0：IDP + AI SRE + 安全 + 成本 + 合规
- 安全与供应链：LLM 依赖、模型权重、数据集的全链路治理
- 开源与生态：AI Infra / Model Runtime / Agent Runtime 上游协作

## 🤝 贡献

我们欢迎对此全景图和路径的改进贡献！无论是新项目、学习材料还是图表更新，
请开启 PR 或 issue。

## 📚 参考资料

- [CNCF 全景图](https://landscape.cncf.io/)
- [Awesome LLMOps](https://awesome-llmops.inftyai.com/)
- [Open Infra Index](https://github.com/deepseek-ai/open-infra-index)
- [InfraTech](https://github.com/CalvinXKY/InfraTech)
- [AI Infra Learning](https://github.com/cr7258/ai-infra-learning)
- [AI Infra Learning Docs](https://github.com/ai-infra-learning/docs)
- [Awesome AI Infrastructures](https://github.com/1duo/awesome-ai-infrastructures)
- [AI Infra Landscape](https://github.com/tensorchord/ai-infra-landscape)
- [Awesome LLMOps (GitHub)](https://github.com/InftyAI/Awesome-LLMOps)
- [AI Fundamentals](https://github.com/ForceInjection/AI-fundamentals)
- [CNCF TAG Workloads Foundation](https://github.com/cncf/toc/blob/main/tags/tag-workloads-foundation/README.md)
- [CNCF TAG Infrastructure](https://github.com/cncf/toc/blob/main/tags/tag-infrastructure/README.md)
- [CNCF AI Initiative](https://github.com/cncf/toc/issues?q=is%3Aissue%20state%3Aopen%20label%3Akind%2Finitiative)
- Kubernetes [WG AI Gateway](https://github.com/kubernetes/community/blob/main/archive/wg-ai-gateway/README.md)（已归档）
- Kubernetes [WG AI Conformance](https://github.com/kubernetes/community/blob/main/archive/wg-ai-conformance/README.md)（已归档）
- Kubernetes [WG AI Integration](https://github.com/kubernetes/community/blob/main/archive/wg-ai-integration/README.md)（已归档）
- [CNCF 智能体系统倡议](https://github.com/cncf/toc/issues/1746)
- [CNCF Tech Radar 2025](https://radar.cncf.io/) - 智能体 AI 平台

如果您有关于 AI 基础设施的资源，请在 [#8](https://github.com/pacoxu/AI-Infra/issues/8) 中分享。

关于 AI 智能体项目和进展，请参见 [#30](https://github.com/pacoxu/AI-Infra/issues/30)。

### [会议](https://github.com/pacoxu/developers-conferences-agenda)

以下是 AI 基础设施领域的一些重要会议：

- Open Source Summit：自 2026 年起 Linux Foundation 不再单独举办 AI_dev，相关内容并入
  Open Source Summit 各站
  （[2026 活动计划](https://www.linuxfoundation.org/press/linux-foundation-reveals-2026-global-events-program-advancing-open-source-ai-and-enabling-community-based-innovation)）
- [PyTorch Conference](https://events.linuxfoundation.org/pytorch-conference/) by PyTorch Foundation
- KubeCon + CloudNativeCon 的 AI 方向：
  [KubeCon NA 2026](https://www.cncf.io/announcements/2026/08/10/cncf-reveals-kubecon-cloudnativecon-north-america-2026-schedule-adds-new-ai-inference-agentic-track/)
  （盐湖城，2026-11-09 至 11-12）新增 AI Inference + Agentic 专题；
  [KubeCon EU 2027](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/)
  （巴塞罗那，2027-03-15 至 03-18）同期举办
  [Cloud Native AI + Inference Day](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/cloud-native-ai-inference-day-europe/)
- AICon in China by QCon
- [GOSIM](https://gosim.org/)（全球开源创新峰会）：例如
  [GOSIM Paris 2026](https://paris2026.gosim.org/)（2026-05-05 至 05-06）

## 📜 许可证

Apache License 2.0.

---

_本仓库受快速发展的 AI 基础设施栈启发，旨在帮助工程师驾驭和掌握它。_
