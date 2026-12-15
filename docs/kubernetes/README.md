---
status: Active
maintainer: pacoxu
last_updated: 2026-12-14
tags: kubernetes, ai-infrastructure, scheduling, resource-management, topology-aware-scheduling
canonical_path: docs/kubernetes/README.md
---

# Kubernetes for AI Infrastructure

Comprehensive guides for running AI workloads on Kubernetes, covering
container lifecycle, scheduling optimization, resource management, and
workload isolation.

## AI/ML SIGs and Working Groups

This 10 December 2026 snapshot shows which Special Interest Groups (SIGs)
and Working Groups (WGs) support AI/ML workloads, and where the work of
four archived WGs continues.

![Kubernetes AI/ML SIGs, active WGs, and archived WG successors](../../diagrams/kubernetes-ai-ml-sigs-wgs.png)

[Editable SVG](../../diagrams/kubernetes-ai-ml-sigs-wgs.svg)

## Learning Path

### Getting Started

- **[Kubernetes Learning Plan](./learning-plan.md)**: Structured 3-phase
  approach covering Docker basics, core Kubernetes concepts, and cloud-native
  ecosystem tools

### Core Concepts

- **[Pod Lifecycle](./pod-lifecycle.md)**: Understanding pod creation,
  scheduling, startup, and termination flows with detailed diagrams
- **[Pod Startup Speed Optimization](./pod-startup-speed.md)**: Strategies
  for accelerating pod startup including image optimization, scheduling
  improvements, and GPU workload considerations
- **[GPU Pod Cold Start](./gpu-pod-cold-start.md)**: Strategies to minimize
  cold-start latency for GPU Pods, with an editable startup critical-path
  diagram

### Advanced Topics

#### Scheduling and Resource Management

- **[Scheduling Optimization](./scheduling-optimization.md)**: Comprehensive
  guide covering high-throughput scheduling, multi-scheduler patterns,
  native workload-aware scheduling, gang scheduling, topology-aware
  scheduling, load balancing, and descheduling strategies
- **[LWS High-Priority KEP Learning Path](./lws-keps-learning-path.md)**:
  Structured reading path for subgroup topology, startup ordering, per-replica
  gang scheduling, worker resizing, and DisaggregatedSet orchestration
- **[TAS Validation Report](./tas-validation.md)**: Topology-aware scheduling
  validation plan, A/B experiment checklist, strategy matrix, and next-stage
  decision gates for AI workloads
- **[Swap Memory Management](./swap-memory-management.md)**: Practical guide to
  kubelet swap behaviors (`NoSwap`/`LimitedSwap`), observability, and memory
  pressure tuning in Kubernetes
- **[Dynamic Resource Allocation (DRA)](./dra.md)**: Flexible device
  allocation with structured parameters and topology awareness
- **[DRA Driver Feature Matrix](./dra-driver-feature-matrix.md)**: Public DRA
  implementation ecosystem mapped to explicit Beta / GA feature signals,
  active WIP, and current public gaps
- **[DRA Performance Testing](./dra-performance-testing.md)**: Testing
  strategies, metrics, and infrastructure used to validate DRA performance and
  scalability
- **[DRA + Kueue KWOK-only PoC](./dra-kueue-kwok-poc.md)**: Reproducible
  Kubernetes 1.36 control-plane baseline for DRA allocation, Kueue admission,
  borrowing, reclaim, failure recovery, and scale
- **[DRA + Kueue KWOK-only Results](./dra-kueue-kwok-results.md)**: Three-round
  acceptance contract, result status, failure attribution, and MultiKueue
  consumer boundary
- **[NVIDIA GPU Operator](./nvidia-gpu-operator.md)**: Automated GPU driver
  installation, device plugin deployment, DRA driver integration, and GPU
  monitoring with DCGM
- **[HAMi / MIG / GPU Sharing](./hami-gpu-sharing.md)**: Systematic guide to
  GPU partition, time-sharing, and isolation — HAMi, MIG, MPS, vGPU, DRA
  selection matrices, dynamic MIG trade-offs, and queue integration
- **[NVIDIA AI Cluster Runtime (AICR)](./nvidia-aicr.md)**: CLI tooling for
  generating optimized, validated, and reproducible GPU-accelerated Kubernetes
  cluster recipes across EKS, GKE, and self-managed clusters
- **[GPU Fault Detection and Self-Healing](./gpu-fault-detection.md)**:
  Comprehensive guide to detecting, diagnosing, and automatically recovering
  from GPU failures with DCGM, Node Problem Detector, and progressive
  remediation strategies
- **[Node Resource Interface (NRI)](./nri.md)**: Fine-grained container
  resource management at the runtime level
- **[Kubernetes v1.37 DRA and WAS Release Notes](./sig-release/v1.37/release.md)**:
  AI-infrastructure-focused review of DRA migration and device management,
  Workload-Aware Scheduling Beta, feature gates, and upgrade risks
- **[Kubernetes v1.36 Release Article (Chinese)](./sig-release/v1.36/release.md)**:
  Release-day walkthrough of v1.36 themes, DRA updates, and Workload-Aware
  Scheduling progress
- **[Kubernetes v1.36 AI Infra Highlights](./v1.36-ai-infra-highlights.md)**:
  Curated v1.36 release signals focused on AI infrastructure relevance,
  upgrade risks, and recommended actions

#### Workload Isolation

- **[Isolation Guide](./isolation.md)**: Comprehensive coverage of workload
  isolation techniques including tenant clusters (vCluster), cgroups, security contexts, user namespaces,
  VM-based isolation (Kata Containers, gVisor), and checkpoint/restore for
  AI workloads
