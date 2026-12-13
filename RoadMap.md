---
status: Active
maintainer: pacoxu
last_updated: 2026-12-12
tags: roadmap, planning, future-work, ai-native
---

# AI-Infra RoadMap 🗺️

This document outlines upcoming features, topics under consideration, and items
that may be out of scope for the AI-Infra repository. The roadmap helps guide
the evolution of this learning resource and sets expectations about future
content.

## 🌅 AI Native Era: The Second Half of Cloud Native (2025–2035)

The Cloud Native journey can be divided into two phases:

- **First Half (2015–2025)**: Focused on containers, microservices, and
  application delivery
- **Second Half (2025–2035)**: Focused on AI Native platform engineering,
  where models, agents, and inference workloads become first-class citizens

idea from https://mp.weixin.qq.com/s/di2HEsjLoCO4NB2Act6Qmg

### Key Paradigm Shifts

| Dimension | First Half (2015–2025) | Second Half (2025–2035, AI Native) |
| --- | --- | --- |
| Core Objects | Containers, Pods, Microservices | Models, Inference Tasks, Agents, Data Pipelines |
| Platform Goal | Stable application delivery | Continuous, efficient AI workload & Agent orchestration |
| Abstraction Layer | Deployment / Service / Ingress / Job | Model / Endpoint / Graph / Policy / Agent |
| Resource Scheduling | CPU / Memory / Node | GPU / TPU / ASIC / KV Cache / Bandwidth / Power |
| Engineering Focus | DevOps / GitOps / Platform Engineering 1.0 | AI Native Platform Engineering / AI SRE |
| Security & Compliance | Image security, CVE, Supply chain SBOM | Model security, Data security, AI supply chain & "hallucination dependencies" |
| Runtime Forms | Container + VM + Serverless | Container + WASM + Nix + Agent Runtime |

### AI Native Focus Areas

This repository is evolving to address the key challenges of the AI Native era:

| Direction | Technical Focus | Essential Difference from First Half |
| --- | --- | --- |
| **AI Native Platform** | Model/Agent as first-class citizens, unified abstraction & governance | Objects shift from services to models and inference |
| **Resource Scheduling** | DRA, heterogeneous computing, topology awareness, power & cost optimization | From static quotas to dynamic, policy-driven allocation |
| **Runtime** | Container + WASM + Nix + Agent Runtime | From "process containerization" to "execution graph containerization" |
| **Platform Engineering** | IDP + AI SRE + Security + Cost + Compliance | From tool assembly to "autonomous platforms" |
| **Security & Supply Chain** | Full-chain governance of LLM dependencies, model weights, datasets, vector DBs | Protected assets expand from images to "all AI engineering assets" |
| **Open Source & Ecosystem** | Upstream collaboration in AI Infra / Model Runtime / Agent Runtime | Not just "using open source" but "building the future in open source" |

## Current issue review

