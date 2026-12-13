---
status: Active
maintainer: pacoxu
last_updated: 2026-12-12
tags: inference, llm, vllm, sglang, serving, optimization
canonical_path: docs/inference/README.md
---

# LLM Inference Platforms & Engines

Comprehensive overview of LLM inference platforms, engines, and optimization
techniques for Kubernetes-native deployments.

More details about specific platforms and techniques:

- [Model Architectures (Llama, Qwen, DeepSeek, Flux)](./model-architectures.md)
- [DeepInfer and deepseek-recipe](./deepseek-serving.md)
- [NVIDIA Dynamo: Panorama Architecture](./dynamo.md)
- [LoRA: Low-Rank Adaptation for Efficient LLM Serving](./lora.md)
- [Grove: Kubernetes API for Inference Orchestration](./grove.md)
- [kube-agentic-networking: Agentic Networking Governance](./kube-agentic-networking.md)
- [OME: Kubernetes Operator for LLM Management](./ome.md)
- [Serverless AI Inference (Knative, AWS SageMaker, Platform Comparison)](./serverless.md)
- [Model Switching and Dynamic Scheduling (Aegaeon, vLLM Sleep Mode)](./model-switching.md)
- [Caching in LLM Inference](./caching.md)
- [Memory, Context, and Database for AI Agents](./memory-context-db.md)
- [Large Scale Experts (MoE Models)](./large-scale-experts.md)
- [Model Lifecycle Management (Cold-Start, Sleep Mode, FMA, Dynamo Snapshot)](./model-lifecycle.md)
- [One Diagram for Model Distribution (HF, MatrixHub, Harbor, Dragonfly, ModelPack, ModelExpress)](./model-distribution-stack.md)
- [Performance Testing & Benchmark Tools](./performance-testing.md)
- [SuperNode architectures（Vera Rubin NVL72、Shanghai Cube）](../hardware/supernode.md)
- [Inference Conformance and Preflight Gate](./inference-conformance.md)
- [KCD Hangzhou 2026: AI Infra & LLM Serving Track Notes (Chinese)](./kcd-hangzhou-2026-serving-zh.md)

## Inference Platform Landscape

The inference platform ecosystem can be organized into three layers:

### Inference Engines (底座引擎)

The core serving engines that execute LLM inference:

