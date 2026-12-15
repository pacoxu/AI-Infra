---
status: Active
maintainer: pacoxu
last_updated: 2026-12-14
tags: inference, pd-disaggregation, prefill-decode, llm-optimization
canonical_path: docs/inference/pd-disaggregation.md
---

# PD Disaggregation in LLM Inference

This document introduces the concept of Prefill–Decode (PD) disaggregation in
large language model (LLM) inference, its benefits, current implementation
status in common AI Infra projects, and the future roadmap for its adoption.

## Table of Contents

- [What is PD Disaggregation](#what-is-pd-disaggregation)
- [Parallelism Strategies in LLM Inference](#parallelism-strategies-in-llm-inference)
  - [Tensor Parallelism (TP)](#tensor-parallelism-tp)
  - [Data Parallelism (DP)](#data-parallelism-dp)
  - [Pipeline Parallelism (PP)](#pipeline-parallelism-pp)
  - [Expert Parallelism (EP)](#expert-parallelism-ep)
  - [Sequence Parallelism (SP)](#sequence-parallelism-sp)
  - [Zero Redundancy Parallelism (ZP)](#zero-redundancy-parallelism-zp)
- [Workload Solutions](#workload-solutions)
  - [LWS (LeaderWorkSet)](#lws-leaderworkset)
  - [SGLang RBG](#sglang-rbg)
  - [AIBrix StormService](#aibrix-stormservice)
  - [Volcano Kthena](#volcano-kthena)
  - [llm-d](#llm-d)
- [Project Support Status](#project-support-status)
  - [vLLM and SGLang engines](#vllm-and-sglang-engines)
  - [NVIDIA Dynamo](#nvidia-dynamo)
  - [vLLM production stack](#vllm-production-stack)
  - [AIBrix](#aibrix)
  - [KServe](#kserve)
- [Scaling P/D Workloads](#scaling-pd-workloads)
  - [Challenges with Traditional Autoscaling](#challenges-with-traditional-autoscaling)
  - [Configuration Optimization with AIConfigurator](#configuration-optimization-with-aiconfigurator)
  - [SLA-Based Scheduling in Kubernetes](#sla-based-scheduling-in-kubernetes)
- [References](#references)

---

## What is PD Disaggregation

In LLM inference, the process can be divided into two distinct phases:

- **Prefill**: processes the entire input prompt in parallel, builds KV cache.
- **Decode**: generates output tokens one by one using the KV cache.

In a monolithic setup, both prefill and decode run on the same GPU, which
causes resource contention (e.g., prefill latency impacting decode throughput).
**PD Disaggregation** addresses this by disaggregating prefill and decode
phases into separate GPU workers or nodes.

**Benefits:**

- Improved latency (TTFT and TPOT)
- Higher throughput per GPU
- Independent scaling and tuning of each phase
- Flexibility for scheduling and load balancing

---

## Parallelism Strategies in LLM Inference

Large Language Model inference and training require distributed computing
strategies to handle massive model sizes and high computational demands.
Different parallelism strategies can be combined to optimize performance,
memory usage, and throughput. These strategies are particularly important
when implementing PD disaggregation architectures.

### Tensor Parallelism (TP)

**Tensor Parallelism** distributes individual layers of a neural network
across multiple devices by splitting tensors (weight matrices and
activations) along specific dimensions.

**How It Works:**

- Split weight matrices and activations across multiple GPUs
- Each GPU processes a portion of the computation for each layer
- Results are synchronized through all-reduce operations
- All GPUs work on the same input data simultaneously

**Example:**

```text
Input → [GPU 1: W1_part1] → AllReduce → Output
        [GPU 2: W1_part2] →
        [GPU 3: W1_part3] →
```

**Characteristics:**

- **Granularity**: Per-layer parallelism
- **Communication**: High-frequency all-reduce operations between GPUs
- **Memory**: Model weights distributed across devices
- **Use Case**: Large models that don't fit on a single GPU

**Benefits:**

- Enables running models larger than single GPU memory
- Low latency for small batch sizes
- Efficient for attention layers and FFN networks

**Challenges:**

- High communication overhead between GPUs
- Requires fast interconnect (NVLink, InfiniBand)
- Limited by number of dimensions that can be split

**PD Disaggregation Context:**

In PD disaggregation, TP is commonly used within prefill or decode workers
when model sizes exceed single GPU capacity. For example, a prefill worker
might use TP=4 to distribute the model across 4 GPUs, while decode workers
use TP=2.

### Data Parallelism (DP)

**Data Parallelism** replicates the entire model on each device and
distributes different batches of input data across devices.

**How It Works:**

- Full model copy on each GPU
- Each GPU processes different input samples
- Gradients synchronized during training (less relevant for inference)
- Independent processing of different requests

**Example:**

```text
Request 1 → [GPU 1: Full Model] → Response 1
Request 2 → [GPU 2: Full Model] → Response 2
Request 3 → [GPU 3: Full Model] → Response 3
```

**Characteristics:**

- **Granularity**: Sample/batch-level parallelism
- **Communication**: Minimal for inference (only during training)
- **Memory**: Full model replicated on each device
- **Use Case**: High-throughput serving with smaller models

**Benefits:**

- Linear throughput scaling with number of GPUs
- No inter-GPU communication during inference
- Simple implementation and debugging
- Fault tolerance (one replica failure doesn't affect others)

**Challenges:**

- Memory inefficient (full model on each GPU)
- Limited to models that fit on single GPU
- No benefit for single large requests

**PD Disaggregation Context:**

DP is used to scale prefill and decode workers independently. For example,
deploying 4 prefill replicas and 8 decode replicas based on workload
characteristics. Each replica processes different requests independently.

### Pipeline Parallelism (PP)

**Pipeline Parallelism** divides the model into sequential stages and
assigns each stage to a different device, forming a pipeline of computation.

**How It Works:**

- Model split into sequential chunks (layers 1-10, 11-20, 21-30, etc.)
- Each stage assigned to a different GPU
- Forward pass flows through the pipeline
- Multiple microbatches processed simultaneously for efficiency

**Example:**

```text
Input → [GPU 1: Layers 1-10] → [GPU 2: Layers 11-20] →
        [GPU 3: Layers 21-30] → [GPU 4: Layers 31-40] → Output
```

**Characteristics:**

- **Granularity**: Layer-group parallelism
- **Communication**: Point-to-point between adjacent stages
- **Memory**: Model partitioned sequentially across devices
- **Use Case**: Very deep models with sequential dependencies

**Benefits:**

- Reduced memory per GPU (only subset of layers)
- Lower communication than TP (only between stages)
- Good for very deep models
- Compatible with heterogeneous GPU clusters

**Challenges:**

- Pipeline bubbles (idle time when filling/draining pipeline)
- Sequential dependency limits parallelism
- Complex scheduling required for efficiency
- Load imbalance if stages have different computation times

**PD Disaggregation Context:**

PP can be used within prefill or decode workers for extremely large models.
For instance, a prefill worker might use PP=4 to split a 176B parameter
model across 4 stages, with each stage potentially using TP internally.

### Expert Parallelism (EP)

**Expert Parallelism** is specific to Mixture of Experts (MoE) models,
distributing different experts across devices.

**How It Works:**

- Each GPU hosts a subset of experts
- Router network determines which experts to activate
- Tokens routed to appropriate GPUs based on expert selection
- Only activated experts perform computation

**Example:**

```text
Input Token → Router → [GPU 1: Expert 1, 2]
                    → [GPU 2: Expert 3, 4]
                    → [GPU 3: Expert 5, 6]
                    → [GPU 4: Expert 7, 8] → Output
```

**Characteristics:**

- **Granularity**: Expert-level parallelism
- **Communication**: Dynamic routing between devices
- **Memory**: Experts distributed, router replicated
- **Use Case**: MoE models with many experts

**Benefits:**

- Enables scaling to hundreds of experts
- Sparse activation reduces computation per token
- Natural load balancing across GPUs
- Memory efficient for large expert sets

**Challenges:**

- Load imbalance if some experts more frequently used
- All-to-all communication overhead for token routing
- Complex failure handling (expert unavailability)
- Router network becomes a bottleneck

**PD Disaggregation Context:**

In disaggregated MoE serving, EP can be applied differently to prefill and
decode workers. Prefill workers might use EP to distribute experts for
efficient prompt processing, while decode workers can use different expert
distribution strategies optimized for autoregressive generation.

### Sequence Parallelism (SP)

**Sequence Parallelism** splits the sequence dimension (input length) across
multiple devices, extending tensor parallelism to non-tensor-parallel regions.

**How It Works:**

- Partition input sequence across GPUs along sequence dimension
- Applied to LayerNorm, Dropout, and other element-wise operations
- Combines with tensor parallelism for memory efficiency
- Reduces memory footprint of activations

**Example:**

```text
Sequence [Token 1-1024] → [GPU 1: Tokens 1-256]   → Process → Gather
                        → [GPU 2: Tokens 257-512]  → Process →
                        → [GPU 3: Tokens 513-768]  → Process →
                        → [GPU 4: Tokens 769-1024] → Process →
```

**Characteristics:**

- **Granularity**: Sequence-length parallelism
- **Communication**: Scatter/gather operations
- **Memory**: Activations split along sequence dimension
- **Use Case**: Long-context scenarios (32K+ tokens)

**Benefits:**

- Reduces activation memory for long sequences
- Enables processing longer contexts
- Complements tensor parallelism
- Particularly effective for LayerNorm and Dropout

**Challenges:**

- Requires sequence length divisible by number of GPUs
- Additional communication for scatter/gather
- Limited applicability (not all operations support SP)
- Complex interaction with attention mechanisms

**PD Disaggregation Context:**

SP is particularly relevant for prefill workers handling long context
windows. When processing 32K-token prompts, SP can distribute the sequence
across multiple GPUs to reduce per-GPU memory requirements. Less commonly
used in decode workers due to short sequence lengths (1 token at a time).

### Zero Redundancy Parallelism (ZP)

**Zero Redundancy Parallelism** (ZeRO) eliminates memory redundancy in data
parallelism by partitioning optimizer states, gradients, and model parameters
across devices.

**How It Works:**

- ZeRO Stage 1: Partition optimizer states only
- ZeRO Stage 2: Partition optimizer states + gradients
- ZeRO Stage 3: Partition optimizer states + gradients + parameters
- Gather required parameters just-in-time during computation

**Example (ZeRO Stage 3):**

```text
Model Parameters distributed:
[GPU 1: Params 1-25%] → Broadcast when needed → Compute
[GPU 2: Params 26-50%] → Broadcast when needed → Compute
[GPU 3: Params 51-75%] → Broadcast when needed → Compute
[GPU 4: Params 76-100%] → Broadcast when needed → Compute
```

**Characteristics:**

- **Granularity**: Parameter partitioning across data parallel ranks
- **Communication**: All-gather during forward/backward passes
- **Memory**: Linear scaling with number of devices
- **Use Case**: Training large models (less common in inference)

**Benefits:**

- Dramatic memory reduction (up to Nx with N GPUs)
- Enables training models that wouldn't fit otherwise
- Maintains data parallelism semantics
- Compatible with other parallelism strategies

**Challenges:**

- Increased communication overhead
- More complex implementation
- Additional latency from all-gather operations
- Primarily designed for training workloads

**PD Disaggregation Context:**

While ZeRO is primarily a training optimization, ZeRO-Inference techniques
can be adapted for disaggregated serving. For example, in decode workers
handling many concurrent sequences, ZeRO-style parameter partitioning can
reduce memory footprint when combined with efficient parameter gathering.

### Combining Parallelism Strategies

Real-world deployments often combine multiple parallelism strategies:

#### Example 1: Large Model Serving

```text
- 8 Data Parallel replicas
  - Each replica uses TP=4 (Tensor Parallel across 4 GPUs)
  - Total: 32 GPUs
  - Configuration: DP=8, TP=4
```

#### Example 2: MoE Model with P/D Disaggregation

```text
Prefill Workers:
  - DP=2, TP=2, EP=4
  - 2 replicas, each with 2-way tensor parallel and 4-way expert parallel
  
Decode Workers:
  - DP=4, TP=2, EP=4
  - 4 replicas, different expert distribution strategy
```

#### Example 3: Long-Context Serving

```text
- DP=4, TP=2, SP=2, PP=2
- 4 data parallel replicas
- Each replica: 2-way tensor parallel, 2-way sequence parallel, 2-stage
  pipeline
- Total: 32 GPUs
```

**Selection Guidelines:**

- **TP**: When model doesn't fit on single GPU, use with fast interconnect
- **DP**: For throughput scaling with smaller models
- **PP**: For extremely deep models or heterogeneous clusters
- **EP**: Essential for MoE models with many experts
- **SP**: For long-context scenarios (>16K tokens)
- **ZP**: When training or fine-tuning large models

---

## Workload Solutions

This section covers specific workload orchestration solutions that enable
efficient PD disaggregation architectures in Kubernetes environments.

### LWS (LeaderWorkSet)

[`LWS (LeaderWorkSet)`](https://github.com/kubernetes-sigs/lws) is a
Kubernetes SIG project that provides a workload API for managing groups of
Pods with leader-follower relationships. For P/D disaggregation, LWS can be
used with StatefulSet and Pod resources to orchestrate disaggregated
inference workloads.

**Key Features for P/D Disaggregation:**

- **Dual LWS Architecture**: Use two separate LWS instances - one for prefill
  workers and another for decode workers
- **Leader-Follower Coordination**: Enable coordination between prefill and
  decode phases through leader selection
- **StatefulSet Integration**: Work alongside StatefulSets for persistent
  storage and networking requirements
- **Pod Group Management**: Manage groups of Pods as cohesive units for
  scaling and lifecycle management

**Architecture Pattern:**

```text
Prefill LWS + StatefulSet + Pods  →  KV Cache  →  Decode LWS + StatefulSet + Pods
```

This approach enables independent scaling and resource management for each
phase while maintaining coordination through the LWS leader-follower pattern.

### SGLang RBG

[`SGLang RBG`](https://github.com/sgl-project/rbg) is a Kubernetes API
(`RoleBasedGroup`) for orchestrating multi-role AI inference workloads (for
example, `processor` / `prefill` / `decode`) as one logical unit.

**Key Features:**

- **Role-Based Workload Model**: Manage distributed inference services as
  coordinated role groups instead of isolated Deployments/StatefulSets
- **Multiple Deployment Patterns**: Support `standalonePattern` and
  `leaderWorkerPattern` for single-node and multi-node topologies
- **Role-Level Lifecycle Control**: Provide rollout strategy controls
  (including `InPlaceIfPossible` and partitioned rolling updates)
- **Scaling Adapter Integration**: Expose role-level scaling endpoints for HPA,
  KEDA, and Planner-driven autoscaling
- **Coordination/Gang Scheduling**: Support coordinated policies and optional
  group-level gang scheduling behavior

**Integration with P/D Disaggregation:**

RBG enhances P/D disaggregation by providing:

- Native multi-role orchestration for `prefill` and `decode`
- Independent scaling controls at role granularity
- Coordinated rollout/update semantics across disaggregated components

**Recent Upstream Status (as of 2026-04-15):**

- **Merged**:
  [sgl-project/rbg#255](https://github.com/sgl-project/rbg/pull/255) (2026-04-03)
  adds Dynamo integration examples under
  `examples/inference/ecosystem/dynamo/`:
  `agg.yaml`, `agg-multi-nodes.yaml`, `pd-disagg.yaml`,
  `pd-disagg-multi-nodes.yaml`, plus dependency manifests (`etcd.yaml`,
  `nats.yaml`)
- **In Progress**:
  [ai-dynamo/dynamo#5457](https://github.com/ai-dynamo/dynamo/pull/5457)
  (open) adds a dedicated RBG integration guide in Dynamo docs

### AIBrix StormService

[`AIBrix StormService`](https://github.com/vllm-project/aibrix/blob/fd8ddd8062602313c5f7b3b7ecbda20e845da647/docs/source/designs/aibrix-stormservice.rst)
is a specialized component designed to manage and orchestrate the lifecycle
of inference containers in Prefill/Decode disaggregated architectures.

**Key Capabilities:**

- **P/D Lifecycle Management**: Specialized orchestration for disaggregated
  prefill and decode container lifecycles
- **Multi-Mode Support**: Manages various deployment modes including:
  - Prefill/Decode disaggregation
  - Tensor Parallelism (TP)
  - Pipeline Parallelism (PP)
  - Single GPU model deployments
- **Container Orchestration**: Provides fine-grained control over inference
  container deployment and scaling
- **Resource Coordination**: Ensures proper resource allocation and
  coordination between disaggregated components

**StormService Architecture:**

StormService acts as a specialized controller that:

1. Manages the deployment of prefill and decode containers
2. Coordinates resource allocation across disaggregated components
3. Handles lifecycle events (scaling, updates, failures)
4. Optimizes resource utilization across different parallelism modes

This enables enterprise-grade P/D disaggregation with robust lifecycle
management and multi-tenancy support.

### Volcano Kthena

[`Volcano Kthena`](https://github.com/volcano-sh/kthena) is a
Kubernetes-native LLM inference platform that provides comprehensive
infrastructure for deploying and managing Large Language Models in production
environments. As part of the Volcano ecosystem, Kthena brings enterprise-grade
capabilities to LLM inference workloads. **Latest release: v1.0.0** strengthens
production P/D disaggregation with coordinated role-level autoscaling,
session-aware routing, and safer rolling updates.

**Key Capabilities:**

- **Kubernetes-Native Architecture**: Deep integration with Kubernetes for
  seamless workload orchestration and resource management
- **Production-Ready Inference**: Enterprise-grade platform for deploying and
  managing LLM inference at scale
- **Volcano Integration**: Leverages Volcano's advanced scheduling
  capabilities for optimal resource allocation
- **Workload Orchestration**: Comprehensive lifecycle management for inference
  workloads including scaling and failure handling

**P/D Disaggregation Features:**

- **LeaderWorkerSet Support**: Native integration with LeaderWorkerSet (LWS)
  API enables sophisticated management of distributed inference workloads with
  leader-worker topologies, simplifying P/D disaggregation deployments
- **Network Topology-Aware Scheduling**: Fine-grained, role-level control over
  gang scheduling and network topology awareness using Volcano's
  `subGroupPolicy` feature. This minimizes inter-role communication latency
  (critical for P/D separation) by co-locating prefill and decode instances on
  network-proximal nodes (same switch/rack). Requires Volcano v1.14+
- **Role-Level Gang Scheduling**: Ensures all pods belonging to a specific
  role (e.g., prefill-0) are scheduled together as an atomic unit, preventing
  partial deployments that could break distributed inference workloads
- **ModelServing Revision Control**: Native version control system with
  partition-based updates for canary deployments and rollback capabilities
- **Router Observability**: Comprehensive observability framework with debug
  port (default 15000), detailed metrics for monitoring latency/throughput,
  and E2E test suite for production reliability
- **Coordinated P/D Autoscaling**: `AutoscalingPolicy.spec.disaggregatedTarget`
  lets prefill and decode roles scale from separate metrics while optional
  ratio constraints keep the deployment balanced
- **Session Boost**: Prioritizes follow-up requests from recent sessions to
  improve the chance of reusing warm KV cache

**Integration with P/D Disaggregation:**

Kthena provides infrastructure support for P/D disaggregation through:

- Native Kubernetes workload management for disaggregated architectures
- Coordinated scheduling of prefill and decode components with topology
  awareness
- Resource optimization across disaggregated inference phases
- Integration with Volcano's batch scheduling and `subGroupPolicy` for
  efficient, topology-aware workload placement
- LeaderWorkerSet integration for managing complex leader-worker relationships
  in distributed inference

**Production Advantages:**

With v1.0.0, Kthena is particularly well-suited for organizations building
production LLM inference platforms with P/D disaggregation requirements:

- Network topology awareness significantly reduces communication overhead
  between prefill and decode instances
- Role-level gang scheduling ensures atomic deployment of distributed workloads
- Comprehensive observability enables production monitoring and debugging
- Native revision control supports safe canary deployments and rollbacks

The v1.0.0 autoscaling API is not backward compatible:
`AutoscalingPolicyBinding` was removed. Existing targets must move into
`AutoscalingPolicy.spec.homogeneousTarget`, `heterogeneousTarget`, or
`disaggregatedTarget` before upgrading.

### llm-d

[`llm-d`](https://github.com/llm-d/llm-d) is a production-ready LLM inference
platform that implements Prefill-Decode disaggregation using a dual
LeaderWorkSet (LWS) architecture. As a reference implementation for P/D
disaggregation on Kubernetes, llm-d demonstrates best practices for
orchestrating disaggregated inference workloads.

[llm-d v1.1.0](https://github.com/llm-d/llm-d/releases/tag/v1.1.0) adds support for the upstream
`vllm.Inference` and SGLang gRPC protocols in the endpoint picker, P/D sidecar and coordinator.
The sidecar holds a streaming response until it knows the prefill outcome. This is a request-handling
change, not evidence that in-flight requests survive replica loss or that a given accelerator plugin is compatible.

**Key Architecture:**

- **Dual LWS Design**: Uses two separate LeaderWorkSet instances:
  - One LWS for prefill workers
  - One LWS for decode workers
- **KV Cache Transfer**: Implements efficient KV cache transfer between
  prefill and decode phases
- **LMCache Integration**: Supports LMCache for KV cache offloading and
  management
- **Routing Sidecar**: Includes
  [`llm-d routing sidecar`](https://github.com/llm-d/llm-d-routing-sidecar)
  for intelligent request routing and cache optimization

**P/D Disaggregation Implementation:**

llm-d's two-LWS architecture enables:

- Independent scaling of prefill and decode workloads
- Optimized resource allocation for each phase
- Reduced TTFT through dedicated prefill workers
- Improved decode throughput with isolated decode workers
- Efficient KV cache management across disaggregated components

**Architecture Pattern:**

```text
Client → Routing Sidecar → Prefill LWS → KV Cache (LMCache) → Decode LWS → Response
```

This architecture demonstrates a production-grade implementation of P/D
disaggregation that balances performance, scalability, and operational
simplicity.

---

## Project Support Status

### vLLM and SGLang engines

The December engine releases change P/D behavior below the Kubernetes workload layer. The
following notes come from the [vLLM v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
and [SGLang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) release notes;
neither has been tested in this repository.

- **vLLM v0.35.0:** prefill instances can use `prefill_context_kv_only`. NIXL can pull KV from
  pipeline-parallel prefill stages, and the Mooncake path detects lost prefill workers.
  `FaultToleranceConfig.request_failure_policy="recompute"` can recompute unfinished requests after
  engine recovery. Validate that policy with your router and connector before using it as evidence for
  [replica churn](https://github.com/pacoxu/AI-Infra/issues/437).
- **SGLang v1.0.0:** [`sgl-router` 0.1.0](https://github.com/sgl-project/sglang/tree/v1.0.0/sgl-router)
  distributes requests across P/D workers and replaces SGLang Model Gateway. Some gateway features
  are not available yet. PD multiplexing and `--enable-pdmux` are removed. Mooncake TENT is opt-in,
  and DSpark/DFLASH prefill and decode workers must publish matching `spec_kv_layout` values.
  Startup now fails if Mooncake rejects KV buffer registration.

Platform templates that set SGLang flags directly must remove options deprecated in 0.5 before
upgrading. For example, replace `--dp-size <N> --enable-dp-attention` with `--attn-dp-size <N>`.

### NVIDIA Dynamo

[`Dynamo`](https://github.com/ai-dynamo/dynamo) is NVIDIA's high-performance
LLM inference engine that provides enterprise-grade serving capabilities with
comprehensive support for Prefill-Decode disaggregation.

**P/D Disaggregation Support:**

- **Supported**: Dynamo has implemented P/D disaggregation for enhanced
  performance and resource efficiency
- **Multi-Node Architecture**: In Kubernetes deployments, Dynamo supports
  leader-worker based topologies, and the community has added RoleBasedGroup
  examples for Dynamo runtime orchestration
- **Design Documentation**:
  [Disaggregation Serving](https://github.com/ai-dynamo/dynamo/blob/main/docs/design_docs/disagg_serving.md)
  \- Detailed design for separating prefill and decode phases
- **Feature Comparison**:
  [Feature Support Comparison](https://github.com/ai-dynamo/dynamo/blob/6deeecb1d6a9f4eb1770b4272bfa85a4b6226e0a/deploy/helm/README.md#feature-support-comparison)
  \- Shows disaggregation capabilities alongside other features

**Key Implementations:**

- Support for disaggregated prefill and decode serving
  [#998](https://github.com/ai-dynamo/dynamo/pull/998)
- Enhanced disaggregation features
  [#1511](https://github.com/ai-dynamo/dynamo/pull/1511)
- Ongoing unification efforts
  [#1728](https://github.com/ai-dynamo/dynamo/issues/1728)
- RoleBasedGroup integration guide (open)
  [#5457](https://github.com/ai-dynamo/dynamo/pull/5457)
- RoleBasedGroup Dynamo examples merged in companion project
  [sgl-project/rbg#255](https://github.com/sgl-project/rbg/pull/255)

**Architecture:**

Dynamo's disaggregation implementation enables:

- Independent scaling of prefill and decode workloads
- Optimized resource utilization across GPU clusters
- Coordinated workload management using LWS in multi-node scenarios
- Enterprise-ready deployment with Kubernetes integration

### vLLM production stack

- vLLM community is exploring deeper native integration in
  [production-stack PR #340](https://github.com/vllm-project/production-stack/pull/340).

### AIBrix

- P/D disaggregation shipped in
  [AIBrix v0.4.0](https://github.com/vllm-project/aibrix/releases/tag/v0.4.0)
  (2025-08-05) with the StormService and RoleSet CRDs plus gateway P/D
  routing. The earlier tracking issues
  ([#1223](https://github.com/vllm-project/aibrix/issues/1223),
  [#958](https://github.com/vllm-project/aibrix/issues/958)) are closed.
- [AIBrix v0.8.0](https://github.com/vllm-project/aibrix/releases/tag/v0.8.0)
  (2026-10-13) adds the Conductor prefill/decode score policy for the PD
  router, TensorRT-LLM generation-first P/D routing, and more P/D failure
  handling.
- Docs:
  [P/D disaggregation routing](https://github.com/vllm-project/aibrix/blob/main/docs/source/features/gateway-routing/pd-disaggregation.rst).

### KServe

[`KServe`](https://github.com/kserve/kserve) is a CNCF Incubating project that
provides a Kubernetes-native platform for deploying and serving machine
learning models at scale. KServe supports LLM inference and P/D disaggregation
through its LLMInferenceService CRD and integration with llm-d.

**Current Capabilities:**

- **LMCache Integration**: LMCache-based KV cache offloading for improved
  TTFT and throughput
- **Chunked Prefill**: Support for chunked prefill to optimize memory usage
  and reduce latency spikes
- **LLMInferenceService CRD**: Custom Resource Definition for unified LLM
  inference service management with native vLLM and LMCache support

**P/D Disaggregation with llm-d:**

KServe achieves production-grade P/D disaggregation through its integration
with [`llm-d`](https://github.com/llm-d/llm-d):

- **Dual LWS architecture**: llm-d builds on KServe's InferenceService to
  deploy separate LeaderWorkerSets for prefill and decode workers
- **KV cache transfer**: LMCache handles efficient KV cache movement between
  prefill and decode phases
- **Routing sidecar**: Intelligent cache-aware request routing to prefill or
  decode workers
- **Native Kubernetes operations**: Canary deployments, scale-to-zero, and
  traffic splitting via KServe's existing capabilities

See
[Best of Both Worlds: Cloud-Native AI Inference at Scale using KServe and llm-d](https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d)
for the complete joint architecture walkthrough.

**Architecture:**

```text
Client → KServe InferenceService / Gateway
              ↓
    Routing Sidecar (cache-aware)
     ↙                   ↘
Prefill LWS          Decode LWS
(KV build)  →→→→  (KV reuse via LMCache)
```

**Unified LLM Inference Service API:**

- Declarative configuration for P/D disaggregation
- Automatic orchestration of prefill and decode services
- Built-in KV cache management and transfer
- Integration with KServe's inference graph for complex serving patterns

### LMCache

LMCache is an LLM serving engine extension to reduce TTFT and increase
throughput, especially under long-context scenarios.

- LMCache is supported in the vLLM production stack, llm-d, and KServe.
- Stable support for non-prefix KV caches.

---

## Scaling P/D Workloads

Scaling disaggregated Prefill/Decode workloads presents unique challenges that
differ from traditional monolithic inference deployments. This section explores
the limitations of standard autoscaling approaches and introduces tools for
optimizing P/D configurations.

### Challenges with Traditional Autoscaling

Traditional Kubernetes autoscaling mechanisms like Horizontal Pod Autoscaler
(HPA) and Knative Pod Autoscaler (KPA) face significant limitations when
applied to P/D disaggregated workloads:

**Key Challenges:**

- **Independent Phase Characteristics**: Prefill and decode phases have
  distinct resource utilization patterns and performance characteristics.
  Standard autoscalers cannot independently optimize each phase based on their
  unique metrics (TTFT for prefill, TPOT for decode).

- **Complex Configuration Space**: Disaggregated deployments require decisions
  about:
  - Number of prefill workers vs. decode workers
  - Parallelism strategy for each phase (tensor parallel, pipeline parallel)
  - Batch sizes optimized for each phase
  - GPU allocation across phases

- **Interdependent Scaling**: Prefill and decode components must scale
  coordinately to maintain optimal throughput and latency. Scaling one without
  considering the other can create bottlenecks or waste resources.

- **SLA Awareness**: Traditional autoscalers don't understand LLM-specific SLA
  targets like TTFT (Time to First Token) and TPOT (Time per Output Token),
  which are critical for user experience in disaggregated serving.

- **Resource Heterogeneity**: P/D workloads often benefit from heterogeneous
  GPU allocations (e.g., more GPUs for decode than prefill), which standard
  autoscalers don't optimize for.

**Why HPA/KPA Fall Short:**

- **Reactive Rather Than Predictive**: They react to current metrics rather
  than proactively optimizing for workload characteristics
- **No Configuration Optimization**: They scale replica counts but don't
  optimize the underlying configuration (parallelism, batch sizes, etc.)
- **Single-Metric Focus**: They typically scale based on CPU/GPU utilization or
  request rate, ignoring the complex interplay of TTFT, TPOT, and throughput

### Configuration Optimization with AIConfigurator

[`AIConfigurator`](https://github.com/ai-dynamo/aiconfigurator) by NVIDIA
addresses these challenges through offline optimization of disaggregated
deployment configurations. It helps determine optimal configurations before
deployment rather than relying on reactive autoscaling.

**How AIConfigurator Works:**

AIConfigurator searches the configuration space for disaggregated serving
deployments by:

1. **Modeling LLM Inference Performance**: Uses collected data for target
   hardware to estimate execution time for different configurations
2. **Configuration Space Search**: Evaluates thousands of combinations of:
   - Number of prefill and decode workers
   - Parallelism strategies (TP, PP, DP)
   - Batch sizes for each phase
   - GPU allocation patterns
3. **SLA-Constrained Optimization**: Finds configurations that maximize
   throughput while meeting TTFT and TPOT targets
4. **Pareto Frontier Analysis**: Identifies trade-offs between throughput,
   latency, and resource utilization

**Key Features:**

- **xPyD Configuration Planning**: Determines optimal replica configurations
  where each replica consists of x prefill workers and y decode workers
- **Hardware-Specific Optimization**: Supports various GPU types (H100, H200,
  B200, etc.) with collected performance data
- **Quantization Support**: Evaluates different quantization strategies (FP16,
  FP8, INT4, etc.) per component
- **Deployment File Generation**: Generates ready-to-use configuration files
  for Dynamo deployments

**Example Usage:**

```bash
# Find optimal configuration for Qwen3-32B on 32 H200 GPUs
# with SLA targets: TTFT ≤ 300ms, TPOT ≤ 10ms
aiconfigurator cli default \
  --model QWEN3_32B \
  --total_gpus 32 \
  --system h200_sxm \
  --isl 4000 \
  --osl 500 \
  --ttft 300 \
  --tpot 10
```

**Benefits for P/D Workloads:**

- **Informed Scaling Decisions**: Provides data-driven insights on how to scale
  prefill vs. decode components
- **Configuration Templates**: Generates optimal starting configurations that
  can be used as baselines for autoscaling policies
- **Performance Prediction**: Estimates throughput and latency before
  deployment, reducing trial-and-error
- **Resource Efficiency**: Identifies configurations that maximize GPU
  utilization while meeting SLA targets

**Integration with Autoscaling:**

While AIConfigurator is an offline tool, its outputs can inform autoscaling
strategies:

- Use AIConfigurator to establish baseline configurations for different load
  levels
- Configure autoscalers to transition between AIConfigurator-optimized
  configurations based on workload patterns
- Leverage AIConfigurator's insights to set appropriate scaling thresholds and
  replica ratios between prefill and decode workers

This approach combines the predictive optimization of AIConfigurator with the
reactive capabilities of Kubernetes autoscaling for more effective P/D workload
management.

### SLA-Based Scheduling in Kubernetes

Kubernetes is introducing native SLA-based scheduling capabilities through
[KEP-5471: Extended Toleration Operators for Threshold-Based
Placement](https://github.com/kubernetes/enhancements/pull/5473). This
enhancement enables pods to express SLA requirements using numeric comparisons
in tolerations, providing a Kubernetes-native mechanism for SLA-aware
scheduling.

**Key Capabilities:**

- **Numeric Comparison Operators**: Extends tolerations to support `Lt`
  (less than) and `Gt` (greater than) operators for matching node taints with
  numeric values
- **SLA Threshold-Based Placement**: Allows pods to specify minimum SLA
  requirements (e.g., "only schedule on nodes with SLA > 95%")
- **Eviction Support**: Combines with `NoExecute` taint effect to automatically
  evict pods when node SLA drops below threshold
- **Feature Gate**: `TaintTolerationComparisonOperators` (alpha in Kubernetes
  v1.35)

**Relevance to P/D Workloads:**

For disaggregated P/D deployments, SLA-based scheduling provides fine-grained
control over workload placement:

- **Prefill Phase**: Can require high-SLA nodes to minimize TTFT and ensure
  consistent latency for initial token generation
- **Decode Phase**: May tolerate lower-SLA nodes for cost optimization while
  maintaining acceptable TPOT
- **Heterogeneous Clusters**: Enables mixing on-demand (high-SLA) and spot
  (low-SLA) nodes with automatic workload steering based on reliability
  requirements

**Example Usage for P/D Workloads:**

```yaml
# High-SLA on-demand node with 95% SLA taint
apiVersion: v1
kind: Node
metadata:
  name: ondemand-gpu-node-1
spec:
  taints:
  - key: node.kubernetes.io/sla
    value: "950"  # 95.0% SLA
    effect: NoExecute
---
# Prefill pod requires SLA > 95% with eviction support
apiVersion: v1
kind: Pod
metadata:
  name: prefill-worker
spec:
  tolerations:
  - key: node.kubernetes.io/sla
    operator: Gt
    value: "950"
    effect: NoExecute
    tolerationSeconds: 30  # Grace period before eviction
  containers:
  - name: prefill
    image: inference-engine:latest
    args: ["--mode=prefill"]
---
# Decode pod tolerates lower SLA for cost savings
apiVersion: v1
kind: Pod
metadata:
  name: decode-worker
spec:
  tolerations:
  - key: node.kubernetes.io/sla
    operator: Gt
    value: "800"  # 80% SLA acceptable
    effect: NoExecute
    tolerationSeconds: 60
  containers:
  - name: decode
    image: inference-engine:latest
    args: ["--mode=decode"]
```

**Integration with AIConfigurator:**

SLA-based scheduling complements AIConfigurator by providing runtime placement
control:

1. **Offline Planning**: AIConfigurator determines optimal xPyD configurations
   and resource allocations for different SLA tiers
2. **Runtime Enforcement**: SLA-based tolerations ensure workloads are placed
   on nodes meeting their reliability requirements
3. **Dynamic Adaptation**: Taints with `NoExecute` effect trigger automatic
   pod eviction when node SLA degrades, enabling graceful failover
4. **Cost Optimization**: Combine AIConfigurator's throughput optimization with
   SLA-based placement to balance performance and infrastructure costs

This combination enables production-grade P/D deployments with predictable
performance, automatic failure handling, and efficient resource utilization
across heterogeneous GPU clusters.

---

## References

- [KCD Hangzhou 2026: zero-downtime P/D upgrade and llm-d on MUSA (Chinese)](./kcd-hangzhou-2026-serving-zh.md)
- <https://github.com/kubernetes-sigs/lws>
- <https://github.com/llm-d/llm-d>
- <https://github.com/llm-d/llm-d-routing-sidecar>
- <https://github.com/sgl-project/rbg>
- <https://github.com/sgl-project/rbg/pull/255>
- <https://github.com/sgl-project/rbg/tree/main/examples/inference/ecosystem/dynamo>
- <https://github.com/volcano-sh/kthena>
- <https://github.com/ai-dynamo/dynamo>
- <https://github.com/ai-dynamo/dynamo/pull/5457>
- <https://github.com/ai-dynamo/aiconfigurator>
- <https://github.com/kubernetes/enhancements/pull/5473> - KEP-5471:
  Extended Toleration Operators for Threshold-Based Placement (SLA-based
  scheduling)
- <https://github.com/vllm-project/vllm>
- <https://github.com/vllm-project/production-stack>
- <https://github.com/vllm-project/aibrix>
- <https://github.com/kserve/kserve>
- <https://kserve.github.io/website/blog/cloud-native-ai-inference-kserve-llm-d>
  \- Best of Both Worlds: Cloud-Native AI Inference at Scale using KServe and
  llm-d
- <https://github.com/LMCache/lmcache>
- DistServe (OSDI'24): <https://www.usenix.org/system/files/osdi24-zhong-yinmin.pdf>

**Some were generated by ChatGPT. So please be careful before you use them.
These are personal learning notes.**