The [monthly tracker](https://github.com/pacoxu/AI-Infra/issues/159) sets priorities;
the [Q2 backlog](./docs/planning/executable-backlog-2026Q2.md) records what shipped against the original plan.

| Track | What changed | What still needs evidence |
| --- | --- | --- |
| [Kubernetes and scheduling](https://github.com/pacoxu/AI-Infra/issues/413) | Kubernetes [v1.37.4](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4) is stable; [v1.38.0-rc.1](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1) is a release candidate. Kueue released [v0.21.1](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.1). | The [single-cluster KWOK results](./docs/kubernetes/dra-kueue-kwok-results.md) do not validate [MultiKueue failover](https://github.com/pacoxu/AI-Infra/issues/363) or [GPU/NIC PCIe locality](https://github.com/pacoxu/AI-Infra/issues/438). |
| [Inference](https://github.com/pacoxu/AI-Infra/issues/414) | [vLLM v0.35.0 and SGLang v1.0.0](./docs/inference/README.md#vllm-and-sglang-release-baseline) change runtimes, launch flags, admin routes and P/D defaults; `sgl-router` replaces SGLang Model Gateway. | [Engine benchmarks](https://github.com/pacoxu/AI-Infra/issues/313) and [shared KV cache during replica churn](https://github.com/pacoxu/AI-Infra/issues/437) still need comparable runs on pinned versions. |
| [Agent infrastructure](https://github.com/pacoxu/AI-Infra/issues/415) | The [sandbox guide](./agent-infra/README.md#kubernetes-sig-agent-sandbox) covers the new Service selector; the Pod/VM [admission policy PR](https://github.com/pacoxu/AI-Infra/pull/440) is still open. | [MCP tool integrity and retry safety](https://github.com/pacoxu/AI-Infra/issues/436) and [durable Kubernetes recovery](https://github.com/pacoxu/AI-Infra/issues/439) are proposals, not validated capabilities. |
| [Training and observability](https://github.com/pacoxu/AI-Infra/issues/416) | [Trainer v2.4](./docs/training/kubeflow.md#kubeflow-trainer-v2) and [KubeRay v1.8](./docs/training/README.md) are released. | The [Trainer templates](https://github.com/pacoxu/AI-Infra/issues/293), instrumented SDK example and runnable dashboard are still outstanding. |

For the [Kubernetes AI conformance gap analysis](https://github.com/pacoxu/AI-Infra/issues/286), the
[v1.37 submission set](https://github.com/cncf/k8s-ai-conformance/tree/77332637cd5f1ac7b3513e20746ab93e61bbaecb/v1.37)
now includes VKS alongside GKE, Kubermatic, RKE2 and Talos. These are upstream submissions,
not a conformance result for this repository.

Two [audit](https://github.com/pacoxu/AI-Infra/issues/418) findings changed after the November review:

- **Landscape:** the November [maturity update](https://github.com/pacoxu/AI-Infra/pull/441) and
  [PNG refresh](https://github.com/pacoxu/AI-Infra/pull/444) landed. The
  [remaining catalog changes](https://github.com/pacoxu/AI-Infra/pull/442) are not merged;
  [asset cleanup](https://github.com/pacoxu/AI-Infra/issues/447) holds the PNG pending a retention decision.
- **Markdown:** the PNG refresh also fixed the existing lint findings without disabling rules.
  The [CI policy decision](https://github.com/pacoxu/AI-Infra/issues/422) is separate: lint is still advisory.
  This page now uses the reorganized AI Fundamentals sources below; the wider
  [link and watchlist audit](https://github.com/pacoxu/AI-Infra/issues/423) awaits
  [PR #417](https://github.com/pacoxu/AI-Infra/pull/417).

## ✅ Delivered

- GPU virtualization and sharing: [HAMi, MIG, vGPU and MPS](./docs/kubernetes/hami-gpu-sharing.md).
- Topology-aware scheduling: [TAS experiment design](./docs/kubernetes/tas-validation.md), not GPU benchmark results.
- Kernel optimization and quantization: [inference guide](./docs/inference/README.md).
- Agent runtime isolation: [sandbox control planes](./agent-infra/sandbox-control-planes-zh.md).
- Rack-scale hardware: [SuperNode architectures](./docs/hardware/supernode.md).
- DeepSeek inference: [DeepInfer and deepseek-recipe](./docs/inference/deepseek-serving.md).
- Vector databases: [memory, context and storage](./docs/inference/memory-context-db.md).
- LLM capability evaluation: [evaluation frameworks and benchmarks](./docs/observability/README.md).

## 🚀 Coming Soon

### AI Native Platform

- **Model/Agent Abstraction Patterns**: How to treat models and agents as
  first-class Kubernetes citizens, including CRD design patterns
- **Unified Model Governance**: Best practices for model versioning, rollout
  strategies, and multi-model orchestration

### Resource Scheduling

- **DRA updates**: New Dynamic Resource Allocation implementations like
  [DRANET](https://github.com/kubernetes-sigs/dranet)
- **Heterogeneous Computing**: Multi-accelerator scheduling across GPU, TPU,
  NPU, and custom ASICs
- **Power & Cost Optimization**: Energy-aware scheduling and cost models for
  AI workloads
- **NVIDIA Container Toolkit internals**: Deep dive into the underlying
  mechanisms of NVIDIA Container Toolkit for containerized GPU support —
  reference: [ForceInjection NVIDIA Container Toolkit](https://github.com/ForceInjection/AI-fundamentals/blob/main/04_cloud_native_ai_platform/k8s/01_nvidia_container_toolkit_analysis.md)
- **NVIDIA K8s Device Plugin analysis**: Architecture and implementation
  details of the NVIDIA Kubernetes device plugin —
  reference: [ForceInjection Device Plugin](https://github.com/ForceInjection/AI-fundamentals/blob/main/04_cloud_native_ai_platform/k8s/02_nvidia_k8s_device_plugin_analysis.md)

### GPU Profiling / Instrumentation / Monitoring

- **Nsight Systems**: End-to-end timeline profiling (CPU↔GPU, kernel launch,
  communication/IO overlap)
- **Nsight Compute**: Per-kernel metrics (occupancy, memory bandwidth, warp
  efficiency, etc.)
- **CUPTI**: Low-level interface for collecting GPU events and performance
  counters
- **NVTX (NVIDIA Tools Extension)**: Code annotation/range markers to improve
  Nsight readability and phase alignment

### Distributed Communication (NCCL / UCX / Gloo)

Collective communication libraries and high-performance networking frameworks
for distributed training and inference.

- **[NCCL](https://github.com/NVIDIA/nccl)**: Core GPU collective communication
  library (AllReduce, AllGather, etc.) — the backbone of distributed training
- **[UCX](https://github.com/openucx/ucx)**: High-performance communication
  framework supporting RDMA, shared memory, and network protocols
- **[Gloo](https://github.com/facebookincubator/gloo)**: Collective
  communication library commonly used in the PyTorch ecosystem

### Runtime Evolution

- **WASM for AI**: WebAssembly use cases in AI inference and edge deployments
- **Execution Graph Containerization**: Moving beyond process containerization
  to full inference DAG management

### Platform Engineering 2.0

- 🎓 **Weekly learning challenges & case studies**: Interactive learning
  materials to help engineers practice AI infrastructure concepts
- **Agentic workflow recovery**: Evaluate whether a controller can resume
  approved work without repeating side effects after a restart.
- **AI SRE Practices**: Site reliability engineering adapted for AI workloads
- **Autonomous Platform Patterns**: Self-healing, auto-scaling, and
  self-optimizing AI infrastructure

### Observability

- **Observability**: Advanced monitoring and metrics for AI workloads
  - eBPF for LLM (Deepflow)
  - AutoScaling Metrics and Strategies: TTFT, TPOT, ITL, etc.
  - [Agent SDK instrumentation and dashboards](https://github.com/pacoxu/AI-Infra/issues/416)

### Inference Frameworks & Distributed Serving

- **llm-d**: Cloud-native high-performance distributed LLM inference framework
  based on Kubernetes — reference:
  [ForceInjection llm-d intro](https://github.com/ForceInjection/AI-fundamentals/blob/main/04_cloud_native_ai_platform/k8s/05_llm_d_intro.md)
- **vLLM + LWS multi-node inference**: Using LeaderWorkerSet (LWS) controller
  for multi-node, multi-GPU inference deployments on Kubernetes — reference:
  [ForceInjection LWS intro](https://github.com/ForceInjection/AI-fundamentals/blob/main/04_cloud_native_ai_platform/k8s/04_lws_intro.md)

### RL & Alignment (Post-Training / RLHF)

Reinforcement Learning from Human Feedback (RLHF) and post-training alignment
frameworks for large language models.

- **[verl](https://github.com/volcengine/verl)**: RL training system framework
  for LLMs, featuring flexible rollout backends (vLLM/SGLang) — ByteDance /
  VolcEngine
- **[SLIME](https://github.com/THUDM/SLIME)**: RL scaling framework designed
  for LLM post-training — THUDM
- **[OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)**: Open-source RLHF
  training framework with support for PPO, DPO, and GRPO
- **[TRL](https://github.com/huggingface/trl)**: PPO/DPO and other alignment
  trainers in the HuggingFace ecosystem

### KV Cache Deep Dives

- **Mooncake architecture**: Detailed analysis of the KV-cache-centric LLM
  inference system design — reference:
  [ForceInjection Mooncake architecture](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/04_mooncake/01_mooncake_architecture.md)
- **LMCache detailed analysis**: Source-level deep dive into LMCache covering
  its four-layer storage architecture (L1-L4), connector, engine, storage
  backends, controller, server, CacheBlend, and CacheGen — references:
  - [LMCache overview](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/01_lmcache/01_lmcache_overview.md)
  - [LMCacheConnector](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/01_lmcache/02_lmcache_connector.md)
  - [LMCacheEngine](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/01_lmcache/03_lmcache_engine.md)
  - [CacheBlend](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/01_lmcache/14_cache_blend.md)
  - [CacheGen](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/01_lmcache/15_cachegen.md)
- **Alibaba Cloud Tair KVCache**: Enterprise-grade centralized KVCache
  management system design and comparison with LMCache — reference:
  [ForceInjection Tair KVCache](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/kv_cache/02_systems/02_tair_kvcache/01_tair-kvcache-architecture-design.md)
- **vLLM KV Offloading vs LMCache**: Architecture comparison covering storage
  hierarchy and cross-instance sharing capabilities — reference:
  [vLLM native KV offloading](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/vllm/module_analysis/native_kv_offloading.md)

### Storage & Checkpoint IO

High-performance distributed file systems and tensor serialization formats for
training checkpoints and model weights.

#### Distributed File Storage

- **[3FS (Fire-Flyer File System)](https://github.com/deepseek-ai/3FS)**:
  High-performance distributed file storage optimized for AI training workloads,
  especially for high-concurrency random reads (model loading) and small
  file / metadata IO — from DeepSeek

#### Checkpoint / Tensor IO

- **[safetensors](https://github.com/huggingface/safetensors)**: Simple, safe
  tensor serialization format for model weights — zero-copy, no arbitrary code
  execution (HuggingFace)
- **[TensorStore](https://github.com/google/tensorstore)**: Library for
  reading/writing large multi-dimensional arrays and sharded checkpoints — Google

### Deployment Best Practices

- **DeepSeek-V3 MoE deployment on H20**: Deployment guide and SLO validation
  for DeepSeek-V3 MoE model with vLLM on H20 hardware — reference:
  [ForceInjection DeepSeek-V3 deployment](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/deployment/deepseek_v3_h20_vllm_deep_dive.md)
- **Qwen2-VL-7B on Huawei Ascend**: Deployment optimization for multimodal
  models on domestic Huawei Ascend hardware — reference:
  [ForceInjection Qwen2-VL Huawei](https://github.com/ForceInjection/AI-fundamentals/blob/main/09_inference_system/deployment/qwen2_vl_7b_huawei.md)

### Model Optimization

- **A general/basic guide about LLM**: Covering LLM fundamentals, MoE
  architectures, Ollama, and related tools
- **GPU Architecture & CUDA Programming**: Hardware fundamentals, parallel
  computing principles, and performance optimization strategies for GPU-based
  AI workloads — reference:
  [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)

### Security & Supply Chain

- **LLM Security & Compliance/Policy**: Security best practices and policy
  enforcement for LLM deployments
- **AI Supply Chain Security**: Model weight provenance, dataset governance,
  and "hallucination dependency" management
- **Vector Database Security**: Security patterns for embedding stores and
  retrieval systems

### Agent Communication

- **MCP tool calls**: Distinguish a transport retry from a new logical operation.
  The existing [protocol overview](./agent-infra/README.md) is not a retry contract.

### Typical End-to-End Stack Architectures

Reference architectures combining layers across the AI Native stack for common
large-scale AI workloads:

#### Large-Scale Pre-Training / Fine-Tuning

GPU OS (MIG / Profiling) → Distributed Communication (NCCL + K8s / Slurm) →
PyTorch + Megatron-LM / DeepSpeed / FSDP → Storage (3FS) + Checkpoint IO
(safetensors / TensorStore)

#### Post-Training / RLHF

PyTorch → TRL / verl / OpenRLHF / SLIME → rollout backend (SGLang / vLLM) →
K8s + Ray (KubeRay)

#### Large-Scale Online Inference (Engine to Cluster)

Weights / Models (3FS) → Engine (vLLM / TensorRT-LLM / SGLang) → Serving
(KServe / Ray Serve / Triton Inference Server / BentoML) → Gateway / Routing
(sgl-router / AIBrix) → Control Plane (llm-d / NVIDIA Dynamo) → KV Cache
(LMCache) → Kernel Acceleration (Triton / tilelang / FlashInfer / FlashAttention
/ CUTLASS / DeepGEMM)

## 🚫 Out of Scope

The following topics are currently considered out of scope for this repository.
They may be valuable but are either too broad, covered extensively elsewhere,
or don't align closely with the repository's focus on Kubernetes-based AI
infrastructure:

- **General Observability Projects**: Tools like Prometheus, Grafana,
  OpenTelemetry, etc. (These are well-documented elsewhere and not
  AI-specific)
- **RAG**: Retrieval-Augmented Generation architectures and implementations

## 💬 Discussion & Contributions

For some topics, we may open dedicated issues for discussion before deciding
whether to include them. If you have suggestions for new topics or want to
contribute learning materials, please:

- Open an issue to discuss the topic
- Check existing issues for ongoing discussions
- Submit a pull request with new content that aligns with the repository's
  focus

## 📅 Update Schedule

Review the strategic roadmap quarterly. Keep issue-level progress in the monthly tracker.