- **[Kubernetes v1.38 Agent Execution Environment (Chinese)](../blog/2026-11-26/2026-11-26-kubernetes-v1.38-agent-execution-environment_zh.md)**:
  Dynamic Containers, node-local volumes, Pod-level resources, authorization
  guardrails, control-plane scaling, and Volcano AgentCube

#### GPU Networking and Data Path

Use [Multus CNI](https://github.com/k8snetworkplumbingwg/multus-cni) when training or disaggregated
inference Pods need both a service network and an SR-IOV or RDMA interface. The primary CNI provides
cluster connectivity; Multus attaches the additional interface. It does not configure RDMA or isolate
tenant traffic on that interface.

#### Scalability and Large-Scale Clusters

- **[Large-Scale Clusters](./large-scale-clusters.md)**: Technologies and
  architectural patterns for running massive Kubernetes clusters (130,000+
  nodes), including Consistent Reads from Cache (KEP-2340), Snapshottable
  API Server Cache (KEP-4988), DRANET, Spanner, and Lustre distributed
  file system

#### Adjacent AI Factory Platform Dependencies

These components matter to a complete AI factory but are not central learning
tracks for GPU scheduling or model execution, so they are kept as a concise
integration checklist:

- **Bare-metal capacity lifecycle**:
  [Metal3](https://github.com/metal3-io/baremetal-operator) /
  [Ironic](https://docs.openstack.org/ironic/latest/),
  [Tinkerbell](https://github.com/tinkerbell/tinkerbell), and
  [NetBox](https://github.com/netbox-community/netbox) cover provisioning,
  hardware workflows, inventory, and IPAM.
  [vMetal](https://www.vcluster.com/docs) is a vCluster product-stack
  integration in this space, not a separate core Kubernetes primitive.
- **Storage**: [Rook](https://github.com/rook/rook) can operate Ceph-backed
  storage for datasets and checkpoints; keep parallel filesystem and object
  storage selection workload-driven.
- **Secrets and supply chain**: [OpenBao](https://github.com/openbao/openbao),
  [External Secrets Operator](https://github.com/external-secrets/external-secrets),
  and [Trivy](https://github.com/aquasecurity/trivy) are general platform
  security dependencies rather than AI-specific runtimes.
- **Logs and self-service**:
  [VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaLogs) is one
  replaceable log backend, while [OpenTofu](https://github.com/opentofu/opentofu)
  can participate in API-driven infrastructure provisioning. Neither belongs
  in the inference-engine landscape.

## Quick Reference

### For Scheduling Engineers

1. Start with [Scheduling Optimization](./scheduling-optimization.md) for
   production patterns
2. Use the [LWS KEP Learning Path](./lws-keps-learning-path.md) for
   leader-worker, subgroup, gang, and multi-role workload semantics
3. Review [TAS Validation](./tas-validation.md) when evaluating topology-aware
   scheduling for training, inference, or `GPU + NIC` workloads
4. Review [DRA](./dra.md), [NVIDIA GPU Operator](./nvidia-gpu-operator.md),
   and [HAMi / GPU Sharing](./hami-gpu-sharing.md) for GPU resource management
5. Explore [NRI](./nri.md) for fine-grained container control
6. Understand [Pod Lifecycle](./pod-lifecycle.md) for debugging
7. Use [Swap Memory Management](./swap-memory-management.md) when tuning
   kubelet behavior under memory pressure
8. Review [Kubernetes v1.37 DRA and WAS Release Notes](./sig-release/v1.37/release.md)
   before testing native PodGroup scheduling or DRA-backed extended resources

### For Platform Engineers

1. Begin with [Kubernetes Learning Plan](./learning-plan.md) for foundational
   knowledge
2. Study [Pod Startup Speed](./pod-startup-speed.md) for performance
   optimization
3. Implement [Isolation techniques](./isolation.md) for security and
   multi-tenancy
4. Use Multus with SR-IOV / RDMA only when workloads require a separate GPU
   data path; keep the service network and tenant policy path explicit

### For AI/ML Engineers

1. Focus on [Scheduling Optimization](./scheduling-optimization.md) for
   GPU workloads
2. Review [NVIDIA GPU Operator](./nvidia-gpu-operator.md) for GPU setup and
   monitoring
3. Use [HAMi / MIG / GPU Sharing](./hami-gpu-sharing.md) when choosing between
   full GPUs, MIG, time-slicing, MPS, vGPU, HAMi, and DRA-backed devices
4. Use [NVIDIA AICR](./nvidia-aicr.md) for validated, reproducible cluster
   recipes on EKS, GKE, or self-managed clusters
5. Study [GPU Fault Detection](./gpu-fault-detection.md) for production
   reliability and automated recovery
6. Study [Isolation Guide](./isolation.md) for checkpoint/restore
7. Understand [DRA](./dra.md) for complex device requirements

## Related Topics

- **Training**: See [Training Guide](../training/README.md) for distributed
  training, fault tolerance, and ML pipelines
- **Inference**: See [Inference Guide](../inference/README.md) for LLM
  serving and optimization

## Contributing

Contributions to Kubernetes-related documentation are welcome! Please ensure:

- Technical accuracy with official Kubernetes documentation
- Practical examples and production scenarios
- Links to relevant KEPs and community proposals
- Conference talks and learning resources

---

**Note**: This is a learning repository. Some content may be generated or
summarized. Please verify with official documentation before using in
production.