| Engine | Organization | Key Features |
| --- | --- | --- |
| [vLLM](https://github.com/vllm-project/vllm) | vLLM Project (LF AI) | PagedAttention, continuous batching, widest model support |
| [SGLang](https://github.com/sgl-project/sglang) | SGLang Team | RadixAttention, fast structured output, speculative decoding |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA | CUDA-optimized, highest throughput on NVIDIA hardware |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | NVIDIA | Multi-framework, dynamic batching, model ensembles |
| [TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference) | Hugging Face | Production-ready, Flash Attention, Paged Attention |
| [MindIE](https://www.hiascend.com/software/mindie) | Huawei | Ascend NPU optimized inference engine |
| [lmdeploy](https://github.com/InternLM/lmdeploy) | Shanghai AI Lab | Turbomind kernel, continuous batching, quantization |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | ggml-org | CPU/GPU inference, GGUF format, edge deployment |
| [Ollama](https://github.com/ollama/ollama) | Ollama | Developer-friendly, local deployment, model library |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | Microsoft | Cross-platform, multi-framework, hardware acceleration |
| [OpenVINO](https://github.com/openvinotoolkit/openvino) | Intel | Intel hardware optimized, model optimization toolkit |
| [DeepInfer](https://github.com/deepseek-ai/DeepInfer) | DeepSeek | Offline inference for DeepSeek-V4.1-Flash; Attention DP / CP, MoE EP, DSpark; SM100 and Ascend 950 |

#### vLLM and SGLang release baseline

As of 2026-12-12, the latest stable releases are
[vLLM v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) (2026-12-08) and
[SGLang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) (2026-12-04).
The table summarizes their release notes. This repository has not run either release.

| Area | vLLM v0.35.0 | SGLang v1.0.0 |
| --- | --- | --- |
| Runtime and packages | Release images move from Python 3.12 to 3.14. The default CUDA build moves from 13.0.3 to 13.2.1; ROCm images and wheels use ROCm 10.1, and `rocm101` wheels support only Python 3.14. | `lmsysorg/sglang:v1.0.0` targets CUDA 13. A PyPI install needs a CUDA 13 driver and toolkit 13.0 or newer. FA3 and FlashMLA now ship as `sgl-fa3` and `sgl-flash-mla`; `flash-attn-4` is no longer installed by default. |
| Launch compatibility | Removes Mamba1 models, the `lm-format-enforcer` backend, `--mamba-cache-mode`, `--log-config-file` and `--disable-cascade-attn`. Legacy `api_server`, `grpc_server` and `run_batch` entrypoints, and the TorchAO backend, are scheduled for removal in v0.37.0. | Options deprecated in 0.5 stop startup and name their replacement; for example, `--dp-size <N> --enable-dp-attention` becomes `--attn-dp-size <N>`. Invalid environment values also stop startup. A setting SGLang cannot honor is rejected instead of being adjusted or ignored in the cases fixed by 1.0. |
| Routing and readiness | Adds `/health_generate` to the Python and Rust frontends. The Rust frontend fails at launch for unsupported multimodal models and unimplemented environment-only settings. | [`sgl-router` 0.1.0](https://github.com/sgl-project/sglang/tree/v1.0.0/sgl-router) replaces the removed SGLang Model Gateway, but some gateway features are not available yet. The Rust server is experimental and off unless `SGLANG_RUST_SERVER=1`. |
| Security | Fixes a `--root-path` authentication bypass and an int32 pointer overflow that could disclose data across users. Adds limits for media preprocessing and tokenization. | Weight updates, LoRA load/unload, profiling, `/pause_generation` and HiCache storage controls require `--admin-api-key`; `--api-key` alone returns 403. `/flush_cache` and `/abort_request` are unchanged. |
| P/D and KV cache | Adds `prefill_context_kv_only` for prefill instances, NIXL pulls from pipeline-parallel prefill stages, lost-prefill detection for Mooncake, and GPUDirect Storage KV offloading. | Removes PD multiplexing, adds an opt-in Mooncake TENT backend, and requires matching DSpark/DFLASH KV layouts for prefill and decode. Startup fails if Mooncake rejects KV buffer registration. |
| RL and weight updates | Direct weight reload is enabled by default with `VLLM_RELOAD_MODE=auto`; adds `connex` RDMA and `sparse_disk` weight-transfer backends. | HTTP weight-update routes follow the admin-key rule. Repeated or retried memory release and resume requests no longer stop the scheduler. |

Pin the image digest, driver and launch command before upgrading. Treat performance numbers in
the release notes as upstream claims; compare engines only with the
[benchmark baseline](./performance-testing.md#engine-comparison-baseline).

### Inference Platforms (推理平台)

Kubernetes-native platforms for orchestrating LLM inference at scale:

| Platform | Organization | Architecture | Key Features |
| --- | --- | --- | --- |
| [AIBrix](https://github.com/vllm-project/aibrix) | vLLM Project | StormService + RoleSet CRDs | High-density LoRA, gateway, autoscaling, P/D disaggregation |
| [Grove](https://github.com/ai-dynamo/grove) | NVIDIA (ai-dynamo) | PodCliqueSet CRDs | Hierarchical gang scheduling, topology-aware, multi-level autoscaling, startup ordering |
| [Kthena](https://github.com/volcano-sh/kthena) | Volcano (CNCF Sandbox) | Serving Group / LWS | Gang scheduling, topology-aware, revision control |
| [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) | NVIDIA | Grove + Kubernetes integration (LWS / RBG) | NVIDIA-optimized, disaggregated serving, KV routing |
| [OME](https://github.com/ome-projects/ome) | SGLang Project | Operator pattern | Model management, lifecycle, multi-engine support |
| [KServe](https://github.com/kserve/kserve) | CNCF Incubating | InferenceService CRD | Multi-framework, canary, explainability, serverless |
| [llm-d](https://github.com/llm-d/llm-d) | Red Hat / IBM | Dual LWS + KServe | P/D disaggregation reference implementation |
| [vLLM production-stack](https://github.com/vllm-project/production-stack) | vLLM Project | Helm-based | Router, multi-instance, KV-aware routing |
| [Kaito](https://github.com/kaito-project/kaito) | Microsoft (CNCF Sandbox) | Workspace CRD | GPU auto-provisioning, preset models, AKS integration |
| [Ray Serve](https://github.com/ray-project/ray) | Anyscale / Ray | Ray-based | Online serving, autoscaling, model composition, multi-replica |
| [BentoML](https://github.com/bentoml/BentoML) | BentoML | BentoService | Model packaging, multi-framework, cloud deployment |

### Orchestration & Routing (编排与路由)

Components that handle request routing, load balancing, and P/D disaggregation:

| Component | Project | Purpose |
| --- | --- | --- |
| Gateway API Inference Extension | Kubernetes SIG | Inference-aware routing via Gateway API |
| AIBrix Gateway | AIBrix | LLM-aware routing, load balancing, prefix caching |
| kube-agentic-networking | Kubernetes SIGs | Agentic networking policy and governance for agent-to-tool/API traffic |
| Kthena Router | Kthena | Topology-aware P/D routing |
| LMCache | [LMCache](https://github.com/LMCache/LMCache) | KV cache offloading and reuse |
| Mooncake | [Moonshot AI](https://github.com/kvcache-ai/Mooncake) | KV cache-centric disaggregated inference |
| RBG | [SGLang](https://github.com/sgl-project/rbg) | RoleBasedGroup CRD for multi-role inference orchestration |
| sgl-router | [SGLang](https://github.com/sgl-project/sglang/tree/v1.0.0/sgl-router) | Rust router for SGLang workers, including P/D deployments; v0.1.0 replaces SGLang Model Gateway |

### Protocol adapters (协议适配)

Libraries that sit between an API gateway and an inference engine. They
render model-specific prompts and parse output. They do not route traffic or
run the model.

| Component | Project | Purpose |
| --- | --- | --- |
| deepseek-recipe | [DeepSeek](https://github.com/deepseek-ai/deepseek-recipe) | Messages / Chat Completions / Responses ↔ DeepSeek V4 and V4.1 prompts and token ids |

DeepInfer is the engine on the other side of that contract. The open-source
drop stops at offline inference: a KV cache system, VE / prefill / decode
disaggregation, and DP replica load balancing stay platform work. See
[DeepInfer and deepseek-recipe](./deepseek-serving.md).

## Featured Projects

### AIBrix

[`AIBrix`](https://github.com/vllm-project/aibrix) is an open-source,
cloud-native solution optimized for deploying, managing, and scaling
large language model (LLM) inference in enterprise environments. As part
of the vLLM project ecosystem, AIBrix provides essential building blocks
for constructing scalable GenAI inference infrastructure.

**Key highlights:**

- High-density LoRA management and dynamic switching
- LLM-aware gateway and intelligent routing
- App-tailored autoscaling for LLM workloads
- Distributed inference and KV cache capabilities
- Cost-efficient heterogeneous serving with SLO guarantees

For detailed information, see [AIBrix Introduction](./aibrix.md).

### Grove

[`Grove`](https://github.com/ai-dynamo/grove) is a Kubernetes API providing a
single declarative interface for orchestrating any AI inference workload — from
simple single-pod deployments to complex multi-node, disaggregated systems.
Grove describes the entire inference serving system (prefill, decode, routing,
etc.) as a single `PodCliqueSet` Custom Resource, from which the platform
coordinates hierarchical gang scheduling, topology-aware placement, multi-level
autoscaling, and explicit startup ordering.

**Key highlights:**

- **Hierarchical gang scheduling** – atomically schedules all required pods
  across multiple roles and scaling groups
- **Topology-aware placement** – places pods within NVLink domains or RDMA
  networks for minimal communication latency
- **Multi-level autoscaling** – independently scales PodCliques while honouring
  gang constraints
- **Startup ordering** – guarantees correct initialisation sequences (e.g.,
  workers before leader)
- **Single CRD** – entire inference system described in one `PodCliqueSet` CR

For detailed information, see [Grove: Kubernetes Inference Orchestration](./grove.md).

### kube-agentic-networking

[`kube-agentic-networking`](https://github.com/kubernetes-sigs/kube-agentic-networking)
focuses on network policy and governance for agent workflows on Kubernetes.
This helps platform teams control and audit how agents access tools, APIs,
and inference endpoints in multi-tenant environments.

**Key highlights:**

- **Agent-aware network governance**: policy boundaries for agent-to-tool/API
  traffic
- **Kubernetes-native posture**: designed to fit existing cluster policy and
  platform operations
- **Security and compliance fit**: improves least-privilege controls and
  auditability for agentic systems

For detailed information, see
[kube-agentic-networking: Agentic Networking Governance](./kube-agentic-networking.md).

### Kthena

[`Kthena`](https://github.com/volcano-sh/kthena) is a Kubernetes-native LLM
inference platform that transforms how organizations deploy and manage Large
Language Models in production. Kthena is part of the Volcano ecosystem and
provides comprehensive infrastructure for scalable LLM inference. **Latest
release: v1.0.0** adds coordinated role-level P/D autoscaling, session-aware
routing, safer role-level rolling updates, and richer cache-aware observability.

**Key highlights:**

- **LeaderWorkerSet Integration**: Native support for distributed inference
  with leader-worker topologies
- **Topology-Aware Scheduling**: Role-level gang scheduling and network
  topology awareness for optimized P/D disaggregation (requires Volcano v1.14+)
- **ModelServing Revision Control**: Native version control for ModelServing
  with rollback capabilities
- **Router Observability**: Comprehensive metrics, debug port, and E2E testing
  for production reliability
- **Enhanced Rolling Updates**: Configurable maxUnavailable for faster rollouts
- **Coordinated P/D Autoscaling**: Independent role metrics with optional
  prefill/decode replica-ratio constraints
- **Session Boost**: Prioritizes follow-up requests to improve warm KV-cache reuse
- **Plugin Framework**: Extensible architecture for custom configuration logic
- **vLLM Data Parallel**: Support for vLLM data parallel deployment modes

### llm-d

[`llm-d`](https://github.com/llm-d/llm-d) is a production-ready LLM inference
platform that implements Prefill-Decode disaggregation using a dual
LeaderWorkSet (LWS) architecture. llm-d demonstrates best practices for
orchestrating disaggregated inference workloads on Kubernetes.

**Key highlights:**

- Dual LWS architecture for P/D disaggregation
- **KServe integration**: Built on KServe's InferenceService abstraction for
  cloud-native model serving
- LMCache integration for efficient KV cache management
- Routing sidecar for intelligent request routing
- Production-grade reference implementation for P/D disaggregation

See
[Best of Both Worlds: Cloud-Native AI Inference at Scale using KServe and llm-d](https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d)
for a detailed walkthrough of the joint KServe + llm-d architecture.

For detailed information about P/D disaggregation implementations, see
[Prefill-Decode Disaggregation](./pd-disaggregation.md).

### NVIDIA Dynamo

[`Dynamo`](https://github.com/ai-dynamo/dynamo) is NVIDIA's open-source
distributed inference framework optimized for AI factories. Dynamo supports
disaggregated prefill-decode architectures and provides deep integration with
NVIDIA hardware and software stacks.

**Key highlights:**

- **Disaggregated serving**: Native P/D disaggregation with KV cache routing
- **Dual deployment modes**: Grove (NVIDIA-native) and Kubernetes-native patterns
  (including LWS and emerging RBG workflows)
- **Smart KV routing**: Intelligent routing based on KV cache locality
- **NIXL transport**: High-performance KV cache transfer protocol
- **AIConfigurator**: Data-driven P/D configuration optimization tool
- **Snapshot (checkpoint/restore)**: CRIU + `cuda-checkpoint` warm start of
  initialized workers (~10 s vs ~1 min cold); see
  [model lifecycle](./model-lifecycle.md#dynamo-snapshot-checkpoint--restore)
- **RBG ecosystem progress**: Companion examples merged in
  [sgl-project/rbg#255](https://github.com/sgl-project/rbg/pull/255), while
  Dynamo-side integration guide is tracked in
  [ai-dynamo/dynamo#5457](https://github.com/ai-dynamo/dynamo/pull/5457)

For a top-down view of how Dynamo fits together with Grove, Planner, KVBM,
NIXL, and the underlying hardware and storage tiers, see
[NVIDIA Dynamo: Panorama Architecture](./dynamo.md).

### KServe

[`KServe`](https://github.com/kserve/kserve) is a CNCF Incubating project that
provides a Kubernetes-native platform for deploying ML models at scale, with
growing support for LLM inference workloads.

**Key highlights:**

- **InferenceService CRD**: Unified API for model serving across frameworks
- **LLMInferenceService CRD**: Dedicated API for LLM serving and P/D
  disaggregation with native vLLM/LMCache integration
- **LMCache integration**: KV cache offloading for LLM serving
- **Canary deployments**: Safe rollout with traffic splitting
- **Serverless serving**: Knative-based scale-to-zero support
- **llm-d integration**: Foundation for disaggregated LLM serving via dual LWS
  architecture

The combination of KServe + llm-d delivers cloud-native AI inference at scale.
See
[Best of Both Worlds: Cloud-Native AI Inference at Scale using KServe and llm-d](https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d)
for the full architecture overview.

For P/D disaggregation details, see
[Prefill-Decode Disaggregation](./pd-disaggregation.md).

## Kernel Optimization (算子与内核优化)

Low-level GPU kernel libraries that accelerate LLM inference operations:

### Kernel DSL & Codegen

- [`Triton (triton-lang)`](https://github.com/triton-lang/triton): Python-like
  DSL for writing custom GPU kernels, widely used in vLLM and SGLang
- [`tilelang`](https://github.com/tile-ai/tilelang): DSL targeting
  high-performance tiled kernel generation for AI workloads

### Transformer Kernels

- [`FlashInfer`](https://github.com/flashinfer-ai/flashinfer): High-performance
  inference-side kernels (attention, MoE, etc.), used by vLLM and SGLang
- [`FlashAttention`](https://github.com/Dao-AILab/flash-attention): Classic
  memory-efficient attention kernel
- [`xFormers`](https://github.com/facebookresearch/xformers): Optimized
  transformer building blocks and related kernels (Meta)
- [`FlashMLA`](https://github.com/deepseek-ai/FlashMLA): MLA decoding kernels
  used by DeepInfer, and integrated by vLLM and SGLang for DeepSeek models
- [`DeepSelect`](https://github.com/deepseek-ai/DeepSelect): Top-k selection
  for DeepSeek sparse attention

### Math Primitives

- [`CUTLASS`](https://github.com/NVIDIA/cutlass): NVIDIA's GEMM/operator
  building blocks for CUDA
- [`DeepGEMM`](https://github.com/deepseek-ai/DeepGEMM): High-performance GEMM
  implementation from DeepSeek
- [`TileKernels`](https://github.com/deepseek-ai/TileKernels): Tiled kernels
  consumed by DeepInfer alongside in-tree TileLang ops

### MoE Communication

- [`DeepEP`](https://github.com/deepseek-ai/DeepEP): Expert-parallel dispatch
  and combine, overlapping MoE communication with compute

## Quantization (量化与低精度)

Model quantization tools reduce memory footprint and improve inference speed:

| Tool | Organization | Description |
| --- | --- | --- |
| [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) | bitsandbytes | 8-bit/4-bit training and inference quantization |
| [GPTQ](https://github.com/IST-DASLab/gptq) / [AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ) | IST-DASLab | Post-training quantization for GPT models |
| [AWQ](https://github.com/mit-han-lab/llm-awq) | MIT Han Lab | Activation-aware weight quantization |
| [AMD Quark](https://quark.docs.amd.com/) | AMD | Model optimization and quantization for AMD ecosystem |
| [LLM Compressor](https://github.com/vllm-project/llm-compressor) | vLLM Project | LLM compression/quantization toolchain |
| [NVIDIA ModelOpt](https://github.com/NVIDIA/Model-Optimizer) | NVIDIA | Model optimization and quantization for NVIDIA ecosystem |

## Cost Optimization

GPU infrastructure is expensive. Effective cost optimization for inference
workloads involves several strategies:

### GPU Sharing

Run multiple workloads on a single GPU to increase utilization:

| Method | Mechanism | Best For |
| --- | --- | --- |
| **Time-slicing** | CUDA time-multiplexing between pods | Small models, dev/test |
| **MIG (Multi-Instance GPU)** | Hardware GPU partitioning (A100/H100) | Isolated, predictable workloads |
| **MPS (Multi-Process Service)** | CUDA context sharing with memory isolation | Batch inference, high throughput |
| **HAMi** | Software GPU memory/core quotas and scheduling | Flexible fractions, heterogeneous accelerators |
| **vGPU** | Virtualized GPU with memory limits | Enterprise multi-tenancy |

**MIG configuration via NVIDIA GPU Operator:**

```yaml
# Enable MIG on a node with NVIDIA A100
# 7 equal slices of 1/7 A100 each (10GB per slice)
kubectl label node <node> nvidia.com/mig.config=all-1g.10gb
```

See [NVIDIA GPU Operator](../kubernetes/nvidia-gpu-operator.md) for MIG setup,
and [HAMi / MIG / GPU Sharing](../kubernetes/hami-gpu-sharing.md) for
platform-level tradeoffs.

### Spot / Preemptible Instances

Use spot instances for **fault-tolerant training** workloads with checkpointing
enabled. Cloud providers offer 60–80% discounts for interruptible compute:

- **AWS**: EC2 Spot Instances with Karpenter for automatic re-provisioning
- **GCP**: Spot VMs with GKE auto-provisioning
- **Azure**: Azure Spot VMs with AKS node pools

Key requirements for spot-safe training:

- Regular checkpointing (every 5–15 minutes)
- Graceful shutdown handling (`SIGTERM` → checkpoint → exit)
- Kueue or Volcano with preemption-aware job requeue

### Inference Cost Optimization

- **Quantization**: INT8/INT4 reduces GPU memory by 2–4x, enabling more
  replicas per GPU. See [Quantization](#quantization-量化与低精度) section above.
- **Speculative decoding**: Use a small draft model to accelerate the main
  model (reduces TPOT, improves throughput)
- **Continuous batching**: vLLM/SGLang's default batching maximizes GPU
  utilization across concurrent requests
- **Prefix caching**: Cache KV states for repeated prompt prefixes
  (see [Caching Strategies](./caching.md))
- **Model colocation**: Schedule inference + batch workloads on the same node
  using Koordinator's mixed deployment mode

### Rightsizing

Profile actual GPU utilization to identify over-provisioned workloads:

- **DCGM Exporter** metrics: `DCGM_FI_DEV_GPU_UTIL`, `DCGM_FI_DEV_FB_USED`
- **vLLM metrics**: `vllm:gpu_cache_usage_perc`, `vllm:num_requests_running`
- Set resource requests equal to actual P95 utilization (not peak)

**References:**

- [Inference Cost Optimization Guide](../archive-blog/2026-01-15/2026-01-15-inference-cost-optimization_zh.md)
  (Chinese) — detailed 5-strategy framework
- [Serverless Inference](./serverless.md) — scale-to-zero with KEDA for
  variable traffic patterns
