---
status: Active
maintainer: pacoxu
last_updated: 2026-12-14
tags: ai-agents, agentic-workflow, kubernetes, mcp, agent-platforms
canonical_path: agent-infra/README.md
---

# AI Agent Platforms and Frameworks

This document provides a comprehensive overview of AI Agent platforms,
frameworks, and infrastructure projects in the cloud-native ecosystem. AI
Agents are autonomous software systems that can perceive their environment,
make decisions, and take actions to achieve specific goals, often using Large
Language Models (LLMs) as their core reasoning engine.

## Table of Contents

- [Overview](#overview)
  - [2026: Agents Become Infrastructure](#2026-agents-become-infrastructure)
- [Production Agent Infra: 9 Layers + 4 Cross-Cutting Capabilities](#production-agent-infra-9-layers--4-cross-cutting-capabilities)
- [Native AI Agent Kits](#native-ai-agent-kits)
- [Kubernetes-Native Agent Platforms](#kubernetes-native-agent-platforms)
- [Agent Infra Ecosystem Snapshot (2026)](#agent-infra-ecosystem-snapshot-2026)
- [Agent Development Frameworks](#agent-development-frameworks)
- [Agent Sandbox Infrastructure](#agent-sandbox-infrastructure)
- [Sandbox control planes (2026-10)](./sandbox-control-planes-zh.md)
- [Sandbox landscape (2026-11)](./sandbox-landscape-2026-11-zh.md)
- [KCD Hangzhou 2026 Agent Infra notes](./kcd-hangzhou-2026-agent-infra-zh.md)
- [Kubernetes v1.38 Agent primitives (2026-12)](./kubernetes-v1.38-agent-primitives-zh.md)
- [Agent Infrastructure Components](#agent-infrastructure-components)
- [CNCF and Ecosystem Initiatives](#cncf-and-ecosystem-initiatives)
- [Learning Topics](#learning-topics)
- [RoadMap](#roadmap)
- [References](#references)

## Overview

AI Agents represent the next evolution in AI infrastructure, moving beyond
simple model inference to autonomous systems that can:

- Execute complex multi-step workflows
- Use tools and APIs to interact with external systems
- Maintain memory and context across conversations
- Make decisions based on goals and constraints
- Learn and adapt from feedback

### 2026: Agents Become Infrastructure

2025 is usually called the first year of agents: coding agents such as Codex
CLI and Claude Code arrived, and MCP spread. In 2026 agents moved from
developer tools to production workloads that platforms must host:

- **2026-01-29**: [OpenClaw](https://openclaw.ai/blog/introducing-openclaw)
  launched. Its announcement reports more than 100,000 GitHub stars and
  2 million visitors in a single week.
- **2026-04-22**: Google reported that 75% of its new code is AI-generated and
  approved by engineers, up from 50% the previous autumn
  ([Cloud Next 2026](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/)).
- **2026-10-28**: [GitHub Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
  reported that more than 40% of pull requests in September 2026 started from
  an agent's first draft, up from 17% in March.
- **2026-08 to 2026-11**: agent-sandbox v1.0.0; Agent Substrate, gVisor, and
  OpenShell joined the CNCF Sandbox; KubeVirt graduated. KubeCon North America
  added an AI inference and agentic track with 45 of 174 main sessions.
- **2026-12-16 (planned)**: Kubernetes v1.38 adds agent-oriented primitives,
  including Dynamic Containers, isolated Pod networking, and per-Pod PID limits.

Chinese deep dive with a gate quick-reference checked against
`v1.38.0-rc.1`:
[Kubernetes v1.38 与 Agent](./kubernetes-v1.38-agent-primitives-zh.md).

### Four-Stage Evolution of AI Agents

According to **Professor Yang Qiang** (Hong Kong University of Science and
Technology), AI Agents (智能体) are expected to evolve through four distinct
stages in 2026 and beyond:

1. **Stage 1: Human-Defined Goals and Planning**
   - Both objectives and execution plans are defined by humans
   - Agents follow predetermined workflows
   - Current most common implementation stage

2. **Stage 2: AI-Assisted Planning**
   - Goals are defined by humans
   - Planning and execution strategies are assisted by AI
   - AI helps optimize workflows but humans maintain control

3. **Stage 3: AI-Learned Planning from Process Data**
   - AI observes human workflows and process data
   - Automatically learns and generates planning strategies
   - Reduces human intervention in routine tasks

4. **Stage 4: Fully Autonomous Agents**
   - Ultimate stage: Both goals and planning are defined internally by LLMs
   - Agents operate with true autonomy
   - Self-directed decision-making and execution

**Current State**: Most AI Agents today operate at Stages 1 and 2.

**Economic Value Insight**: According to industry observations, the bottleneck
for agents creating real economic value is not in the model capabilities
themselves, but in:

- **Environment**: Deploying models into diverse enterprise environments
- **Education**: Training organizations to effectively use agent systems

Even without further model improvements, significant economic benefits can be
realized by deploying existing models across various enterprise scenarios. The
focus should be on integration, deployment infrastructure, and organizational
readiness.

Reference: [Agent Evolution Theory - WeChat Article](https://mp.weixin.qq.com/s/NUx4n5j0ftxzZ0Sz29RjOQ)
(accessed 2026)

### Agent Landscape Categories

The AI Agent landscape includes:

1. **Native Agent Kits**: Cloud provider-specific platforms (e.g., VolcEngine)
2. **Kubernetes-Native Solutions**: Projects designed for K8s environments
   (e.g., KAgent, AgentCube)
3. **Development Frameworks**: Libraries and SDKs for building agents
   (e.g., AgentScope, LangChain)
4. **Infrastructure Components**: Sandboxes, gateways, MCP servers

## Production Agent Infra: 9 Layers + 4 Cross-Cutting Capabilities

For a production-oriented architecture view, see
[AI Infra 全景图：Agent Framework、调度、编排、沙箱、记忆管理、Tracing 分层拆解](./ai-agent-infra-9-layers-zh.md).

This companion document maps the runtime path from **L0 基础资源层** to
**L8 可观测与运营层**, and explains how **security governance**,
**CI/CD and release governance**, **FinOps**, and **developer experience**
cut across every layer. It is a useful complement to this index-style
ecosystem guide because it focuses on how production Agent systems are
assembled, debugged, evaluated, governed, and operated end to end.

## Native AI Agent Kits

### VolcEngine Native AI Agent Kit (ByteDance)

<a href="https://www.volcengine.com/">VolcEngine</a> provides a comprehensive
Native AI Agent Kit with the following architecture:

**Architecture Components:**

- **API Gateway (API网关)**: Entry point for traffic (流量接入)
- **AI Agent Core**: Central orchestration with three key capabilities:
  - 丰富的应用模版 (Rich application templates)
  - 极致弹性 按需付费 (Extreme elasticity, pay-as-you-go)
  - AI 应用全链路可观测 (Full-chain observability for AI applications)

**Core Capabilities (核心能力):**

1. **Extreme Elasticity (极致弹性)**:
   - Helps split-level vCPU elasticity
   - Meets agent resource demands
   - Scales from zero to thousands of instances

2. **MCP Support (支持 MCP)**:
   - Supports Model Context Protocol
   - Agents can use MCP to integrate with ecosystems
   - Connect to data sources and existing tools

3. **Memory Management (记忆管理)**:
   - Provides instant RAG functionality
   - Supports private domain knowledge
   - Long-term memory recall

4. **Full-chain Observability (全链路观测)**:
   - End-to-end agent monitoring
   - Tracks developer call chains, token consumption, and framework overhead
   - Transparent to developers without affecting business service performance

**Three-Layer Architecture:**

1. **模型 (Models)**:
   - 火山方舟模型 (Volcano Ark models)
   - 自建模型 (Self-built models)

2. **Tools**:
   - MCP Hub
   - OS Agent
   - Sandbox

3. **Memory**:
   - 知识平台 (Knowledge platform)
   - 长期记忆 (Long-term memory)

Reference: VolcEngine AI Agent Platform showcases the industry trend of
providing integrated agent infrastructure with elasticity, protocol support
(MCP), memory management, and comprehensive observability.

## Kubernetes-Native Agent Platforms

### KAgent

<a href="https://github.com/kagent-dev/kagent">`KAgent`</a>: **CNCF Sandbox
Project**

KAgent is a Kubernetes-native platform for building and deploying AI agents.
It provides a declarative approach to agent management using Kubernetes
Custom Resources.

**Key Features:**

- Kubernetes-native agent orchestration
- Declarative agent configuration
- Built-in agent lifecycle management
- Integration with Kubernetes RBAC and security policies

**Status**: CNCF Sandbox (accepted 2025-05-22).
[v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2) (2026-12-11)
restores gRPC serving for Python BYO agents and keeps request headers out of stored session state.

**1.x execution model**: agents are still declared as Kubernetes custom
resources (`Agent`, `Harness`), but the controller hands execution to
[Agent Substrate](#agent-substrate), which owns suspend, resume, and
snapshots. kagent 1.x therefore spans both the CRD-managed and the
own-scheduler sandbox routes. It speaks A2A, MCP, and gRPC.

**Use Cases:**

- Multi-tenant agent deployment
- Enterprise agent orchestration
- Cloud-native agent workflows

### Volcano AgentCube

<a href="https://github.com/volcano-sh/agentcube">`AgentCube`</a>

AgentCube is a Volcano community project for stateful agent sessions and code
interpreter workloads on Kubernetes. Its first official release, v0.1.0, was
published on 2026-04-17. It focuses on session routing and sandbox lifecycle,
not on batch scheduling itself.

**Key Features:**

- `AgentRuntime` for conversational agents and `CodeInterpreter` for bounded
  code execution
- Session-affine Router and Workload Manager for sandbox lifecycle and garbage
  collection
- Warm-pool claims for `CodeInterpreter`, using upstream Agent Sandbox
  `SandboxTemplate` and `SandboxClaim`
- PicoD runtime daemon with code/file APIs and short-lived Router-issued JWTs
- Redis / Valkey session state, Python SDK, LangChain integration, and Dify
  plugin

**Status**: v0.1.0 is the first official release; APIs are still evolving.
Volcano's CNCF status applies to the parent project and should not be read as
an independent maturity assessment of AgentCube.

See the
[Kubernetes v1.38 Agent execution environment briefing](../docs/blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)
for how AgentCube fits alongside Dynamic Containers and other sandbox models.

### Volcano Kthena

<a href="https://github.com/volcano-sh/kthena">`Kthena`</a>

Kthena is a Volcano ecosystem project for Kubernetes-native LLM inference
orchestration and management. While primarily focused on inference workloads,
Kthena provides advanced scheduling capabilities relevant to agentic systems
that require LLM backends.

**Key Features:**

- LeaderWorkerSet integration for distributed inference topologies
- Network topology-aware scheduling (Volcano v1.14+)
- Role-level gang scheduling for distributed workloads
- ModelServing lifecycle management with revision control
- Router observability and debugging capabilities

**Maintained by**: Volcano community (CNCF Graduated project)

### Kubernetes SIG Agent Sandbox

<a href="https://github.com/kubernetes-sigs/agent-sandbox">`agent-sandbox`</a>

Official Kubernetes SIG project providing secure sandbox environments for
running AI agents with strong isolation guarantees.

**Key Features:**

- Secure execution environments for agent code
- Strong isolation between agents and host systems
- Integration with Kubernetes security policies
- Support for code interpreters and tool execution

**Upgrade note:** [v1.0.14](https://github.com/kubernetes-sigs/agent-sandbox/releases/tag/v1.0.14)
(2026-12-10) routes controller-managed Services by Sandbox UID, not by name hash.
Clients must accept both requirements in `status.selector` rather than parsing a single
`key=value` pair. This changes routing, not the isolation boundary of the selected runtime.

See also: [Agent Sandbox Documentation](../docs/kubernetes/isolation.md#6-agent-sandbox)

### K8E

<a href="https://github.com/xiaods/k8e">`xiaods/k8e`</a>

K8E is a self-hosted agent sandbox distribution that packages a lightweight
Kubernetes cluster, a sandbox gateway, warm-pool management, and runtime
integration into a single binary. It spans several layers that are normally
assembled separately: the cluster distribution, agent-facing sandbox
operations, Kubernetes lifecycle management, network policy, and pluggable
isolation runtimes.

**Key Features:**

- Single-binary installation for a Kubernetes-based sandbox cluster
- Warm pools for low-latency session allocation
- gVisor, Kata Containers, and Firecracker runtime integration
- Per-session Cilium eBPF egress policy and resource governance
- CLI and E2B-compatible API surfaces for session, command, file, terminal,
  and snapshot operations
- Compatibility with `kubernetes-sigs/agent-sandbox`

**Status**: Active Apache-2.0 project. The integrated agent-sandbox surface is
evolving quickly; validate its security model, runtime compatibility, upgrade
path, and performance against your own production requirements.

**Use Cases:**

- Teams that want a self-contained Kubernetes sandbox appliance instead of
  assembling the cluster, gateway, warm pool, networking, and runtimes
  independently
- Private agent execution clusters with multiple isolation profiles
- Coding-agent or tool-execution services that need ephemeral workspaces,
  audited operations, and fast session claims

K8E should not be compared one-for-one with a single CRD controller or a
single isolation runtime. It is an integrated distribution that composes both
layers and can consume `kubernetes-sigs/agent-sandbox` APIs.

### Agent Substrate

<a href="https://github.com/agent-substrate/substrate">`agent-substrate/substrate`</a>:
**CNCF Sandbox Project**

Agent Substrate is a Kubernetes-based runtime and control plane for
agent-like workloads. Instead of keeping one Pod bound to one long-lived
session, it maps a larger set of stateful "actors" onto a smaller pool of
ready workers and keeps the Kubernetes control plane out of the hot path.

**Key Features:**

- Actor/worker multiplexing for higher density; actors run as child cgroups
  inside a worker Pod
- Suspend/resume with process memory snapshots; restore is reported under
  500 ms
- Real-time assignment and traffic routing to active workers
- One dedicated sandbox per running actor: gVisor by default, or a Kata +
  Cloud Hypervisor microVM, selected per `WorkerPool`; framework-agnostic OCI
  images
- `WorkerPool` and `SandboxConfig` are CRDs; actor state lives in
  Substrate's own control plane (`ate`) and PostgreSQL, not in Kubernetes
  objects

**Status**: v1.0.0 (2026-11-05). On 2026-11-05 Google announced the donation
of Agent Substrate, gVisor, and OpenRL to the CNCF at Sandbox level
([Google Open Source Blog](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)).
kagent 1.x and [Google AX](#google-ax) run on top of it.
[v1.1.0](https://github.com/agent-substrate/substrate/releases/tag/v1.1.0)
(2026-12-15 UTC) adds IPv6 actor networking, egress WebSocket support, RFC 8693
token exchange, HTTPS client-certificate injection, custom CA bundles, and
preview external volumes and snapshots. Breaking change: `WorkerPool`
NetworkPolicy egress now allows only `atenet-egress` and DNS.

**Use Cases:**

- Large fleets of mostly-idle coding or tool-using agents
- Stateful agent sessions that need sub-second reactivation
- Platforms that want Kubernetes primitives underneath but lower latency than
  Pod-per-session orchestration

See also: [CNCF: Why sandboxing your agent is not enough](https://www.cncf.io/blog/2026/07/07/why-sandboxing-your-agent-is-not-enough/)

### Google AX

<a href="https://github.com/google/ax">`google/ax`</a>

Google AX is an agent platform built on Agent Substrate. It is not a
Kubernetes CRD controller: `ax install` deploys `ax-server` plus PostgreSQL,
and `ax.io/v1alpha1` manifests are applied with the `ax` CLI.

**Key Features:**

- Four primitives: `Task`, `Workspace`, `Gateway`, and `Model`
- Each `Task` runs as a Substrate actor and inherits sub-second suspend and
  resume
- Requires Kubernetes 1.36+ with Agent Substrate installed

**Status**: v0.3.1 (2026-09-25); expect breaking changes before a stable
release. Not CNCF-hosted: Google's 2026-11 donation covered Agent Substrate,
gVisor, and OpenRL.

### Agent Infra Sandbox

<a href="https://github.com/agent-infra/sandbox">`agent-infra/sandbox`</a>

Community project providing sandbox infrastructure for AI agents with focus
on security and isolation.

**Key Features:**

- Lightweight sandbox runtime
- Multiple isolation backends
- Integration with agent frameworks
- Resource limiting and monitoring

### OpenKruise Agents

<a href="https://github.com/openkruise/agents">`openkruise/agents`</a>

OpenKruise subproject for running Agent Sandboxes on Kubernetes. It exposes
both Kubernetes CRDs (`agents.kruise.io`) and an E2B-compatible API, so
platform teams and agent authors can operate the same sandbox fleet.

**v0.6.0 (announced 2026-10-07)** turns the workload controller into a
workload layer with its own data plane. Since v0.3.0 the project merged 283
pull requests and added 27 contributors. The release delivers the network and
credential promises from the v0.3.0 roadmap:

- **L3/L4 + L7 access control**: `traffic-proxy` drops denied egress in-pod;
  the egress gateway and Egress Policy Enforcer inspect HTTP, apply MCP
  `tools/call` ACLs, and inject credentials from a Kubernetes Secret at the
  proxy. L7 cannot override an L4 deny. Enforcement covers gateway-routed
  traffic only.
- **`SandboxUpdateOps`**: `CheckpointRestore` preserves the rootfs writable
  layer and cannot change the business image (sidecar and non-image fields
  only). `stateFilter` includes `Paused` sandboxes, then returns them to
  pause when `spec.paused` is still true.
- **`PoolAutoscaler`**: rewrites `SandboxSet.spec.replicas` from an available
  capacity watermark and cron schedules. It does not collect business metrics.
- **Automatic pause and resume**: exec probes drive idle pause and scheduled
  wake; the ingress gateway wakes a paused sandbox on an authorized request.

CRDs grew from 6 to 12, adding `PoolAutoscaler`, `TrafficPolicy`,
`GlobalTrafficPolicy`, `SecurityProfile`, and `GlobalSecurityProfile` on top
of the existing sandbox, claim, checkpoint, and update types. Real-node probes
need OpenKruise (`kruise-daemon`) and the `KruiseIntegration` feature gate.

Chinese briefing:
[OpenKruise Agents v0.6.0](./sandbox-control-planes-zh.md).
Docs: <https://openkruise.io/kruiseagents>.

### ArgoCD Agent

<a href="https://github.com/argoproj-labs/argocd-agent">`argocd-agent`</a>

ArgoCD Agent provides agent-based deployment capabilities for GitOps workflows,
enabling secure and scalable application delivery across multiple clusters.

**Key Features:**

- Agent-based cluster registration
- Secure pull-based deployment model
- Multi-cluster GitOps management
- Integration with ArgoCD ecosystem
- Reduced control plane overhead

**Status**: ArgoProj Labs (experimental)

**Use Cases:**

- Multi-cluster GitOps deployments
- Edge cluster management
- Secure deployments in restricted environments
- Large-scale cluster fleet management

### Agent Infra Ecosystem Snapshot (2026)

Based on the "Agent Infra 生态图谱" conference summary (KCD Beijing / vLLM
community), the current sandbox/runtime ecosystem can be summarized as:

- **K8s standard layer — `kubernetes-sigs/agent-sandbox`**: SIG Apps official
  project with `Sandbox` CRD, `SandboxWarmPool`, and deep GKE integration.
- **Agent runtime substrate — `agent-substrate/substrate`**: Core runtime
  system for invocation-based agent wake-up, suspend/resume, and shared
  worker pools on Kubernetes. CNCF Sandbox since 2026-11; v1.1.0 on 2026-12-15.
- **`OpenSandbox`** (from Alibaba, now `opensandbox-group/OpenSandbox`): Four
  sandbox types (`Coding`, `GUI`, `Exec`, `RL`) plus a three-tier isolation
  design for heterogeneous agent workloads.
- **OpenKruise Agents (v0.6.0)**: `SandboxSet` warm pools plus an in-cluster
  data plane (`traffic-proxy`, `sandbox-gateway`, EPE). L3/L4 allowlists, L7
  and MCP tool policy, Secret-backed credential injection, `PoolAutoscaler`,
  and probe-driven pause/resume. E2B-compatible northbound API. See the
  [v0.6.0 briefing](./sandbox-control-planes-zh.md).
- **ByteDance `DeerFlow 2.0`**: Sub-agent orchestration with independent
  sandbox mode for fine-grained isolation and parallel scheduling.
- **Tencent Cloud Agent Runtime**: Optimized for production throughput with
  ~100 ms cold start and 100K-level concurrency claims.

These projects indicate a convergence path: **standardized CRD control plane +
durable actor/session runtime + pluggable sandbox runtime backends + warm pool
or snapshot-based latency control**.

#### Kubernetes v1.38 Agent Primitives (2026-12)

Kubernetes v1.38 is planned for 2026-12-16; the latest tag on 2026-12-14 is
[`v1.38.0-rc.1`](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1).
Rather than add a new agent API, upstream extends the Pod, node, and API server
so that frameworks such as agent-sandbox and Substrate get supported hooks.
Stages and defaults below come from the rc.1 feature-gate definitions:

| Platform problem | v1.38 primitive | Stage in rc.1 |
| --- | --- | --- |
| Cold start and warm-pool reuse | [KEP-5972](https://kep.k8s.io/5972) Dynamic Containers (`pods/dynamic`, `pods/allocated`); [KEP-6395](https://kep.k8s.io/6395) dynamic node-local ephemeral volumes | Alpha, off |
| Resource envelope for a reusable Pod | [KEP-2837](https://kep.k8s.io/2837) Pod-level resources; [KEP-5419](https://kep.k8s.io/5419) Pod-level in-place resize | GA |
| Untrusted code | [KEP-6313](https://kep.k8s.io/6313) `podNetwork: Isolated`; [KEP-6063](https://kep.k8s.io/6063) Pod `limits.pids`; [KEP-6061](https://kep.k8s.io/6061) OCI seccomp profiles; [KEP-5474](https://kep.k8s.io/5474) writable cgroups; [KEP-5714](https://kep.k8s.io/5714) `hostCgroupNamespace` | Alpha, off |
| Workload identity | [KEP-6283](https://kep.k8s.io/6283) `kubernetes.io/service-serving` signer; ML-DSA for Pod certificates, CSRs, and service account tokens | Alpha (KEP-6283); Beta (ML-DSA) |
| Guardrails for agents that call the API | [KEP-3104](https://kep.k8s.io/3104) kuberc credential plugin allowlist; [KEP-4006](https://kep.k8s.io/4006) `create` for WebSocket exec/attach; [KEP-5681](https://kep.k8s.io/5681) conditional authorization; [KEP-5793](https://kep.k8s.io/5793) manifest-based admission with `staticOrder` | GA; GA; Alpha; Beta |
| Control-plane churn | [KEP-3157](https://kep.k8s.io/3157) WatchList; [KEP-5866](https://kep.k8s.io/5866) sharded List/Watch; [KEP-5958](https://kep.k8s.io/5958) managedFields opt-out; [KEP-5825](https://kep.k8s.io/5825) CRI List streaming | GA; Beta; Alpha; Beta |

The direction matches the Maintainer Summit discussion
[Evolving Kubernetes for Agentic Workloads](https://github.com/cncf/maintainer-summit/discussions/126):
Kubernetes acts like a kernel for placement, resource envelopes, and security
boundaries, while frameworks handle high-frequency operations inside them.
Treat the Alpha features as test-cluster material. Several of them also need
container runtime support. Full Chinese write-up, gate table, and adoption
checklist, based on the
[DaoCloud v1.38 Agent article](https://github.com/DaoCloud-OpenSource/docs/blob/main/kubernetes/sig-release/v1.38/agent.md):
[Kubernetes v1.38 与 Agent](./kubernetes-v1.38-agent-primitives-zh.md).

#### Agent Sandbox Landscape Update (2026-11)

Checked against each repository on 2026-11-17. Versions move quickly, and
startup or restore figures are project-reported. Full Chinese comparison with
per-project notes:
[Agent 沙箱项目全景（2026-11）](./sandbox-landscape-2026-11-zh.md).

| Project | Layer | Relation to Kubernetes | Isolation boundary | Version (2026-11-17) |
| --- | --- | --- | --- | --- |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | Sandbox primitive | `Sandbox` = one stateful Pod; CRDs + controller | Whatever the RuntimeClass provides: gVisor, Kata (QEMU / Firecracker), urunc, AWS Nitro, and more | v1.0.11 |
| [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | Sandbox service | Kubernetes provider is its own `BatchSandbox` (default) or SIG agent-sandbox; Docker runtime also supported | RuntimeClass: gVisor / Kata / Firecracker | 1.3.0-rc.1 |
| [openkruise/agents](https://github.com/openkruise/agents) | Sandbox primitive + data plane | `agents.kruise.io` CRDs plus an E2B-compatible API | RuntimeClass | v0.6.0 |
| [agent-substrate/substrate](https://github.com/agent-substrate/substrate) | Actor runtime | `WorkerPool` / `SandboxConfig` CRDs; actor state in its own control plane + PostgreSQL | One gVisor (default) or Kata + Cloud Hypervisor microVM per running actor | v1.0.0 |
| [volcano-sh/agentcube](https://github.com/volcano-sh/agentcube) | Agent session and sandbox platform | `AgentRuntime` / `CodeInterpreter`; session Router; reuses Agent Sandbox claims for CodeInterpreter warm pools | Sandbox runtime selected by workload template; microVM-oriented examples | v0.1.0 (2026-04-17) |
| [kagent](https://github.com/kagent-dev/kagent) | Agent orchestration | `Agent` / `Harness` CRDs; execution delegated to Substrate | Inherits Substrate | v1.0.1 |
| [google/ax](https://github.com/google/ax) | Agent orchestration | Runs on Substrate; own `ax-server` + PostgreSQL; `ax.io/v1alpha1` via the `ax` CLI, not CRDs | Inherits Substrate | v0.3.1 |
| [CubeSandbox](https://github.com/TencentCloud/CubeSandbox) | Sandbox service | Own scheduler (CubeMaster); Kubernetes deployment in preview since v0.6 | One KVM microVM (RustVMM) per sandbox | v0.8.0 |
| [E2B](https://github.com/e2b-dev/E2B) | Sandbox service (cloud + self-host) | Own API and per-node orchestrator; Terraform, Kubernetes manifests, or single-host Embed | One Firecracker microVM per sandbox | SDK 2.64.0 |
| [microsandbox](https://github.com/superradcompany/microsandbox) | Embeddable microVM library | None; runs on the local host | libkrun microVM on Linux KVM, macOS Apple silicon, or Windows WHP | v0.7.15 |
| [microsoft/nvx](https://github.com/microsoft/nvx) | Embeddable microVM (research prototype) | None; no CRI integration | OpenVMM microVM; KVM / MSHV on Linux, WHP on Windows | v0.1.0-dev |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | Process-level sandbox | None | No container or VM: Seatbelt, bubblewrap + seccomp, Windows (alpha) | v0.0.83 |

Corrections to the common "Kubernetes-managed vs. own scheduler" split:

- **Google AX** is not a Kubernetes-managed (CRD) platform. It needs Agent
  Substrate on Kubernetes 1.36+, runs each `Task` as a Substrate actor, and
  ships its own server and database. Its fourth primitive, `Gateway`, is often
  left out.
- **kagent 1.x** spans both routes: the API is CRDs, execution is Substrate.
- **OpenSandbox** defaults to its own `BatchSandbox`; SIG agent-sandbox is an
  optional provider.
- **CubeSandbox** can be deployed on Kubernetes, but Kubernetes only hosts it;
  scheduling stays in CubeMaster.
- **E2B's API is a de facto protocol**: CubeSandbox and OpenKruise Agents both
  expose E2B-compatible APIs.

`sandbox-runtime` and NVX belong to neither route. `sandbox-runtime` is an
OS-level capability fence that shares the host kernel: writes and network
are denied by default, and egress goes through a host proxy with a domain
allowlist. Stack it inside a container or microVM rather than use it instead
of one. NVX sits next to microsandbox as a cross-platform microVM building
block from Microsoft Research and Azure Research, with no Kubernetes
integration or published startup numbers yet.

#### Kubernetes Dynamic Containers Update (2026-09-30)

[kubernetes/enhancements#6169](https://github.com/kubernetes/enhancements/pull/6169),
which added
[KEP-5972: Dynamic Containers](https://github.com/kubernetes/enhancements/issues/5972),
merged on 2026-09-25. The PRR follow-up,
[kubernetes/enhancements#6435](https://github.com/kubernetes/enhancements/pull/6435),
merged on 2026-09-28. The implementation merged for **v1.38 alpha** behind
the `DynamicContainers` feature gate, which is off by default (status on
2026-12-14; see [Kubernetes v1.38 Agent primitives](#kubernetes-v138-agent-primitives-2026-12)).

The KEP frames Dynamic Containers as a building block for making a running Pod
a mutable execution envelope for high-churn workloads:

- **Warm pools for agents**: pre-create Pods that have already paid scheduling,
  sandbox, CNI, volume, and device setup cost, then add short-lived main
  containers later for low-latency tool execution.
- **Hierarchical scheduling**: let Kubernetes allocate the coarse Pod resource
  budget while Ray, Slurm, or agent runtimes perform fine-grained local
  container placement inside that envelope.
- **In-place sidecar or daemon changes**: swap supporting containers with less
  disruption than full Pod replacement. The initial scope only adds or removes
  main containers; it does not enable arbitrary container mutation.

The merged design adds two Pod subresources: `pods/dynamic` for adding and
removing main containers (and permitted updates/resizes), and read-only
`pods/allocated` for the Pod spec allocated by the kubelet. Mutation requires
explicit authorization; the default `edit` role does not grant access to
`pods/dynamic`. The `DynamicContainers` feature gate applies to
`kube-apiserver` and `kubelet`.

Admission and policy compatibility is handled fail-closed:

- admission controllers and policies that would handle Pod create/update must
  also handle `pods/dynamic`; otherwise requests through the subresource are
  rejected.
- Dynamic Containers does not bypass the API server for a local-first execution
  path. Dynamic DRA and API/control-plane scaling are outside this KEP's scope;
  dynamic node-local ephemeral volumes are a separate KEP-6395, also Alpha in
  v1.38.

For this repository, keep agent sandbox architecture decoupled from this KEP
until it reaches Beta: design warm pools and sandbox APIs around existing
CRDs/runtime backends, and use `pods/dynamic` in test clusters to gather Alpha
experience. The KEP's latency goals are not a guarantee of achieved performance.

#### Agent Sandbox Selection Update (2026-08-25)

Recent agent sandbox projects should be compared by layer, not as direct
one-for-one replacements. A practical platform usually combines an
agent-facing API, a Kubernetes lifecycle controller, and one or more isolation
runtimes:

| Layer | Candidate Projects | Primary Role | Selection Notes |
| ----- | ------------------ | ------------ | --------------- |
| Agent-facing sandbox platform | [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), [CubeSandbox](https://github.com/TencentCloud/CubeSandbox), [E2B](https://github.com/e2b-dev/e2b), [Daytona](https://github.com/daytonaio/daytona), [Sandbox0](https://github.com/sandbox0-ai/sandbox0) | SDK/API, sandbox lifecycle, command/file/browser execution, templates | Use OpenSandbox as the broad self-hosted default; evaluate CubeSandbox for high-density E2B-compatible microVM pools. Daytona's production code went closed-source on 2026-06-11; the public repo is archived at v0.190.0 and receives no further fixes. |
| Kubernetes lifecycle API | [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox), [agent-sandbox/agent-sandbox](https://github.com/agent-sandbox/agent-sandbox) | CRD/controller, warm pools, stable sandbox identity, scheduling hooks | `kubernetes-sigs/agent-sandbox` is the neutral K8s API layer; `agent-sandbox/agent-sandbox` adds REST/MCP and E2B compatibility. |
| Agent session and sandbox platform | [volcano-sh/agentcube](https://github.com/volcano-sh/agentcube) | AgentRuntime / CodeInterpreter APIs, session routing, sandbox lifecycle, CodeInterpreter warm-pool claims | Volcano community project; v0.1.0 is the first official release and APIs remain early-stage. |
| Kubernetes sandbox workload with data plane | [openkruise/agents](https://github.com/openkruise/agents) | `SandboxSet` warm pool, E2B API, in-pod L4 deny, gateway L7 / MCP ACL, credential injection, pool autoscaling, pause/resume | v0.6.0 (2026-10-07) ships `traffic-proxy` and `traffic-control-plane`. Parallel to SIG Agent Sandbox: same job (lifecycle plus isolation policy), different API group (`agents.kruise.io`). `CheckpointRestore` keeps rootfs and cannot change the business image. |
| Managed ACK sandbox security plane | ACK Agent Sandbox 容器版 (`ack-agent-identity`, `ack-agent-sec-scanner`, `ack-sandbox-manager`) | RRSA/STS and API-key injection, OAuth user delegation, enhanced L4/L7, baseline drift scan, cloud guardrails, Tetragon | Productizes the OpenKruise data plane: `ack-sandbox-manager` 0.6.8 installs `agents.kruise.io` TrafficPolicy CRDs. Static scan does not cover ASI07/08/10. See the [security briefing](./sandbox-control-planes-zh.md). |
| Integrated Kubernetes sandbox distribution | [K8E](https://github.com/xiaods/k8e) | Single-binary cluster, sandbox gateway, warm pools, network policy, and runtime integration | Evaluate when a self-contained sandbox appliance is preferable to assembling each layer. Treat its sub-500ms warm-pool claim and other performance figures as project-reported until reproduced in your environment. |
| Agent runtime substrate | [agent-substrate/substrate](https://github.com/agent-substrate/substrate) | Invocation routing, worker pools, agent actor lifecycle, suspend/resume | Use when agent fleets are mostly idle and dedicated pods would waste resources; pair it with Agent Sandbox or runtime sandboxing for the isolation boundary. |
| Isolation runtime | [gVisor](https://github.com/google/gvisor), [Kata Containers](https://github.com/kata-containers/kata-containers), [containerd/nerdbox](https://github.com/containerd/nerdbox), [Firecracker](https://github.com/firecracker-microvm/firecracker), [Kuasar](https://github.com/kuasar-io/kuasar) | Runtime boundary for untrusted code | Start with gVisor for density and operational simplicity; use Kata for VM-level tenant boundaries and GPU paths; treat Firecracker as a low-level primitive unless the team owns the control plane. |
| Local policy sandbox | [microsoft/mxc](https://github.com/microsoft/mxc), [strands-agents/box](https://github.com/strands-agents/box) | JSON or Dogwood policy outside the agent, credential injection, OS containment | MXC is GA (2026-10-07) across Windows, macOS, and Linux backends. Strands Box is an Apache-2.0 macOS / Apple silicon preview: Seatbelt plus default-deny Dogwood, including temporal and cross-tool rules. Cloud multi-tenancy still wants a per-session microVM around Box. See the [2026-10-21 briefing](./sandbox-control-planes-zh.md). |
| Local coding-agent sandbox | [Cleanroom](https://github.com/buildkite/cleanroom), [Brood Box](https://github.com/stacklok/brood-box), [microsandbox](https://github.com/superradcompany/microsandbox), [BoxLite](https://github.com/boxlite-ai/boxlite), [Matchlock](https://github.com/jingkaihe/matchlock), [Shuru](https://github.com/superhq-ai/shuru), [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | Developer-machine isolation, repo policy, credential proxy, diff review | Prefer Cleanroom/Brood Box when the threat model is coding-agent access to a repo; use microsandbox/BoxLite for embeddable local microVM APIs; use sandbox-runtime for OS policy guardrails without VM isolation. |
| Watch / avoid for now | [BinSquare/ERA](https://github.com/BinSquare/ERA), [autohandai/sandbox-core](https://github.com/autohandai/sandbox-core), [SmolVM](https://github.com/CelestoAI/SmolVM), [Gondolin](https://github.com/earendil-works/gondolin), [Pyro](https://github.com/danievanzyl/pyro), `opencapsule/opencapsule` | Early-stage or unclear availability | ERA is archived/deprecated; `opencapsule/opencapsule` was not publicly resolvable on GitHub when checked; the remaining projects are useful to track or borrow ideas from but need deeper maturity validation. |

`agent-substrate/substrate` is closest to a **durable agent-session runtime**
layer rather than a generic agent framework or sandbox SDK.

- Closest architectural neighbor: `agent-sandbox/agent-sandbox` if you want a
  Kubernetes-native runtime with persistent sessions, but its center of gravity
  is REST/MCP sandbox lifecycle management and E2B compatibility.
- Closest agent-facing API alternatives: `Sandbox0` and `E2B` if you want
  session/sandbox APIs, persistent volumes, warm pools, and credential or
  network controls exposed directly to application code.
- Higher-level alternative: `kagent` if you want to define and operate agents
  as Kubernetes resources, rather than optimize actor multiplexing and
  suspend/resume latency in the runtime layer.

Default stack recommendation:

1. **Agent API**: OpenSandbox as the broad self-hosted API/SDK surface.
2. **Kubernetes lifecycle**: `kubernetes-sigs/agent-sandbox` for `Sandbox`,
   `SandboxTemplate`, `SandboxClaim`, and `SandboxWarmPool`. When the platform
   also needs gateway-enforced egress, MCP tool ACL, Secret-backed credential
   injection, and declarative warm-pool sizing, evaluate
   [OpenKruise Agents](https://github.com/openkruise/agents) (`agents.kruise.io`)
   as a parallel control plane — see the
   [v0.6.0 briefing](./sandbox-control-planes-zh.md).
3. **Runtime substrate**: `agent-substrate/substrate` when idle-agent density,
   invocation-based wake-up, and suspend/resume matter.
4. **Default runtime**: gVisor for CPU-only untrusted code with high density.
5. **High-risk runtime**: Kata or CubeSandbox for stronger microVM boundaries.
6. **Local development**: Cleanroom or Brood Box for repo-scoped egress,
   host-side credentials, and post-run change review. For conditional
   action policy, evaluate Strands Box on Apple silicon and MXC when the
   same declaration must run on Windows, macOS, and Linux. Briefing:
   [MXC 与 Strands Box](./sandbox-control-planes-zh.md).

Integrated alternative: evaluate K8E when the operational goal is a dedicated,
self-hosted sandbox cluster with the gateway, warm pool, Cilium policy, and
runtime wiring supplied together. Keep the same workload-level threat-model
review; packaging the layers together does not by itself prove the isolation
boundary or production SLOs.

## Agent Development Frameworks

### LangChain DeepAgents

<a href="https://github.com/langchain-ai/deepagents">`deepagents`</a>

DeepAgents is LangChain's framework for building sophisticated multi-agent
systems with enhanced reasoning capabilities through deeper chain-of-thought
processing and planning.

**Key Features:**

- Enhanced reasoning with deeper chain-of-thought processing
- Advanced planning and task decomposition
- Integration with LangChain ecosystem
- Multi-agent coordination patterns
- Advanced memory and state management
- Support for complex agent workflows

**Maintained by**: LangChain AI

**Status**: Active development

### AgentScope

<a href="https://github.com/agentscope-ai/agentscope">`AgentScope`</a>

AgentScope is a flexible and comprehensive agent development framework
supporting multi-agent systems.

**Key Features:**

- Multi-agent orchestration
- Built-in communication protocols
- Support for various LLM backends
- Python-based development experience

**Maintained by**: AgentScope AI community

### Dapr Agents

<a href="https://github.com/dapr/dapr-agents">`dapr-agents`</a>

Integration of agent capabilities with Dapr (Distributed Application Runtime),
providing cloud-native agent primitives.

**Key Features:**

- Dapr building blocks for agents
- Service-to-service agent invocation
- State management for agent memory
- Pub/sub patterns for agent communication

**Status**: Part of the Dapr ecosystem

### Coze Studio

<a href="https://github.com/coze-dev/coze-studio">`Coze Studio`</a>

Development environment for building conversational AI agents with visual
tooling.

**Key Features:**

- Visual agent design interface
- Pre-built agent templates
- Integration with popular LLM providers
- Testing and debugging tools

### Open-AutoGLM

<a href="https://github.com/zai-org/Open-AutoGLM">`Open-AutoGLM`</a>

Open-source autonomous agent framework based on GLM (General Language Model).

**Key Features:**

- Autonomous task execution
- Tool usage and API calling
- Chinese language optimization
- Integration with Zhipu AI models

### Spring AI Alibaba

<a href="https://github.com/alibaba/spring-ai-alibaba">`spring-ai-alibaba`</a>

Spring ecosystem integration for building AI agents with Alibaba Cloud
services.

**Key Features:**

- Spring Boot integration for agents
- Alibaba Cloud service connectors
- Java/Kotlin agent development
- Enterprise-grade reliability patterns

### Google ADK-Go

<a href="https://github.com/google/adk-go">`adk-go`</a>

Google's Agent Development Kit for Go, providing Go-native agent development
capabilities.

**Key Features:**

- Go-native agent framework
- Google Cloud integration
- High-performance agent runtime
- Structured agent patterns

## Agent Sandbox Infrastructure

Agent sandboxes provide secure, isolated execution environments for AI agents
that run untrusted code — LLM-generated Python, shell commands, file
operations, and browser automation. Designing a scalable sandbox requires
choosing the right architecture pattern and underlying technology.

### Two Architecture Patterns

<a href="https://browser-use.com/posts/two-ways-to-sandbox-agents">Browser
Use</a> describes two fundamental patterns for keeping agent code isolated
from infrastructure secrets:

**Pattern 1: Isolate the Tool** — The agent loop runs on your backend;
only dangerous operations (code execution, terminal) run in a separate
sandbox reached via HTTP. Simple to adopt but the agent still shares resources
with the API backend.

**Pattern 2: Isolate the Agent** — The entire agent runs in a sandbox
with zero secrets. A stateless **control plane** holds all credentials and
proxies every sensitive operation:

- **LLM calls**: Control plane owns the full conversation history and proxies
  to the LLM provider; sandbox only sends new messages
- **File sync**: Sandbox requests presigned upload/download URLs; never
  holds cloud credentials
- **Billing and cost caps**: Enforced at the control plane boundary

Pattern 2 makes the agent fully disposable and scales each layer
independently. Key insight: *"Your agent should have nothing worth stealing
and nothing worth preserving."*

### OpenClaw-Centric Cloud-Native Deployment

[OpenClaw](https://openclaw.ai/) is an open-source agent framework
that already includes sandbox abstractions and backend plugins. In practice,
it maps well to Kubernetes-style control-plane/data-plane separation:

- **Agent control plane** (API, session state, policy, auth) runs as regular
  Deployments/Services in Kubernetes.
- **Execution sandbox plane** (tool calls, shell/code execution, browser/file
  access) runs in isolated workers selected by a sandbox backend.

OpenClaw's current sandbox backend options include
`DockerSandboxBackend`, `SSHSandboxBackend`, and `OpenShellSandboxBackend`,
with `mirror` and `remote` execution modes in its backend configuration.
This model is compatible with `agent-sandbox` CRDs or any internal sandbox
operator that allocates one isolated runtime per agent session.

#### Minimal Cloud-Native Shape

1. **Ingress/API Layer**: Agent gateway (`Deployment` + `Service` +
   `HorizontalPodAutoscaler`)
2. **Scheduler/Queue Layer**: Route tasks to a sandbox pool (Kubernetes Queue,
   internal queue, or workflow engine)
3. **Sandbox Runtime Layer**: One sandbox per session/task with strict quotas,
   network policy, and filesystem boundaries
4. **Observability Layer**: Trace `agent_step`, `tool_call`, and `sandbox_id`
   together for debugging and cost attribution

### Pod or VM for Agent Runtime?

Short answer: run the **control plane in Pods**, and choose Pod-runtime vs
VM-runtime for **sandbox workers** by risk level.

| Runtime choice | Best fit | Isolation strength | Startup/cost profile | GPU path |
| -------------- | -------- | ------------------ | -------------------- | -------- |
| Pod (`runc`) | Trusted internal tools, low risk | Low | Fastest, cheapest | Native |
| Pod + `gVisor` RuntimeClass | Untrusted code with moderate compatibility needs | Medium | Fast, low overhead | Limited/depends on stack |
| Pod + Kata RuntimeClass (microVM isolation) | Multi-tenant untrusted workloads | High | Slower, higher overhead | Good with passthrough setups |
| Dedicated VM per agent/tenant | Strongest boundary, compliance-heavy scenarios | Very high | Slowest, most expensive | Full VM control |

#### Practical Recommendation

1. Start with **Kubernetes Pods for control plane** and **sandbox workers on
   RuntimeClass** (`gVisor` for CPU-heavy untrusted tasks, `Kata` for stricter
   isolation).
2. Use **VM pools** only for high-risk tenants, regulated data, or when kernel
   isolation/compliance requires hard VM boundaries.
3. Keep the agent runtime **ephemeral** (warm pool + TTL cleanup) and persist
   only explicit artifacts (logs, outputs, checkpoints).

Example `Sandbox` runtime selection:

```yaml
apiVersion: agents.x-k8s.io/v1alpha1
kind: Sandbox
metadata:
  name: openclaw-session-123
spec:
  podTemplate:
    spec:
      runtimeClassName: kata-qemu
      containers:
      - name: openclaw-worker
        image: ghcr.io/example/openclaw-worker:latest
        resources:
          limits:
            cpu: "2"
            memory: "4Gi"
```

### Sandbox Technology Landscape

| Technology | Cold Start | Isolation | Python | Image Build |
| ---------- | --------- | --------- | ------ | ----------- |
| Container (Docker) | ~50ms | Shared kernel | Full | Dockerfile |
| Firecracker microVM | ~125ms (+snapshot <1s) | Separate kernel | Full | ext4 rootfs |
| Kata Containers | ~125ms | Separate kernel | Full | OCI/Docker |
| WASM (monty) | 0.06ms | WASI | Limited | Custom |
| Unikernel (Unikraft) | <100ms | Minimal kernel | Improving | Custom |

The core tradeoffs analyzed by 高策 (gaocegege) in
<a href="https://gaocegege.com/Blog/genai/unikernel-agent">Agent sandbox
可能的选型以及 unikernel 的机会</a> (2026):

- **e2b** (<a href="https://github.com/e2b-dev/e2b">GitHub</a>): Uses
  Firecracker microVMs. Templates are full VM snapshots that resume in under
  1 second (Intel <8ms, AMD <3ms). Image building converts Dockerfiles to
  ext4 rootfs. Uses a lightweight best-of-k scheduler rather than Kubernetes.
- **k7** (<a href="https://github.com/Katakate/k7">GitHub</a>): Uses Kata
  Containers with Firecracker VMM. Works directly with OCI/Docker images —
  no ext4 conversion. Integrates with Kubernetes/k3s. Kata's abstraction
  prevents direct use of Firecracker snapshots.
- **monty** (<a href="https://github.com/pydantic/monty">GitHub</a>): A
  WASM-based Python-subset interpreter achieving 0.06ms cold starts, but
  supports only a limited subset of Python (no `class`, limited stdlib).
- **Unikraft** (<a href="https://unikraft.org/">website</a>): Unikernel
  framework that compiles application + minimal kernel into a single image.
  Very small attack surface and fast startup. Added limited multi-process
  support in v0.19 (May 2025). Browser Use uses Unikraft microVMs in
  production for zero-secret agent isolation.

### Image Distribution Optimization

For large images, pulling is often the dominant latency source — not
container/VM startup itself. Modal's approach of **FUSE-based lazy loading**
serves files on-demand from a priority cache chain (memory → local SSD →
zone cache → CDN → object storage), dramatically cutting startup time.
Similar techniques: <a href="https://github.com/containerd/stargz-snapshotter">
estargz</a>, <a href="https://github.com/dragonflydb/dragonfly">Dragonfly</a>.

### Selection Guidance

For production AI-Infra platforms, avoid selecting a single "sandbox project"
without first deciding the layer boundary:

1. **Platform API**: choose OpenSandbox, CubeSandbox, E2B, Daytona, or
   Sandbox0 based on self-hosting, protocol compatibility, and licensing.
2. **Kubernetes API**: use `kubernetes-sigs/agent-sandbox` when the platform
   needs declarative lifecycle, warm pools, and stable sandbox identity.
3. **Runtime substrate**: use `agent-substrate/substrate` when many agents
   should exist dormantly and wake on invocation without one pod per agent.
4. **Runtime boundary**: map risk level to `RuntimeClass` or VM pools:
   gVisor for density, Kata for VM isolation, and dedicated VM/microVM pools
   for regulated tenants.
5. **Developer workstation**: evaluate Cleanroom or Brood Box separately from
   cluster sandboxes because local coding agents need repo diff review,
   credential forwarding, and deny-by-default egress policy.

The useful decision rule is: **OpenSandbox or CubeSandbox is a platform
choice; Agent Sandbox is a Kubernetes lifecycle choice; Agent Substrate is a
runtime-density choice; gVisor, Kata, nerdbox, and Firecracker are runtime
boundary choices**.

### References

- <a href="https://browser-use.com/posts/two-ways-to-sandbox-agents">Browser
  Use: Building Secure, Scalable Agent Sandbox Infrastructure</a>
- <a href="https://gaocegege.com/Blog/genai/unikernel-agent">高策: Agent
  sandbox 可能的选型以及 unikernel 的机会</a>
- <a href="https://github.com/e2b-dev/e2b">e2b (Firecracker sandbox)</a>
- <a href="https://github.com/opensandbox-group/OpenSandbox">OpenSandbox</a>
- <a href="https://github.com/TencentCloud/CubeSandbox">CubeSandbox</a>
- <a href="https://github.com/containerd/nerdbox">containerd/nerdbox</a>
- <a href="https://github.com/buildkite/cleanroom">Cleanroom</a>
- <a href="https://github.com/stacklok/brood-box">Brood Box</a>
- <a href="https://github.com/superradcompany/microsandbox">microsandbox</a>
- <a href="https://github.com/anthropics/sandbox-runtime">Anthropic Sandbox Runtime</a>
  (`srt`): OS policy guardrails without a container or VM
- <a href="https://github.com/microsoft/nvx">Microsoft NVX</a>: research
  microVM sandbox on OpenVMM (KVM, MSHV, WHP)
- <a href="https://github.com/google/ax">Google AX</a>: agent platform on
  Agent Substrate
- <a href="./sandbox-landscape-2026-11-zh.md">Agent 沙箱项目全景（2026-11）</a>:
  layer-by-layer comparison in Chinese
- <a href="./kcd-hangzhou-2026-agent-infra-zh.md">KCD Hangzhou 2026 Agent Infra 笔记</a>:
  suspend/resume, data, egress, isolation, and memory-sharing talks
- <a href="https://github.com/Katakate/k7">k7 (Kata sandbox)</a>
- <a href="https://unikraft.org/">Unikraft</a>
- <a href="../docs/kubernetes/isolation.md#6-agent-sandbox">Detailed implementation
  guide: Agent Sandbox in Kubernetes Isolation doc</a>

---

## Agent Infrastructure Components

### Model Context Protocol (MCP)

**Status**: Adopted (CNCF Tech Radar 2025)

Model Context Protocol (MCP) is an emerging standard for agent-to-agent
communication and context sharing. According to CNCF Tech Radar 2025, MCP and
Llama Stack are in the "Adopt" position.

**Key Concepts:**

- Standardized protocol for sharing context between agents
- Server-client architecture for context management
- Integration with existing data sources and tools
- Support for agent ecosystems

**Projects using MCP:**

- VolcEngine Native AI Agent Kit (MCP Hub, MCP Server)
- Various agent frameworks adopting MCP for interoperability

### Agent-to-Agent (A2A) / Agent Communication Protocol (ACP)

Next-generation protocols for agent collaboration:

- **A2A**: Direct agent-to-agent communication patterns
- **ACP**: Standardized communication protocol for multi-agent systems

**Status**: Emerging standards, being evaluated in various projects

### Kube-Agentic-Networking

<a href="https://github.com/kubernetes-sigs/kube-agentic-networking">`kube-agentic-networking`</a>

Kubernetes SIG project for defining networking policies and governance for
agents and tools in Kubernetes.

**Key Features:**

- Network policies for agent communication
- Tool access control and governance
- Agent-to-tool security boundaries
- Integration with Kubernetes NetworkPolicy API

## CNCF and Ecosystem Initiatives

### CNCF Agentic System Initiative

<a href="https://github.com/cncf/toc/issues/1746">CNCF TOC Issue #1746</a>

The CNCF Technical Oversight Committee is exploring an Agentic System
Initiative to coordinate efforts across the cloud-native ecosystem.

**Focus Areas:**

- Standardization of agent interfaces
- Security and isolation for agents
- Multi-agent orchestration patterns
- Integration with CNCF projects

**Status**: Under discussion (2024-2025)

### WG AI Integration

<a href="https://github.com/kubernetes/community/blob/main/archive/wg-ai-integration/charter.md">
Kubernetes WG AI Integration Charter (archived)</a>

Working group focused on integrating AI capabilities into Kubernetes,
including agent workloads.

**Scope:**

- AI workload patterns in Kubernetes
- Agent lifecycle management
- Integration with Kubernetes APIs
- Best practices for AI agents on K8s

### KubeEdge Sedna

<a href="https://github.com/kubeedge/sedna">`Sedna`</a>

Sedna is a KubeEdge subproject providing edge-cloud collaborative AI
capabilities, including federated learning, incremental learning, and edge
inference with agent-like coordination.

**Key Features:**

- Edge-cloud synergy for AI workloads
- Federated learning across edge nodes
- Incremental learning and model updates
- Joint inference between edge and cloud
- Lifelong learning capabilities

**Status**: CNCF Incubating (KubeEdge project)

**Use Cases:**

- Edge AI agent deployment
- Distributed learning across edge devices
- Model inference at the edge with cloud coordination
- IoT and edge computing scenarios

**Architecture:**

- GlobalManager: Cloud-side control plane
- LocalController: Edge-side agent components
- Workers: Execute AI tasks (training, inference, evaluation)
- Dataset/Model management across edge-cloud

### CNCF Tech Radar 2025 - Agentic AI Platforms

According to **CNCF Tech Radar 2025 (Q3)**, the Agentic AI landscape is
categorized as follows:

**Adopt:**

- **Model Context Protocol (MCP)**: Reliable choice for most use cases
- **Llama Stack**: Proven technology for agent platforms

**Trial:**

- **Agent2Agent (A2A)**: Worth exploring to meet specific needs
- **agentgateway**: Experimental but promising
- **Haystack**: Multi-modal agent framework
- **autogen**: Microsoft's agent framework

**Assess:**

- **kagent**: CNCF project requiring careful evaluation
- **kgateway**: Agent gateway under assessment

**Hold:**

- **LangChain**: Mature but less suitable for Kubernetes-native use cases
- **crewAI**: Popular but complex for cloud-native deployments

Reference: CNCF Tech Radar provides developer perception on technology
maturity and adoption recommendations.

### Related Video Resources

- **YouTube**: <a href="https://www.youtube.com/watch?v=WvpDBJVjIbI">
  Kubernetes and AI Agents</a>
- **Blog**: <a href="https://jimmysong.io/blog/kubernetes-ai-oss-solo/">
  Kubernetes AI OSS Solo</a> by Jimmy Song

### DeepSeek AI Agent Strategy

Major AI model providers are making agents central to their platforms:

- <a href="https://x.com/deepseek_ai/status/1995452641430651132">DeepSeek
  Agent Announcement</a>
- Models increasingly designed with agent capabilities as first-class citizens
- Shift from pure inference to agentic reasoning patterns

## Learning Topics

### Core Concepts

1. **Agent Architecture**:
   - Perception: How agents understand their environment
   - Reasoning: Decision-making with LLMs
   - Action: Tool use and API calls
   - Memory: Short-term and long-term context

2. **Agent Orchestration**:
   - Single-agent vs. multi-agent systems
   - Agent collaboration patterns
   - Task decomposition and planning
   - Error handling and recovery

3. **Agent Security**:
   - Sandbox environments (Pattern 1: isolate-tool vs Pattern 2: isolate-agent)
   - Technology selection: Firecracker, Kata Containers, Unikernel, WASM
   - Resource limits and quotas
   - Tool access control
   - Audit logging
   - See [Agent Sandbox Infrastructure](#agent-sandbox-infrastructure) and
     [Isolation Guide](../docs/kubernetes/isolation.md#6-agent-sandbox)
   - Network policy and credential injection on Kubernetes:
     [OpenKruise Agents v0.6.0](./sandbox-control-planes-zh.md)
   - Runtime benchmark: [runc vs gVisor vs Kata vs VM](./runtime-benchmark.md)

### Infrastructure Patterns

1. **Deployment Models**:
   - Serverless agents (scale-to-zero)
   - Long-running agent services
   - Batch agent execution
   - Event-driven agent invocation

2. **Resource Management**:
   - CPU/Memory allocation for agents
   - GPU scheduling for agent workloads
   - Elastic scaling strategies
   - Cost optimization

3. **Observability**:
   - Agent performance metrics
   - Token consumption tracking
   - Tool invocation tracing
   - Decision path visualization

### Protocol and Standards

1. **Model Context Protocol (MCP)**:
   - Server implementation
   - Client integration
   - Context sharing patterns
   - Tool registration

2. **Agent Communication**:
   - A2A protocol patterns
   - Message formats and schemas
   - State synchronization
   - Error handling

## RoadMap

### Short-term (2026 Q1-Q2)

- [ ] Expand documentation for each major agent platform
- [ ] Create practical guides for deploying agents on Kubernetes
- [ ] Document MCP implementation patterns
- [x] Add agent security best practices and sandbox infrastructure guide

### Medium-term (2026 Q3-Q4)

- [ ] Multi-agent system patterns and architectures
- [ ] Agent observability and monitoring guide
- [ ] Integration patterns with AI Gateway solutions
- [ ] Cost optimization strategies for agent workloads

### Long-term (2027+)

- [ ] Agent-native Kubernetes extensions
- [ ] Advanced multi-agent orchestration
- [ ] Agent marketplace and ecosystem
- [ ] Standardization efforts and protocol evolution

## References

### Official Documentation

- [KAgent Documentation](https://github.com/kagent-dev/kagent)
- [Volcano AgentCube](https://github.com/volcano-sh/agentcube)
- [Volcano Kthena](https://github.com/volcano-sh/kthena)
- [OpenClaw](https://openclaw.ai/)
- [OpenClaw Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)
- [Kubernetes SIG Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- [OpenKruise Agents](https://github.com/openkruise/agents),
  [MXC](https://github.com/microsoft/mxc),
  [Strands Box](https://github.com/strands-agents/box),
  and ACK Agent Sandbox —
  [沙箱控制面](./sandbox-control-planes-zh.md)
- [Agent Substrate](https://github.com/agent-substrate/substrate)
- [OpenShell](https://github.com/ai-openshell/openshell) (CNCF Sandbox)
- [Agent Infra Sandbox](https://github.com/agent-infra/sandbox)
- [Kube-Agentic-Networking](https://github.com/kubernetes-sigs/kube-agentic-networking)
- [LangChain DeepAgents](https://github.com/langchain-ai/deepagents)
- [ArgoCD Agent](https://github.com/argoproj-labs/argocd-agent)
- [KubeEdge Sedna](https://github.com/kubeedge/sedna)
- [NVIDIA NeMo Agent Toolkit (Code Sandbox)](https://docs.nvidia.com/nemo/agent-toolkit/latest/components/functions/code-execution.html)

### Community Resources

- [CNCF Agentic System Initiative](https://github.com/cncf/toc/issues/1746)
- [WG AI Integration Charter (archived)](https://github.com/kubernetes/community/blob/main/archive/wg-ai-integration/charter.md)
- [CNCF Tech Radar 2025](https://radar.cncf.io/)
- [Agent Evolution Theory - WeChat Article](https://mp.weixin.qq.com/s/NUx4n5j0ftxzZ0Sz29RjOQ)
- [CNCF: Why sandboxing your agent is not enough](https://www.cncf.io/blog/2026/07/07/why-sandboxing-your-agent-is-not-enough/)
- [Browser Use: Building Secure, Scalable Agent Sandbox Infrastructure](https://browser-use.com/posts/two-ways-to-sandbox-agents)
- [高策: Agent sandbox 可能的选型以及 unikernel 的机会](https://gaocegege.com/Blog/genai/unikernel-agent)
- [DaoCloud: Kubernetes v1.38 本周发布：Agent 正在成为一等公民](https://github.com/DaoCloud-OpenSource/docs/blob/main/kubernetes/sig-release/v1.38/agent.md)
- [Maintainer Summit: Evolving Kubernetes for Agentic Workloads](https://github.com/cncf/maintainer-summit/discussions/126)

### Related Documentation

- [AI Gateway & Agentic Workflow](../README.md#-3-ai-gateway--agentic-workflow)
- [Agent Sandbox and Isolation](../docs/kubernetes/isolation.md#6-agent-sandbox)
- [Runtime Benchmark: runc vs gVisor vs Kata vs VM](./runtime-benchmark.md)
- [Production Agent Infra: 9 Layers + 4 Cross-Cutting Capabilities](./ai-agent-infra-9-layers-zh.md)
- [Kubernetes v1.38 Agent primitives (Chinese)](./kubernetes-v1.38-agent-primitives-zh.md)
- [Memory and Context Management](../docs/inference/memory-context-db.md)
- [LLM Inference Platforms](../docs/inference/README.md) - For model deployment
  platforms like Kaito, AIBrix, and OME that provide the inference backend
  for agent systems

---

**Note**: This is a rapidly evolving space. Many projects are in early stages
or experimental. Always verify project maturity and production-readiness
before adoption. Some content was generated with AI assistance - verify
details before using in production environments.
