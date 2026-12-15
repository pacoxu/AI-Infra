---
status: Active
maintainer: pacoxu
last_updated: 2026-12-14
tags: kubernetes, isolation, security, multi-tenancy
canonical_path: docs/kubernetes/isolation.md
---

# Isolation of AI Workloads

Isolation is a critical concern for AI workloads running on Kubernetes,
especially in multi-tenant environments where security, resource boundaries,
and predictable performance are essential. This document explores various
isolation mechanisms for AI workloads in cloud-native infrastructure.

## Why Isolation Matters for AI Workloads

AI workloads present unique isolation challenges:

- **Resource Intensive**: GPU/TPU access, large memory footprints
- **Long-Running**: Training jobs may run for days or weeks
- **Multi-Tenant**: Shared infrastructure requires strong security boundaries
- **Sensitive Data**: Models and training data often contain proprietary
  or confidential information
- **Cost Optimization**: Preventing noisy neighbors and ensuring fair resource
  sharing

## 0. Tenant Clusters: Control Plane vs Data Plane Isolation

[`vCluster`](https://github.com/loft-sh/vcluster) is directly relevant to AI
clouds that need a Kubernetes API, CRDs, admission configuration, versions,
and RBAC per tenant without operating one physical management cluster for
every team. It adds a tenant control-plane boundary; it does not install GPU
drivers, partition accelerators, or replace device plugins and DRA drivers.

Choose the worker-node model from the trust boundary, not from desired
density:

| Model | Appropriate use | Isolation boundary |
| --- | --- | --- |
| Shared nodes | Trusted internal teams, development and CI | Separate tenant API and namespace; tenants still share the host kernel and devices |
| Dedicated node pool | Predictable placement for trusted tenants | Reserved labels and taints improve placement, but are not a new kernel boundary |
| Private nodes / separate cluster | External, regulated or mutually untrusted tenants | Dedicated compute, CNI and CSI; preferred baseline for hard GPU tenancy |

The data plane still needs an explicit combination of NetworkPolicy, storage
isolation, Pod Security, ResourceQuota, RuntimeClass, device-class scoping,
and admission policy. In particular, node selectors and taints are placement
controls, not security boundaries, and a tenant-visible `DeviceClass` only
limits which device pool can be requested; the underlying DRA driver still
selects and prepares the device.

[`vNode`](https://www.vcluster.com/docs) can be evaluated as an additional
vCluster product-stack runtime boundary based on Linux user namespaces and
seccomp. Keep it in the product-evaluation column alongside established
runtime alternatives such as gVisor and Kata Containers, and validate its
licensing, kernel support, GPU path, and operational limitations before
adoption.

## 1. Control Groups (cgroups) Filesystem

Control groups (cgroups) provide the foundational isolation mechanism for
containers by managing and limiting resource usage at the kernel level.

### Key Concepts

- **Resource Controllers**: CPU, memory, I/O, network bandwidth
- **Hierarchical Organization**: Nested cgroup structures for fine-grained
  control
- **cgroups v1 vs v2**: Modern systems use unified cgroups v2 with improved
  resource management

### AI-Specific Considerations

```yaml
# Example: Kubernetes Pod with resource limits
apiVersion: v1
kind: Pod
metadata:
  name: ai-training-job
spec:
  containers:
  - name: trainer
    resources:
      limits:
        cpu: "16"
        memory: "64Gi"
        nvidia.com/gpu: "4"
      requests:
        cpu: "8"
        memory: "32Gi"
        nvidia.com/gpu: "4"
```

### Projects and Resources

- <a href="https://www.kernel.org/doc/Documentation/cgroup-v2.txt">cgroups v2
  documentation</a>
- <a href="https://github.com/opencontainers/runc">runc</a>: Reference
  implementation of OCI runtime with cgroup integration

## 2. Privilege and Security Contexts

Privilege management ensures workloads run with minimal necessary permissions,
reducing attack surface and blast radius.

### Security Context Options

- **runAsNonRoot**: Enforce non-root user execution
- **runAsUser/runAsGroup**: Specify UID/GID for containers
- **readOnlyRootFilesystem**: Prevent writes to container filesystem
- **allowPrivilegeEscalation**: Block privilege escalation attempts
- **capabilities**: Drop unnecessary Linux capabilities

### Best Practices for AI Workloads

```yaml
# Example: Secure AI workload pod
apiVersion: v1
kind: Pod
metadata:
  name: secure-ai-inference
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: model-server
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
```

### Projects and Resources

- <a href="https://kubernetes.io/docs/tasks/configure-pod-container/security-context/">
  Kubernetes Security Context</a>
- <a href="https://kubernetes.io/docs/concepts/security/pod-security-standards/">
  Pod Security Standards</a>

## 3. User Namespace Isolation

User namespaces provide an additional isolation layer by mapping container
UIDs/GIDs to different ranges on the host system.

### How It Works

- Container processes appear to run as root (UID 0) inside the container
- Host kernel maps these to unprivileged UIDs (e.g., 100000-165535)
- Compromised container cannot access host resources as root

### Kubernetes Support

User namespaces support is under active development in Kubernetes:

- **Alpha in v1.25**: Initial support behind feature gate
- **Beta in v1.30**: Improved stability and broader runtime support

### Configuration Example

```yaml
# Example: Pod with user namespace (requires Kubernetes v1.30+)
apiVersion: v1
kind: Pod
metadata:
  name: ai-workload-userns
spec:
  hostUsers: false  # Enable user namespace
  containers:
  - name: training
    image: pytorch/pytorch:latest
```

### Projects and Resources

- <a href="https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/127-user-namespaces">
  Kubernetes KEP-127: User Namespaces</a>
- <a href="https://man7.org/linux/man-pages/man7/user_namespaces.7.html">
  Linux user_namespaces man page</a>

## 4. Rootless Container Runtimes

Rootless containers run the entire container runtime (not just containers)
without requiring root privileges on the host.

### Benefits

- **Reduced Attack Surface**: Runtime daemon runs as regular user
- **No Root Required**: Suitable for shared HPC environments
- **Defense in Depth**: Additional isolation layer for untrusted workloads

### Implementations

#### Rootless Docker/containerd

<a href="https://docs.docker.com/engine/security/rootless/">Rootless Docker</a>
allows running Docker daemon as non-root user with user namespaces and
slirp4netns for networking.

#### Rootless Podman

<a href="https://github.com/podman-container-tools/podman">Podman</a> provides native
rootless support without requiring a daemon, using fuse-overlayfs for storage.

### Kubernetes Integration

```yaml
# CRI-O configuration for rootless mode
# /etc/crio/crio.conf
[crio.runtime]
  default_runtime = "runc"
  [crio.runtime.runtimes.runc]
    runtime_path = "/usr/bin/runc"
    runtime_type = "oci"
    allowed_annotations = []
    
  # Rootless runtime configuration
  [crio.runtime.runtimes.crun-rootless]
    runtime_path = "/usr/bin/crun"
    runtime_type = "oci"
```

### Limitations for AI Workloads

- **GPU Access**: Limited or no GPU support in rootless mode
- **Performance**: Network and storage overhead with user-space drivers
- **Compatibility**: Some device plugins may not work

### Projects and Resources

- <a href="https://rootlesscontaine.rs/">Rootless Containers</a>: Community hub
- <a href="https://github.com/containers/crun">crun</a>: Fast and low-memory
  OCI runtime with rootless support

## 5. Virtual Machine-Based Isolation

VM-based isolation provides stronger security boundaries by running containers
inside lightweight virtual machines.

### Kata Containers

<a href="https://github.com/kata-containers/kata-containers">Kata Containers</a>
is an open-source project providing VM-based container isolation with OCI
compatibility.

#### Architecture

- **Hardware Virtualization**: Leverages KVM, Firecracker, or Cloud Hypervisor
- **Lightweight VMs**: Fast boot times (sub-second) with minimal overhead
- **Kubernetes Integration**: Works as a RuntimeClass

#### Example Configuration

```yaml
# RuntimeClass for Kata Containers
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kata
handler: kata
---
# Pod using Kata Containers
apiVersion: v1
kind: Pod
metadata:
  name: ai-inference-kata
spec:
  runtimeClassName: kata
  containers:
  - name: model-server
    image: pytorch/torchserve:latest
    resources:
      limits:
        nvidia.com/gpu: "1"
```

#### GPU Support

Kata Containers supports GPU passthrough:

- Direct device assignment for bare-metal performance
- VFIO for secure device isolation
- Compatible with NVIDIA GPUs, AMD GPUs

### gVisor

<a href="https://github.com/google/gvisor">gVisor</a> provides application
kernel isolation by intercepting system calls with a user-space kernel.

#### Architecture

- **User-Space Kernel**: Implements Linux kernel interface in Go
- **Syscall Interception**: Prevents direct kernel access
- **Defense in Depth**: Reduced kernel attack surface

#### Example Configuration

```yaml
# RuntimeClass for gVisor
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
---
# Pod using gVisor
apiVersion: v1
kind: Pod
metadata:
  name: ai-workload-gvisor
spec:
  runtimeClassName: gvisor
  containers:
  - name: training
    image: tensorflow/tensorflow:latest
```

#### gVisor Snapshots for Fast Cold Starts

gVisor supports container snapshots that enable rapid restoration of
pre-initialized containers:

- **Pre-Warmed State**: Capture initialized runtime, loaded libraries,
  dependencies
- **Fast Restore**: Restore from snapshot instead of cold starting from image
- **Consistent Performance**: Eliminate initialization variance across starts
- **Production Use**: Proven in GKE Agent Sandbox with 90% cold start
  improvement

This is particularly valuable for AI agent workloads that need rapid,
on-demand execution with strong isolation guarantees.

#### Limitations for AI Workloads

- **No GPU Support**: gVisor does not support GPU passthrough (suitable for
  CPU-only agent workloads)
- **Performance Overhead**: Syscall interception adds latency (mitigated by
  snapshots)
- **Compatibility**: Some syscalls not implemented

### Comparison: Kata vs gVisor for AI

| Feature | Kata Containers | gVisor |
| --------- | ---------------- | -------- |
| GPU Support | ✅ Yes | ❌ No |
| Overhead | Low (near-native) | Medium (syscall overhead) |
| Boot Time | Fast (< 1s) | Very Fast (< 100ms) |
| Memory Overhead | ~130MB per VM | ~15MB per sandbox |
| Security Model | Hardware isolation | Software isolation |
| AI Use Case | GPU-intensive training/inference | CPU-only workloads |

### Projects and Resources

- <a href="https://katacontainers.io/">Kata Containers Official Site</a>
- <a href="https://gvisor.dev/">gVisor Official Site</a>
- <a href="https://github.com/firecracker-microvm/firecracker">Firecracker</a>:
  AWS lightweight VM for secure multi-tenant containers

## 6. Agent Sandbox

Agent sandboxes provide secure execution environments for AI agents that can
execute arbitrary code, access tools, and interact with external systems.
Unlike traditional workload isolation, agent sandboxes must handle untrusted
LLM-generated code while supporting fast startup and high concurrency.

When agent workloads also need GPUs, combine this isolation model with the
GPU sharing decision guide in [HAMi / MIG / GPU Sharing](./hami-gpu-sharing.md).
GPU sharing controls capacity; it does not replace a runtime boundary for
untrusted code.

### Core Requirements

A production-grade agent sandbox must satisfy:

1. **Fast cold start**: Ideally under 100ms, enabling responsive agent
   invocation
2. **Strong security**: Effective isolation of untrusted code, preventing
   privilege escalation
3. **Python support**: Compatibility with common Python libraries used by
   agents
4. **Convenient image building**: Simple workflow to build and deploy custom
   agent images

### Agent Runtime Security Baseline (Claw Profile for OpenClaw)

For platform teams that need a concise external answer to "how do you constrain
agent permissions and keep the system safe?", use a layered baseline:
**identity + execution + network + tools/data**, with fail-closed behavior.

#### Layered Guardrails (Default-On)

| Layer | Default Policy | Why It Matters |
| ----- | -------------- | -------------- |
| Identity | Per-session service identity, short-lived tokens, no long-lived access keys inside sandbox | Limits blast radius and credential reuse |
| Execution | `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation=false`, `capabilities.drop=["ALL"]`, `seccompProfile=RuntimeDefault` | Blocks common privilege-escalation paths |
| Network | Deny-all egress by default, allow-list only required destinations (typically via egress proxy) | Prevents arbitrary data exfiltration and command-and-control traffic |
| Tools and Data | Tool allow-list + parameter validation + human approval for destructive operations; ephemeral workspace and no secret persistence | Reduces high-risk actions and cross-session leakage |

Minimum hardened pod settings:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: claw-agent-sandbox
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: runtime
      image: your-agent-image:latest
      securityContext:
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

Network baseline (deny all by default):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: claw-agent-default-deny-egress
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress: []
```

#### Backstop Mechanisms

1. **Policy deny by default**: Anything outside explicit policy is rejected.
2. **Fail-closed containment**: On anomalous behavior (privilege attempts,
   forbidden egress, repeated policy violations), terminate the sandbox and
   revoke session credentials.

#### Pre-Production Verification Checklist

1. **Privilege escalation test**: Pod specs using `privileged`, `hostPID`,
   `hostNetwork`, or `hostPath` are denied by admission policy.
2. **Credential boundary test**: Session token expires as expected and cannot be
   reused across sessions.
3. **Network boundary test**: Non-allowlisted outbound destinations are blocked.
4. **Auditability test**: Every high-risk tool call has traceable
   `who/when/what/target/result` records.
5. **Cleanup test**: Temporary files and credentials are removed after session
   termination.

### Two Architecture Patterns

When agents can execute arbitrary code, two fundamental architecture patterns
emerge for keeping secrets and infrastructure safe:

**Pattern 1: Isolate the Tool**

The agent loop runs on your infrastructure. Dangerous operations (code
execution, terminal access) run in a separate sandbox. The agent calls the
sandbox via HTTP. Code runs in an isolated environment with nothing to leak.

```text
┌──────────────────────────────┐
│        Your Backend          │
│  ┌───────────────────────┐   │
│  │    Agent Loop         │   │      ┌─────────────┐
│  │  (on your infra)      │───┼─────▶│   Sandbox   │
│  └───────────────────────┘   │ HTTP │  (terminal, │
│                              │      │   code exec) │
└──────────────────────────────┘      └─────────────┘
```

This pattern is simpler to adopt but the agent still runs alongside your
backend — a memory-hungry agent can slow down the API, and a redeployment
kills all running agents.

**Pattern 2: Isolate the Agent**

The entire agent runs in a sandbox with zero secrets. It communicates with
the outside world through a control plane that holds all credentials. The
agent becomes completely disposable: no secrets to steal, no state to
preserve.

```text
┌────────────┐   session token   ┌──────────────────┐
│   Sandbox  │──────────────────▶│  Control Plane   │
│  (agent,   │◀──────────────────│  (credentials,   │
│  zero      │   results/data    │   LLM proxy,     │
│  secrets)  │                   │   file storage)  │
└────────────┘                   └──────────────────┘
```

The control plane proxies all sensitive operations:

- **LLM calls**: Sandbox sends only new messages; control plane reconstructs
  full conversation history from the database
- **File sync**: Sandbox requests presigned URLs and uploads directly to
  object storage — never seeing cloud credentials
- **Billing and cost caps**: Enforced at the control plane level

Key insight from
<a href="https://browser-use.com/posts/two-ways-to-sandbox-agents">Browser
Use</a>: *"Your agent should have nothing worth stealing and nothing worth
preserving."*

Pattern 2 is preferred for production: each layer (sandboxes, control plane)
scales independently based on its own bottleneck.

### Sandbox Technology Comparison

Different technologies offer distinct tradeoffs for agent sandboxing:

| Technology | Cold Start | Security | Python Support | Image Build |
| ---------- | --------- | -------- | -------------- | ----------- |
| Container (Docker) | ~50ms | Shared kernel | Full | Docker |
| Firecracker microVM | ~125ms (+snapshot <1s) | Strong (separate kernel) | Full | ext4 rootfs |
| Kata Containers | ~125ms | Strong (separate kernel) | Full | OCI/Docker |
| WASM (monty) | 0.06ms | Sandboxed | Limited subset | Custom |
| Unikernel (Unikraft) | <100ms | Very strong | Improving | Custom |

### Layered Agent Sandbox Selection (2026-08-25)

Agent sandbox projects now span several layers. For Kubernetes production
designs, the most important decision is where each project sits in the stack:

| Layer | Projects | Fit for Kubernetes Isolation |
| ----- | -------- | ---------------------------- |
| Kubernetes lifecycle API | [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox), [agent-sandbox/agent-sandbox](https://github.com/agent-sandbox/agent-sandbox), [volcano-sh/agentcube](https://github.com/volcano-sh/agentcube) | Use for `Sandbox` CRDs, warm pools, stable identity, and scheduler integration. This layer still needs a runtime boundary underneath. |
| Kubernetes sandbox workload with data plane | [openkruise/agents](https://github.com/openkruise/agents) | v0.6.0 adds in-pod L4 deny, gateway L7 and MCP tool policy, and Secret-backed credential injection on top of `SandboxSet` warm pools. API group is `agents.kruise.io`. Pair it with gVisor or Kata; gateway policy is not a substitute for the runtime boundary. See the [v0.6.0 briefing](../../agent-infra/sandbox-control-planes-zh.md). |
| Managed sandbox security plane | ACK Agent Sandbox 容器版 | Adds `ack-agent-identity` (RRSA/STS, API keys, OAuth delegation), `ack-agent-sec-scanner`, cloud guardrails, and a privileged Tetragon sidecar on the same traffic CRDs. See the [security briefing](../../agent-infra/sandbox-control-planes-zh.md). |
| Integrated Kubernetes sandbox distribution | [K8E](https://github.com/xiaods/k8e) | Use when a single-binary, self-hosted cluster that bundles a sandbox gateway, warm pools, Cilium policy, and gVisor/Kata/Firecracker integration is preferable to assembling the layers separately. It spans multiple layers and still relies on the selected runtime as the actual isolation boundary. |
| Agent runtime substrate | [agent-substrate/substrate](https://github.com/agent-substrate/substrate) | Use when the problem is not only isolation, but running large fleets of mostly idle agents through invocation-based wake-up, suspension/resume, and shared worker pools. |
| Agent sandbox platform | [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), [CubeSandbox](https://github.com/TencentCloud/CubeSandbox), [E2B](https://github.com/e2b-dev/e2b), [Daytona](https://github.com/daytonaio/daytona), [Sandbox0](https://github.com/sandbox0-ai/sandbox0) | Use for SDK/API, templates, command/file/browser execution, and self-hosted service operations. Validate licensing and deployment model before embedding. |
| Runtime boundary | [gVisor](https://github.com/google/gvisor), [Kata Containers](https://github.com/kata-containers/kata-containers), [containerd/nerdbox](https://github.com/containerd/nerdbox), [Firecracker](https://github.com/firecracker-microvm/firecracker), [Kuasar](https://github.com/kuasar-io/kuasar) | Use as the actual isolation boundary: gVisor for density, Kata for VM-level isolation, Firecracker for custom microVM control planes, Kuasar for multi-sandbox containerd integration. |
| Local policy sandbox | [microsoft/mxc](https://github.com/microsoft/mxc), [strands-agents/box](https://github.com/strands-agents/box) | MXC (GA 2026-10-07) maps one JSON policy onto OS backends. Strands Box (macOS preview) adds default-deny Dogwood rules at the shell, Python, MCP, and egress gateway. Neither replaces a RuntimeClass boundary for cluster multi-tenancy. See the [comparison](../../agent-infra/sandbox-control-planes-zh.md). |
| Local coding-agent sandbox | [Cleanroom](https://github.com/buildkite/cleanroom), [Brood Box](https://github.com/stacklok/brood-box), [microsandbox](https://github.com/superradcompany/microsandbox), [BoxLite](https://github.com/boxlite-ai/boxlite), [Matchlock](https://github.com/jingkaihe/matchlock), [Shuru](https://github.com/superhq-ai/shuru), [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | Evaluate separately for developer workstations, where repo-scoped egress, host-side credentials, and post-run diff review matter more than K8s CRDs. |

Recommended Kubernetes shape:

1. Run agent APIs, auth, billing, policy, and observability as regular Pods.
2. Allocate execution sandboxes through a `Sandbox` CRD or an equivalent
   platform API. For a dedicated integrated cluster, evaluate K8E as a
   distribution that supplies this API surface together with warm pools,
   networking, and runtime integration.
3. Select `RuntimeClass` by risk: `runsc`/gVisor for dense CPU-only tasks,
   Kata for high-risk or GPU-capable tenants, and dedicated VM/microVM pools
   for compliance-heavy workloads.
4. Keep sandboxes zero-secret and short-lived; route LLM, storage, and
   external API credentials through a control-plane proxy. OpenKruise Agents
   v0.6.0 implements that proxy path with `tokenTransformation` on the egress
   gateway, resolving a Kubernetes Secret per request.

The July 2026 CNCF article
<a href="https://www.cncf.io/blog/2026/07/07/why-sandboxing-your-agent-is-not-enough/">
Why sandboxing your agent is not enough</a> frames the distinction clearly:
`agent-sandbox` makes agent execution secure and Kubernetes-native, while
`agent-substrate` targets density, efficiency, and operational scalability by
letting agents wake on invocation, run in shared worker pods, suspend when
idle, and resume later.

#### Container-based Sandboxing

Containers start in under 50ms (excluding image pull) by running only
namespace + cgroup setup and process initialization. While fast, they share
the host kernel, which is the primary security concern for untrusted agent
code.

#### Firecracker-based Sandboxing (e2b)

<a href="https://github.com/e2b-dev/e2b">`e2b`</a> is a widely adopted
open-source agent sandbox using Firecracker microVMs. Key design choices:

- **Template = snapshot**: The sandbox image is a serialized running VM
  (filesystem + all processes). Any new sandbox can resume from this snapshot
  in under 1 second (Intel: <8ms, AMD: <3ms), dramatically reducing
  effective cold start time
- **Image building**: Converts Dockerfile to ext4 rootfs — a multi-step
  process involving image extraction, provisioning inside a VM, then
  snapshotting
- **Scheduling**: Uses a lightweight best-of-k scheduler (not Kubernetes).
  Picks the k least-loaded nodes based on CPU, memory, and active sandbox
  count — well-suited for the short lifecycle, high-concurrency nature of
  agent workloads

```python
from e2b_code_interpreter import Sandbox

sbx = Sandbox.create()
sbx.beta_pause()          # Serialize to snapshot

same_sbx = sbx.connect()  # Resume from snapshot in <1s
```

#### Kata Containers-based Sandboxing (k7)

<a href="https://github.com/Katakate/k7">`k7`</a> and similar Kata-based
approaches use Kata Containers (with Firecracker VMM) to get strong VM
isolation while staying compatible with standard OCI container images.

- **Image building**: Just a regular Dockerfile — no ext4 conversion needed
- **Scheduling**: Integrates with Kubernetes or k3s natively
- **Tradeoff**: Kata's abstraction layer prevents direct use of Firecracker
  snapshots, so resume speed is slower than e2b

Kata is a better fit for teams already on Kubernetes who value OCI
compatibility over snapshot-based fast resume.

#### WASM/Python Subset (monty)

<a href="https://github.com/pydantic/monty">`monty`</a> is a WASM-based
Python-subset interpreter with 0.06ms cold start. However, it does not
support Python's `class` keyword, `sys` module, or most standard library
features, making it unsuitable for general agent workloads. Pyodide (full
CPython in WASM) is an alternative but has a very slow initial load time.

#### Unikernel (Unikraft)

Unikernels compile the application and a minimal kernel into a single image
running on hardware virtualization. They offer:

- Minimal attack surface (no unused kernel features, no shell)
- Millisecond-level startup
- Very small image sizes

<a href="https://unikraft.org/">`Unikraft`</a> added limited multi-process
support (via `vfork`+`execve`) in v0.19 (May 2025), which is a prerequisite
for Python compatibility. Browser Use uses Unikraft microVMs in production
for their Pattern 2 sandbox deployment.

The main remaining challenge for unikernels is Python ecosystem compatibility
— multi-process support is still maturing. As the ecosystem evolves,
unikernels represent a strong future option: near-VM security with a very
small footprint.

Reference: <a href="https://gaocegege.com/Blog/genai/unikernel-agent">Agent
sandbox 可能的选型以及 unikernel 的机会</a> (2026) by 高策 (gaocegege)

### Image Build and Distribution Optimization

For large agent images, image pulling is often the dominant latency source
— far larger than the container/VM startup itself. Traditional Docker pull
is sequential: download N gzip layers (~2 GiB/s), single-thread decompress
(~80 MiB/s), unpack to filesystem. An 8 GB image can take over a minute.

<a href="https://modal.com">Modal</a> addresses this with **lazy loading via
FUSE**: generate a placeholder filesystem tree from the image metadata, then
fetch file data only when accessed, following a priority chain:

1. In-memory cache
2. Local SSD
3. Same-zone cache server
4. Regional CDN
5. Object storage

Similar approaches include
<a href="https://github.com/containerd/stargz-snapshotter">estargz</a> and
<a href="https://github.com/dragonflydb/dragonfly">Dragonfly</a>, which use
chunk-level content-addressable storage to enable lazy loading.

### Kubernetes SIG Agent Sandbox

<a href="https://github.com/kubernetes-sigs/agent-sandbox">Agent Sandbox</a>
is a Kubernetes SIG project exploring secure execution environments for AI
agents and autonomous workloads.

#### Design Principles

1. **Multiple Isolation Layers**: Combine namespace, cgroup, seccomp, AppArmor
2. **Resource Quotas**: Enforce strict CPU, memory, network limits
3. **Time Limits**: Automatic termination of long-running agents
4. **Audit Logging**: Comprehensive tracking of agent actions

#### Example Use Cases

- Code interpreters for LLM agents (e.g., ChatGPT Code Interpreter)
- Autonomous workflow execution (e.g., function calling)
- Dynamic model deployment and testing
- Safe execution of user-provided inference code

### Agent Substrate

<a href="https://github.com/agent-substrate/substrate">Agent Substrate</a>
is a standalone Kubernetes-based runtime substrate for secure, efficient,
on-demand agent execution. It is not a sandbox boundary by itself; instead,
it complements projects such as Agent Sandbox and runtime technologies such
as gVisor or Kata Containers by decoupling the logical agent actor from the
worker pod that executes it.

#### Key Features

- **Invocation-based wake-up**: Agents do not need dedicated always-on pods.
- **Shared worker pools**: Many idle agents can share a smaller pool of
  execution workers.
- **Suspend and resume lifecycle**: Agents can pause when idle and resume on
  available capacity.
- **Sandbox-compatible execution**: Worker pods can still use Kubernetes
  sandbox runtimes such as gVisor or Kata Containers.

### GKE Agent Sandbox

<a href="https://cloud.google.com/blog/products/containers-kubernetes/agentic-ai-on-kubernetes-and-gke">
GKE Agent Sandbox</a> provides production-ready strong guardrails for agentic
AI on Kubernetes and GKE, combining gVisor sandboxing with advanced snapshot
capabilities.

#### Key Features

- **gVisor Integration**: User-space kernel for strong isolation of untrusted
  agent code
- **Container Snapshots**: Pre-warmed container images with initialized
  dependencies and runtime state
- **Fast Cold Starts**: Up to 90% improvement in cold start performance
  compared to traditional container startup
- **Security Boundaries**: Hardware-level isolation for multi-tenant AI agent
  workloads

#### Performance Benefits

- **Reduced Latency**: 90% faster cold starts enable near-instant agent
  execution
- **Resource Efficiency**: Snapshot reuse reduces redundant initialization
- **Scalability**: Rapid scale-out of agent workloads for high-concurrency
  scenarios
- **Cost Optimization**: Faster startup means more efficient resource
  utilization

### OpenKruise Agents

<a href="https://github.com/openkruise/agents">OpenKruise Agents</a> v0.6.0
(announced 2026-10-07) is a Kubernetes workload controller for Agent Sandboxes
that also ships its data plane. `traffic-proxy` enforces L4 egress inside the
Pod; `sandbox-gateway` plus the Egress Policy Enforcer inspect HTTP, apply MCP
`tools/call` allowlists, and inject credentials from a Secret as the request
leaves the cluster. `PoolAutoscaler` sizes the warm pool.
`SandboxUpdateOps` can checkpoint the rootfs (`CheckpointRestore` does not
change the business image) and can upgrade paused sandboxes without leaving
them running. Idle pause, scheduled wake, and wake-on-traffic are configured
on `SandboxSet`.

Gateway policy covers gateway-routed traffic. Containers running as root or
with `NET_ADMIN` / `SYS_ADMIN` can bypass the in-pod ACL, so keep a
NetworkPolicy, host firewall, or cloud security group beside it. Full notes:
[OpenKruise Agents v0.6.0](../../agent-infra/sandbox-control-planes-zh.md).

### Projects and Resources

- <a href="https://github.com/kubernetes-sigs/agent-sandbox">Kubernetes SIG
  Agent Sandbox</a>
- <a href="https://github.com/openkruise/agents">OpenKruise Agents</a>:
  Sandbox lifecycle, L4/L7 policy, credential injection, warm-pool autoscaling,
  and pause/resume.
  <a href="../../agent-infra/sandbox-control-planes-zh.md">v0.6.0
  briefing</a>
- <a href="https://github.com/microsoft/mxc">Microsoft Execution Containers</a>
  and <a href="https://github.com/strands-agents/box">Strands Box</a>:
  local policy sandboxes announced 2026-10-07.
  <a href="../../agent-infra/sandbox-control-planes-zh.md">Comparison</a>
- ACK Agent Sandbox 容器版:
  <a href="../../agent-infra/sandbox-control-planes-zh.md">identity,
  baseline, and runtime briefing</a>
- <a href="https://github.com/agent-substrate/substrate">Agent Substrate</a>:
  Core runtime system for secure, efficient, on-demand agent execution on
  Kubernetes
- <a href="https://github.com/opensandbox-group/OpenSandbox">OpenSandbox</a>: General
  self-hosted sandbox API/SDK with Docker, Kubernetes, and secure runtime
  backends
- <a href="https://github.com/TencentCloud/CubeSandbox">CubeSandbox</a>:
  E2B-compatible KVM microVM sandbox service with Cube agent/runtime
  components
- <a href="https://github.com/e2b-dev/e2b">e2b</a>: Open-source Firecracker
  agent sandbox with snapshot-based fast resume
- <a href="https://github.com/daytonaio/daytona">Daytona</a>: Agent code
  execution platform with snapshots, SDKs, dashboard, and runner model
- <a href="https://github.com/Katakate/k7">k7</a>: Kata Containers-based
  agent sandbox with OCI image support
- <a href="https://github.com/containerd/nerdbox">containerd/nerdbox</a>:
  Experimental containerd VM sandbox runtime shim
- <a href="https://github.com/buildkite/cleanroom">Cleanroom</a> and
  <a href="https://github.com/stacklok/brood-box">Brood Box</a>: Local
  coding-agent microVM sandboxes focused on repo policy, egress, credentials,
  and change review
- <a href="https://github.com/anthropics/sandbox-runtime">Anthropic Sandbox
  Runtime</a> (`srt`): OS-level filesystem and network restrictions for
  arbitrary processes, using Seatbelt, bubblewrap, or Windows Filtering
  Platform, without a container or VM
- <a href="https://unikraft.org/">Unikraft</a>: Unikernel framework with
  multi-process support (v0.19+)
- <a href="https://www.cncf.io/blog/2026/07/07/why-sandboxing-your-agent-is-not-enough/">
  CNCF: Why sandboxing your agent is not enough</a>
- <a href="https://github.com/pydantic/monty">monty</a>: WASM Python-subset
  interpreter for ultra-fast cold starts
- <a href="https://cloud.google.com/blog/products/containers-kubernetes/agentic-ai-on-kubernetes-and-gke">
  GKE Agent Sandbox: Strong Guardrails for Agentic AI</a>
- <a href="https://browser-use.com/posts/two-ways-to-sandbox-agents">
  Browser Use: Building Secure, Scalable Agent Sandbox Infrastructure</a>
- <a href="https://gaocegege.com/Blog/genai/unikernel-agent">高策: Agent
  sandbox 可能的选型以及 unikernel 的机会</a>

## 7. Checkpoint and Restore

Checkpoint/Restore allows saving and restoring the complete state of running
containers, enabling workload migration, fault tolerance, and efficient
resource utilization. This is particularly relevant for AI workloads using GPUs,
where checkpoint/restore can enable efficient resource utilization and fault
tolerance for long-running training jobs.

### Kubernetes Working Group

The Kubernetes community has active working groups focused on checkpoint/restore
capabilities:

- <a href="https://github.com/kubernetes/community/blob/master/wg-batch/README.md">
  Kubernetes WG Batch</a>: Coordinates batch workload features including
  checkpoint/restore for training jobs
- <a href="https://kccnceu2025.sched.com/event/1tx7i">KubeCon EU 2025:
  Checkpoint/Restore in Kubernetes</a>: Community discussion on GPU
  checkpoint/restore scenarios

### CRIU (Checkpoint/Restore In Userspace)

<a href="https://github.com/checkpoint-restore/criu">CRIU</a> is the core
technology for checkpointing Linux processes.

#### How It Works

1. **Checkpoint**: Freeze process, dump memory, file descriptors, and state
2. **Storage**: Serialize state to filesystem or object storage
3. **Restore**: Recreate process with exact same state on same/different host

#### GPU Plugin Architecture

CRIU supports GPU checkpoint/restore through a plugin architecture:

- <a href="https://github.com/checkpoint-restore/criu/tree/criu-dev/plugins">
  CRIU Plugins</a>: Extensible plugin system for device-specific checkpointing
- **CUDA Plugin**: Handles NVIDIA GPU state and CUDA contexts
- **AMD GPU Plugin**: Handles AMD GPU state via AMDGPU driver

### GPU Checkpoint/Restore Support

GPU checkpoint/restore is critical for AI workloads, enabling efficient
resource utilization and fault tolerance for long-running training jobs.

#### NVIDIA CUDA Checkpoint

<a href="https://github.com/NVIDIA/cuda-checkpoint">NVIDIA cuda-checkpoint</a>
is a utility for checkpointing CUDA applications, built on top of CRIU.

**Key Features:**

- **CUDA Context Preservation**: Saves GPU memory, CUDA streams, and contexts
- **Driver Compatibility**: Requires CUDA driver version 550 or higher
- **Application Transparency**: Minimal code changes required for checkpointing
- **Multi-GPU Support**: Handles applications using multiple GPUs

**Requirements:**

- NVIDIA GPU driver 550+
- CRIU with CUDA plugin support
- Compatible container runtime (containerd, CRI-O)

**Use Cases for AI:**

- **Training Checkpoints**: Save training state across preemptions
- **Model Migration**: Move running inference workloads between nodes
- **Fault Tolerance**: Resume training after hardware failures
- **Cost Optimization**: Migrate to spot/preemptible GPU instances

#### PyTorch Support

PyTorch applications can benefit from GPU checkpoint/restore:

- <a href="https://developer.nvidia.com/blog/checkpointing-cuda-applications-with-criu/">
  NVIDIA Blog: Checkpointing CUDA Applications with CRIU</a>: Technical
  overview of PyTorch checkpoint/restore
- <a href="https://github.com/NVIDIA/cuda-checkpoint/issues/4">PyTorch
  Support Discussion</a>: Community discussion and implementation details

**Integration Pattern:**

```python
# PyTorch training with checkpoint-friendly patterns
import torch

def train_with_checkpointing():
    model = MyModel().cuda()
    optimizer = torch.optim.Adam(model.parameters())
    
    # Training loop designed for checkpoint/restore
    for epoch in range(num_epochs):
        # Regular PyTorch training
        loss = train_epoch(model, optimizer)
        
        # Application-level checkpoint (model weights)
        torch.save({
            'epoch': epoch,
            'model_state': model.state_dict(),
            'optimizer_state': optimizer.state_dict(),
        }, f'checkpoint_{epoch}.pt')
        
        # CRIU can checkpoint at this point with full CUDA state
```

#### AMD GPU Support

AMD GPU checkpoint/restore is supported through CRIU plugins:

- **AMDGPU Plugin**: Part of CRIU plugin ecosystem
- **ROCm Compatibility**: Works with AMD ROCm stack
- **Driver Requirements**: Requires compatible AMDGPU driver version

**Combined CUDA + AMDGPU Support:**

The CRIU plugin architecture enables checkpoint/restore for heterogeneous
GPU environments:

- NVIDIA GPUs via cuda-checkpoint
- AMD GPUs via AMDGPU plugin
- Mixed GPU deployments in the same Kubernetes cluster

### Kubernetes Integration

Checkpoint/Restore support in Kubernetes:

- **Forensic Container Checkpointing (KEP-2008)**: Alpha in v1.25
- **CRI Support**: Container runtime must implement checkpoint APIs
- **CSI Integration**: Store checkpoints in persistent volumes

#### Example Usage

```bash
# Checkpoint a container using crictl
crictl checkpoint <container-id> <checkpoint-name>

# Restore from checkpoint
crictl restore <checkpoint-name> <pod-id>
```

### AI Workload Benefits

#### Training Checkpoints

- **Fault Tolerance**: Resume training after node failures
- **Cost Optimization**: Migrate to spot/preemptible instances
- **Experimentation**: Save/restore model states for A/B testing

#### Inference Checkpoints

- **Fast Warmup**: Pre-warmed model caches and GPU state
- **Migration**: Move inference workloads across regions
- **Scaling**: Rapid scale-out with checkpointed replicas
- **Dynamo Snapshot**: Production-oriented path that wires CRIU +
  `cuda-checkpoint` into Dynamo’s operator (`DynamoCheckpoint` /
  `DynamoGraphDeployment.checkpoint`) for ~10 s warm restore vs ~1 min cold
  start. See
  [Dynamo Snapshot (Checkpoint / Restore)](../inference/model-lifecycle.md#dynamo-snapshot-checkpoint--restore)
  and
  [upstream snapshot docs](https://github.com/ai-dynamo/dynamo/blob/v1.0.0/docs/kubernetes/snapshot.md).
  For application-level sleep/wake on shared GPU pools (not process CRIU), see
  [llm-d Fast Model Actuation](../inference/model-lifecycle.md#llm-d-fast-model-actuation).

### Implementation Considerations

```yaml
# Example: Checkpoint-friendly Pod configuration
apiVersion: v1
kind: Pod
metadata:
  name: checkpointable-training
  annotations:
    checkpoint.kubernetes.io/enabled: "true"
spec:
  restartPolicy: Never  # Required for forensic checkpointing
  containers:
  - name: trainer
    image: pytorch/pytorch:latest
    volumeMounts:
    - name: checkpoint-storage
      mountPath: /checkpoints
  volumes:
  - name: checkpoint-storage
    persistentVolumeClaim:
      claimName: training-checkpoints
```

### Challenges for GPU Workloads

GPU checkpoint/restore presents unique challenges, but recent advances have
made it more practical:

- **GPU State Complexity**: CUDA contexts, device memory, and driver state
  - **Solution**: NVIDIA cuda-checkpoint (driver 550+) and CRIU plugins handle
    this automatically
- **Driver Compatibility**: Restore requires same GPU driver version
  - **Mitigation**: Container images with pinned driver versions, driver
    version matching in scheduler
- **Large State Size**: Models with billions of parameters create large
  checkpoint files
  - **Optimization**: Incremental checkpointing, compression, and fast storage
    (NVMe, object storage)
- **Cross-Vendor Support**: Different checkpoint formats for NVIDIA vs AMD
  - **Progress**: CRIU plugin architecture enables unified interface for
    NVIDIA (cuda-checkpoint) and AMD (AMDGPU plugin)

### Projects and Resources

- <a href="https://github.com/checkpoint-restore/criu">CRIU project repository</a>
- <a href="https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2008-forensic-container-checkpointing">
  Kubernetes KEP-2008: Forensic Container Checkpointing</a>
- <a href="https://github.com/NVIDIA/cuda-checkpoint">NVIDIA cuda-checkpoint</a>:
  GPU checkpoint/restore utility for CUDA applications (driver 550+)
- <a href="https://github.com/ai-dynamo/dynamo/blob/v1.0.0/docs/kubernetes/snapshot.md">
  Dynamo Snapshot</a>: CRIU + cuda-checkpoint for fast inference worker restore
- <a href="https://developer.nvidia.com/blog/nvidia-dynamo-snapshot-fast-startup-for-inference-workloads-on-kubernetes/">
  NVIDIA Blog: Dynamo Snapshot fast startup</a>
- <a href="https://github.com/checkpoint-restore/criu/tree/criu-dev/plugins">
  CRIU Plugins</a>: Plugin architecture for CUDA and AMDGPU support
- <a href="https://developer.nvidia.com/blog/checkpointing-cuda-applications-with-criu/">
  NVIDIA Blog: Checkpointing CUDA Applications with CRIU</a>
- <a href="https://github.com/NVIDIA/cuda-checkpoint/issues/4">PyTorch
  Checkpoint/Restore Support</a>: Community discussion and implementation
- <a href="https://kccnceu2025.sched.com/event/1tx7i">KubeCon EU 2025:
  Checkpoint/Restore in Kubernetes</a>: GPU checkpoint/restore scenarios
- <a href="https://github.com/kubernetes/community/blob/master/wg-batch/README.md">
  Kubernetes WG Batch</a>: Batch workload features including checkpoint/restore

## Best Practices for AI Workload Isolation

### Multi-Layer Defense

Combine multiple isolation mechanisms:

1. **Base Layer**: cgroups + namespace isolation
2. **Security Layer**: SecurityContext + Pod Security Standards
3. **Enhanced Layer**: User namespaces + rootless (where applicable)
4. **Strong Layer**: VM-based isolation (Kata) for untrusted code

### Workload Categorization

Match isolation strength to threat model:

| Workload Type | Isolation Level | Recommended Approach |
| --------------- | ---------------- | --------------------- |
| Trusted Internal Training | Standard | cgroups + SecurityContext |
| Multi-Tenant Inference | Enhanced | + User namespaces |
| External User Code | Strong | Kata Containers + Agent Sandbox |
| GPU-Accelerated Agent Code | Strong | Kata/KubeVirt boundary + full GPU, MIG, or vGPU |
| Sensitive Data Processing | Maximum | Kata + Encryption + Net Policy |

### Performance vs Security Trade-offs

- **Training**: Prioritize performance, accept standard isolation
- **Inference**: Balance latency requirements with security needs
- **Agent Execution**: Maximize security, accept performance overhead

## Monitoring and Observability

Track isolation effectiveness:

- **Resource Usage**: Monitor cgroup metrics for limit enforcement
- **Security Events**: Audit logs for privilege escalation attempts
- **Performance Impact**: Measure overhead of isolation mechanisms
- **Isolation Violations**: Alert on namespace or capability breaches

### Tools

- <a href="https://github.com/falcosecurity/falco">Falco</a>: Runtime
  security monitoring
- <a href="https://github.com/aquasecurity/tracee">Tracee</a>: eBPF-based
  security observability
- <a href="https://github.com/cilium/tetragon">Tetragon</a>: eBPF-based
  security observability and enforcement

## Future Directions

### Emerging Technologies

- **Confidential Computing**: SGX, SEV, TDX for encrypted memory
- **WebAssembly**: Lightweight sandboxing for agent code
- **eBPF-based Isolation**: Fine-grained syscall filtering and enforcement
- **AI-Specific Isolation**: Model watermarking, inference-time security

### Kubernetes Enhancements

- **Mature User Namespaces**: Broader runtime support and stability
- **GPU Checkpoint/Restore**: Production-ready support for GPU state migration
  with NVIDIA cuda-checkpoint (driver 550+) and AMD AMDGPU plugin integration
- **Agent Security Policies**: Purpose-built primitives for AI agents
- **Zero-Trust Networking**: Service mesh integration for AI workloads

## References

- <a href="https://kubernetes.io/docs/concepts/security/">Kubernetes
  Security Documentation</a>
- <a href="https://github.com/kubernetes/community/blob/master/wg-batch/README.md">
  Kubernetes WG Batch</a>
- <a href="https://github.com/kubernetes/community/blob/master/wg-device-management/README.md">
  Kubernetes WG Device Management</a>
- <a href="https://www.cncf.io/blog/2022/11/09/multi-tenancy-in-kubernetes-implementation-and-optimization/">
  CNCF: Multi-tenancy in Kubernetes: implementation and optimization</a>
- <a href="https://kubernetes.io/blog/2023/03/10/forensic-container-analysis/">
  Kubernetes Blog: Forensic container analysis</a>

---

*This document covers isolation mechanisms for AI workloads in cloud-native
environments. As technologies evolve, best practices and tooling will continue
to mature.*
