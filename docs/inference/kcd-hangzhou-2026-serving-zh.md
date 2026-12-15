---
status: Active
maintainer: pacoxu
date: 2026-12-08
last_updated: 2026-12-08
tags: kcd-hangzhou, inference, vllm, sglang, aibrix, llm-d, dynamo, checkpoint-restore, kv-cache, pd-disaggregation, lora, dragonfly, nydus
canonical_path: docs/inference/kcd-hangzhou-2026-serving-zh.md
source_urls:
  - https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving
  - https://github.com/dragonflyoss/dragonfly
  - https://github.com/dragonflyoss/nydus
  - https://github.com/vllm-project/vllm
  - https://github.com/vllm-project/aibrix
  - https://github.com/ovg-project/kvcached
  - https://github.com/sgl-project/rbg
  - https://github.com/kvcache-ai/Mooncake
  - https://llm-d.ai/docs/operations/disaggregation/safe-rollouts
  - https://github.com/llm-d/llm-d
  - https://github.com/MooreThreads/vllm-musa
  - https://github.com/ai-dynamo/dynamo
  - https://github.com/checkpoint-restore/kubernetes
  - https://github.com/NVIDIA/cuda-checkpoint
  - https://github.com/checkpoint-restore/criu
---

# KCD Hangzhou 2026：AI Infra & LLM Serving 专场纪要

> 本文部分内容由 AI 辅助整理，基于 KCD Hangzhou 2026（2026-11-28）"AI Infra & LLM Serving"
> 专场 8 场演讲的幻灯片提炼。文中数字均为讲者自报（多为单次测量或厂商内部结果），
> 已尽量标注测试条件；使用前请对照幻灯片原文和上游仓库核实，不要直接当作生产 SLA。

## 先说结论

1. **"状态感知"正在取代"设备感知"成为多模型密度优化的主线。** AIBrix 的 `ModelClaim`
   （Serving-04）、阿里云的 Fast Model Actuation（Serving-02）都把"模型实例"从"GPU Pod"
   解耦出来，用 GPU Ledger / FMA Controller 做跨模型的显存承诺记账，而不是停留在时间片、
   MPS、MIG 这类纯设备层共享。

2. **Sleep/Wake 和进程级 Checkpoint/Restore 正在收敛成一个连续谱系，而不是互斥方案。**
   vLLM Sleep Mode（Serving-02、04）解决"同进程内换模型"，NVIDIA Dynamo Snapshot
   （Serving-08）解决"新 Pod 复用已预热进程"，Kubernetes KEP-5823/KEP-6274
   （Serving-08）在往"声明式、可调度、可授权"的方向把后者原生化。三者的共同取舍是
   "恢复的代价要小于冷启动，但正确性校验（Ready/身份/KV 有效性）不能省"。

3. **混合架构模型把 KV Cache 管理从"同构可切分"变成"异构按组复用"。** GLM-5.3-Flash
   （Serving-03）的线性注意力状态（KDA）与稀疏 MLA 的 KV 必须共享同一个 packed buffer
   和统一 page size；这类"固定大小状态 + 随 token 增长"混合 cache 的设计思路，会反过来
   影响前缀缓存（如何给状态型层做"边界快照"）和 PD 分离（两端 layout 必须一致）。

4. **P/D 分离把"滚动升级"和"路由"都变成了需要感知 KV/拓扑状态的问题。** vivo
   （Serving-06）强调升级的最小单元是"完整通信组"而非单个 Pod，且必须做版本隔离路由；
   摩尔线程（Serving-07）证明 KV 感知路由和 P/D 的引擎契约（`/metrics`、KV events、
   `kv_transfer_params`）与硬件平台无关，llm-d 的集群级调度能力可以"免费"搬到国产 GPU 上。

5. **"开源可复现"与"厂商内部实现"在同一张 PPT 里经常混在一起，需要逐项分辨。**
   本场 8 个议题里，vLLM/llm-d/AIBrix/Dragonfly/Nydus/kvcached/RBG/Mooncake 相关的核心能力
   多数已开源或有公开 PR；而 FMA Controller（阿里云）、Hook Executor（vivo，slides 明确
   标注"拟实现"）、vLLM-MUSA 的补丁治理细节（摩尔线程）目前仍是厂商侧实现或演进路线，
   没有给出仓库地址或合入状态。

6. **硬件插件化（vLLM Hardware-Pluggable RFC #11162）让新硬件"免费"获得上层能力，
   但代价是必须把修复持续回馈上游。** 摩尔线程的"CUDA-alike + 修复下沉"方法论
   （Serving-07）具体量化了这个代价：212 个构建期补丁里只剩 1 个与 Mooncake 相关、
   8 个 import-time 补丁、0 个待 backport，说明长期维护私有补丁的成本是可以被摊销掉的。

## 议题速览

| ID | 讲者与公司 | 主题 | 一句话结论 | 落点文档 |
| --- | --- | --- | --- | --- |
| [Serving-01](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/01-Dragonfly%20%2B%20Nydus%20v3%EF%BC%9A%E9%9D%A2%E5%90%91%20SWE-bench%E3%80%81Agent%20Sandbox%20%E4%B8%8E%20AI%20%E6%8E%A8%E7%90%86%E7%9A%84%E9%95%9C%E5%83%8F%E5%8A%A0%E9%80%9F%E5%AE%9E%E8%B7%B5.pptx) | 戚文博、严松（字节跳动） | Dragonfly + Nydus V3 镜像加速 | Nydus V3 基于内核原生 EROFS 重建格式，配合 Dragonfly P2P 和 Ondemand Layer，PyTorch 大镜像启动从 41.2s 降到 9.4s | [model-distribution-stack.md](./model-distribution-stack.md) |
| [Serving-02](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/02-%E4%BB%8E%E5%86%B7%E5%90%AF%E5%8A%A8%E5%88%B0%E7%83%AD%E5%88%87%E6%8D%A2%EF%BC%9AKubernetes%E4%B8%8A%E5%A4%9A%E6%A8%A1%E5%9E%8BLLM%E6%8E%A8%E7%90%86%E7%9A%84%E6%A8%A1%E5%9E%8B%E5%BF%AB%E9%80%9F%E6%BF%80%E6%B4%BB.pptx) | 霍智鑫、尹航（阿里云） | Fast Model Actuation 热切换 | 常驻 GPU Worker 在模型间热切换，避开 Pod 创建和重编译，FMA Controller + CRD + EPP 统一调度 | [model-lifecycle.md](./model-lifecycle.md) |
| [Serving-03](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/03-vLLM%20x%20GLM%20%E6%A8%A1%E5%9E%8B%E9%80%82%E9%85%8D%E4%B8%8E%E4%BC%98%E5%8C%96.pptx) | Jared Wen（Inferact）、Chauncey Jiang（DaoCloud） | GLM-5.3-Flash 在 vLLM 上的适配与优化 | 线性注意力 + 稀疏 MLA 混合架构，Hybrid KV Cache + Specialized Decode，低并发 ITL 降 43% | [model-architectures.md](./model-architectures.md) |
| [Serving-04](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/04-%E4%B8%80%E5%BC%A0%20GPU%20%E8%B7%91%20N%20%E4%B8%AA%E6%A8%A1%E5%9E%8B_%20AIBrix%20%E9%9D%A2%E5%90%91%E9%95%BF%E5%B0%BE%E6%8E%A8%E7%90%86%E7%9A%84%E9%AB%98%E5%AF%86%E5%BA%A6%E9%83%A8%E7%BD%B2%E5%AE%9E%E8%B7%B5.pptx) | CYJiang（摩尔线程）、毛希（字节跳动） | AIBrix ModelClaim 高密度部署 | 新增 `ModelClaim` CRD 把模型实例从 GPU Pod 解耦，结合 kvcached 做跨进程 KV 按需映射 | [aibrix.md](./aibrix.md) |
| [Serving-05](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/05-%E5%BD%93%20LoRA%20%E4%B8%8D%E5%86%8D%E5%8F%AA%E6%98%AF%E4%BD%8E%E7%A7%A9%E7%9F%A9%E9%98%B5%EF%BC%9AvLLM%20%E5%88%86%E7%B1%BB%E6%A8%A1%E5%9E%8B%E9%80%82%E9%85%8D%E5%AE%9E%E8%B7%B5.pptx) | 周仁爽（DaoCloud） | vLLM 分类头 LoRA 适配 | 让 Multi-LoRA Adapter 中完整训练的分类头权重按请求路由，复用已有 `lora_shrink` kernel | [lora.md](./lora.md) |
| [Serving-06](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/06-%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1%E4%B8%8D%E5%81%9C%E6%9C%8D%E5%8D%87%E7%BA%A7%E6%8E%A2%E7%B4%A2.pptx) | 张荣（vivo） | P/D 分离推理不停服升级 | 版本隔离路由 + PreDelete 卡控摘流 + 批次指标验收三件套，最小升级单元是完整通信组 | [pd-disaggregation.md](./pd-disaggregation.md) |
| [Serving-07](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/07-%E5%BD%93%E4%BA%91%E5%8E%9F%E7%94%9F%E6%8E%A8%E7%90%86%E6%A0%88%E9%81%87%E4%B8%8A%E5%9B%BD%E4%BA%A7%20GPU%EF%BC%9Allm-d%20%C3%97%20vLLM-MUSA%20%E7%9A%84%20P_D%20%E5%88%86%E7%A6%BB%E4%B8%8E%20KV%20%E6%84%9F%E7%9F%A5%E8%B7%AF%E7%94%B1%E5%AE%9E%E8%B7%B5.pptx) | 叶晓冬、薛景智（摩尔线程） | llm-d x vLLM-MUSA 国产 GPU P/D 分离 | 硬件插件接入国产 GPU，复用 llm-d KV 感知路由，TTFT P50 降 32%，前缀命中率从 24% 升到 45% | [pd-disaggregation.md](./pd-disaggregation.md) |
| [Serving-08](https://github.com/cncf/presentations/blob/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving/08-%E8%AE%A9%E6%8E%A8%E7%90%86%E6%9C%8D%E5%8A%A1%E8%B7%B3%E8%BF%87%E5%86%B7%E5%90%AF%E5%8A%A8%EF%BC%9AKubernetes%20GPU%20%E6%A3%80%E6%9F%A5%E7%82%B9%E4%B8%8E%E6%81%A2%E5%A4%8D%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E6%8C%91%E6%88%98.pptx) | 范宝发、李越（DaoCloud） | Kubernetes GPU 检查点与恢复 | Dynamo Snapshot 验证了节点代理路径，KEP-2008→5823→6274 正把它变成 Pod 级原生能力 | [model-lifecycle.md](./model-lifecycle.md)、[pod-startup-speed.md](../kubernetes/pod-startup-speed.md) |

## 逐个议题

### Serving-01：Dragonfly + Nydus V3 镜像加速

**讲者与公司**：戚文博、严松（字节跳动，Dragonfly & Nydus Maintainers）。

**解决什么问题**：AI 时代镜像分发出现三个变化——训推镜像更大（31.4–48.5 GiB）、
SWE-Bench 这类任务镜像更多（SWE-rebench V2 共 32,079 个任务、20.8 TiB 制品）、
Agent Sandbox 启动更频繁且要求秒级就绪。传统 OCI 按层去重和按需加载已经不够用。

**核心做法**：

- Nydus V3 把镜像格式完全重建在 Linux 内核原生 EROFS（RAFS v7）之上，用
  **Chunk Group**（内容定义切分，按 BLAKE3 尾字节决定边界）做读取与去重单元。
- Dragonfly 的 Seed Peer 按 `task_id = digest(blob)` 做 P2P 分发，一次 miss 按
  `fetch_size` 窗口合并成一次 Range 请求，减少小请求数量。
- **Ondemand Layer**：首次挂载时记录启动期实际访问的 Chunk Group 顺序，之后再挂载时
  一次流式拉取并跳过已缓存项，把多次小 Range 请求变成一次顺序读，RTT 越高收益越大。
- **中心缓存去重**：Seed Peer 维护跨镜像的 Digest↔Chunk 表，不同镜像间共享的 Chunk
  只下载一次（slides 标注为"设计"，落地状态未说明）。

```text
OCI 镜像 --转换--> Nydus V3（EROFS）--Dragonfly P2P/Ondemand Layer--> runc / microVM
```

**关键数据**（均来自字节内部环境，硬件/并发未在 slides 标注）：

| 指标 | 数值 | 条件 |
| --- | --- | --- |
| PyTorch 镜像端到端启动 | 41.2s → 9.4s（-77%） | V2→V3+P2P+Ondemand Layer 逐项叠加 |
| 高 RTT（+50ms）链路启动 | 8.64s → 1.51s | Nydus V2 FUSE vs V3 fileio+Ondemand Layer |
| 12 万+ 镜像缓存总量（SWE-rebench-v2） | 71.7 TiB → 约 3 TiB（相对总大小去重率 96%） | OCI 按层去重为 20.8 TiB，作为中间对照 |
| 单块设备缓存占用 | 2.8G → 850 MiB | 同一镜像读取全量数据 |

**开源与链接**：`dragonflyoss/dragonfly`（CNCF Graduated）、`dragonflyoss/nydus`
（Dragonfly 子项目）。EROFS、BLAKE3、zstd/LZ4 均为开源组件；slides 未给出版本号或 PR。

**局限与待核实**：测试环境（节点配置、带宽、Registry 位置）未公开；"20.8 TiB"
在 slide 6 和 slide 21 两处语境不完全一致；中心缓存去重是否已落地、是否计入 3 TiB
结果不确定；Nydus V3 / Ondemand Layer 是否已 GA 没有版本号佐证。

### Serving-02：从冷启动到热切换（Fast Model Actuation）

**讲者与公司**：霍智鑫、尹航（阿里云，弹性计算-容器智算）。

**解决什么问题**：多模型 MaaS 平台里，每个模型一个独占 GPU 的常驻 Pod 会导致忙闲不均——
模型 A 忙、B 闲、C 因拿不到 GPU 而 Pending，且 Kubernetes 不会因为 B 没请求就把设备转给
C。完整冷启动链路（Pod 创建→镜像→CUDA Context→权重加载→Compile/Warmup→验证）在
8B/TP1 场景下实测：删除 Pod 到 Ready 约占 88%（百秒级），Ready 到首次推理成功约占 12%
（数十秒级），该比例仅适用于该配置。

**核心做法**：

- **三种"保留环境、换模型"的单机手段**：vLLM L1 Sleep/Wake（CuMemAllocator + CUDA
  VMM，权重 D2H/H2D，KV 丢弃重建）、常驻 Worker 的 Hot Swapping（Parked/Active 槽位
  切换）、权重 Snapshot Pool（pinned host 内存 + DMA 恢复，LRU 逐出）。
- CUDA Graph 三种策略（Reuse/Recapture-Full/Recapture-Selective/Lazy），不同策略对
  显存和就绪时间的取舍不同，slides 明确"不承诺固定收益"。
- **控制面 FMA**：两个 CRD（`InferenceServerProvider` 管常驻 Worker 池，
  `InferenceServer` 管模型分配状态机 desired→assigned→ready）；交接协议
  Withdraw→Drain→Activate→Verify→Publish，身份和 readiness 分开校验，验证失败保持
  不可路由。
- **扩缩两种模式**：Exact（HPA/KEDA 改 `spec.replicas`）与 Adaptive（EPP 按队列长度
  计算副本数，可缩到 0），scale-from-zero 由队列首项触发而非指标。

```text
Client → Gateway → EPP（Endpoint Picker）
Kubernetes CRDs ─ FMA Controller ─ Pool Reconciler / Service Reconciler
                                      ↓
                    GPU Worker（引擎 + 切换插件；Weights/Graphs/Snapshots）
```

**关键数据**（均为单次测量，不是延迟分布）：

| 场景 | 数值 | 条件 |
| --- | --- | --- |
| 热切换完整响应 | 2.55s | vLLM 0.22.0、TP1、Eager、Qwen3-0.6B→Qwen2.5-1.5B-Instruct，目标权重已准备 |
| EPP Endpoint Wait | 1.75s | 同上，从队列进入到 ready 端点 |
| 冷启动拆分（8B/TP1，三轮累计） | 删Pod→Ready 约88%、Ready→首次推理成功 约12% | 非五阶段归因，具体秒数未公开 |

**开源与链接**：vLLM Sleep/Wake（`vllm-project/vllm`，基线 commit `6f75cc7d`）、
SGLang、Ray、NIXL、Kubernetes HPA/KEDA/InferencePool-EPP 均为开源能力。阿里云侧的
FMA Controller、`fma.alibabacloud.com` CRD、独立切换插件 **slides 未说明是否开源**，
也没给出仓库地址。

**局限与待核实**：没有大模型/多卡/TP·PP·DP+EP 切换的耗时数字；不同实验用了不同
vLLM 版本（`6f75cc7d`、0.22.0、0.27.1），数字不可互相比较；FMA 是否与 llm-d FMA
（见下方"与本仓库已有内容的关系"）同源未说明。

### Serving-03：vLLM x GLM-5.3-Flash 模型适配与优化

**讲者与公司**：Jared Wen（Inferact）、Chauncey Jiang（DaoCloud）。

**解决什么问题**：GLM-5.3-Flash（320B/18B 激活）是线性注意力（KDA）与 NoPE 稀疏 MLA
以 3:1 混合、带多模态输入的 MoE 架构。Day-0 支持要让 kernel、cache、调度、前端
同时就绪；混合架构的两类层一类状态随 token 增长、一类状态固定大小，需要统一的
KV Cache 管理；低并发（1–64 token/step）场景瓶颈是 kernel 数量和同步延迟，不是 FLOPs。

**核心做法**：

- **Hybrid KV Cache 排布**：45 层分为 Attn group（MLA latent + Indexer K）、
  Tail group（kpool tail ring）、3 个 KDA group，所有 group 共享同一 buffer 和
  block stride（PR #57169），实现跨架构层的 block 复用。
- **长度分档选 prefill kernel**（PR #55738）：≤2K 退化为普通 FlashAttention MHA，
  2K–36K/64K 走 masked MHA，更长走稀疏 MQA——只改十几行代码，换来 3.5–8.5% TTFT 改进。
- **FlashKDA**（PR #55737）：把约 15 个 Triton kernel 融合成 1 个 CUDA kernel，单层
  prefill 延迟降至原来的 1/4–1/7。
- **KDA Prefill Checkpoint**（PR #56960）：在 FlashKDA 计算途中导出边界状态快照，
  避免为了保留前缀缓存而把 prefill 拆成两轮 forward。
- **Specialized Decode**（PR #63102）：opt-in 的专用 decode 执行器，只接管
  FULL CUDA graph、纯 decode、≤64 token 的步，用 PDL、Lamport all-reduce+mHC 融合、
  TP-partial 延迟 reduce 等手段减少 kernel 数量，不改动默认路径（stock）。

```text
45 层 = 1 Attn group(11×(Indexer K+MLA latent)) + 1 Tail group(11×kpool tail ring)
      + 3 KDA group(各约 11–12 层 KDA state)
      └─ 同一物理 block 可跨 group 复用
```

**关键数据**（均为 4×GB300、TP4 环境下的近似值或单项对照，非生产基准）：

| 指标 | 数值 | 条件 |
| --- | --- | --- |
| 吞吐 @150 tok/s/user | 5.1k → 23.2k tok/s/chip（4.6×） | 从曲线插值读取，非实测点 |
| 峰值交互性（TP4 c1） | 185 → 313 tok/s/user（1.7×） | day-1 commit 98ed0856f vs main a98247ab4 |
| Specialized Decode ITL（并发1，MTP3） | 5.15ms → 2.93ms（-43%） | GB300、TP4、8K输入/512输出、`--numa-bind` |
| FlashKDA 单层 prefill（8×2048） | 183µs → 49µs | Triton vs FlashKDA，TP4、prefix caching off |

**开源与链接**：全部为 `vllm-project/vllm` 上游 PR：#53906（Day-0）、#55736/#55737
（FlashKDA）、#55738（NoPE 稀疏 prefill）、#56960（KDA checkpoint）、#57169（packed
layout）、#63102（specialized decode）；`vllm-project/FlashKDA`；模型
`zai-org/GLM-5.3-Flash`。

**局限与待核实**：曲线值为插值近似，不是实测点；"约5周优化"没有逐项归因；
Specialized Decode 只支持 GB300（SM100）+ TP4 + FP8 KV + FULL CUDA graph，不支持
PP/DP/EP/CP/LoRA/sleep mode，数字不能外推到 Hopper 或 AMD；GLM-5.3 官方 4.44×/3.01×
KV/attention 优势数字来自 Z.ai，本次未独立验证。

### Serving-04：AIBrix ModelClaim 高密度部署

**讲者与公司**：CYJiang（摩尔线程）、毛希（字节跳动），均为 AIBrix 开发者。

**解决什么问题**：长尾推理场景里托管模型总量很大但任意时刻活跃模型很少，独占常驻浪费
GPU，纯 Scale-to-zero 冷启动分钟级延迟高；时间片/MPS/MIG/HAMi 等设备层共享不解决
"模型 A 空闲后 B 能不能多用显存、A 回来后这张卡还有没有空间醒过来"这类状态感知问题。

**核心做法**：

- 新增 **`ModelClaim` CRD**：声明模型身份、`podSelector`（选预部署的 Warm Pool）、
  以及每卡显存预算——`maximumFootprint`（权重/Graph/Workspace 等非 KV 开销上限）和
  `kvFloor`（KV Cache 保底值，非上限）。
- **GPU Ledger**：ModelClaim Controller 统一记账每张卡已承诺的 Footprint+KVFloor，
  避免超卖；放置决策读取各 Pod 的容量 Snapshot。
- **kvcached**（独立开源项目）：为每个 Engine 的 KV Cache 预留虚拟地址，物理页按需
  映射，与"KV Cache Offloading"（冷热搬迁）是不同层机制，可组合但本次示例只用前者。
- **动态 KV 分配**：各模型先留 KVFloor，剩余 Extra KV 按负载动态再分配，Sleep 时只
  保留 KVFloor、Wake 时重新平分。
- vLLM Sleep/Wake（Level-1）复用已有能力：排空在途请求后权重备份到 Host Memory、
  丢弃 KV，Wake 时恢复同一进程而非重建 Pod。

**关键数据**：

| 场景 | 数值 | 条件 |
| --- | --- | --- |
| 每卡承诺预算示例 | 40GiB = 30GiB Footprint + 10GiB KVFloor | 8B 模型，max-model-len 65536 |
| Sleep 后实测占用 | 1.33GiB | 默认预留仍为 40GiB，释放预留可让另一模型共享同卡（配置项） |
| 动态 KV 再分配示例（H20, 95.1GiB） | A 独占 65.1GiB → A/B 各 17.5GiB → A 负载升高为 22.6/12.5GiB | 定性示例，非固定比例 |
| ModelClaim vs 时间片（Qwen3-1.7B, A100 40GB） | TPOT/吞吐接近；邻居重载时 ModelClaim 略低 | 未给出具体数值 |

**开源与链接**：`vllm-project/aibrix`（v0.8.0，字节跳动发起）；`ovg-project/kvcached`
（AIBrix 团队参与上游开发）；对比提及 `Project-HAMi/HAMi`。

**局限与待核实**：性能对比只给出 Qwen3-1.7B/A100 40GB 一组配置，未给出具体吞吐/TPOT
数值；Wake 耗时只有"秒级"定性描述；DP 暂不支持，每份 ModelClaim 当前固定
`replicas=1`，公开验证仅覆盖 vLLM TP1/TP2（SGLang 为后续方向）。

### Serving-05：LoRA 分类头适配

**讲者与公司**：周仁爽（DaoCloud，vLLM Contributor），Lightning Talk。

**解决什么问题**：常规 LoRA 只训练低秩矩阵 A/B（`y = Wx + sBAx`），但序列分类任务的
分类头（Backbone→Pooling→分类头）通常需要完整训练。PEFT 的 `modules_to_save` 机制
已支持把完整分类头权重和 LoRA A/B 存进同一个 Adapter Checkpoint，但 vLLM 原有
Multi-LoRA 机制只认识低秩增量，不认识这个完整模块。

**核心做法**：

- 新增 `LoRAFullModuleWeights`（完整 Weight + 可选 Bias）区别于原有
  `LoRALayerWeights`（低秩 A/B），对应 `ClassificationHeadWithLoRA`。
- Token Mapping（按请求选 Backbone 的低秩权重）与 Prompt Mapping（Pooling 后按
  "请求级"而非 token 级选分类头权重）分层处理。
- 在 `PunicaWrapper` 新增 `apply_lora_full_linear`，复用已有 `lora_shrink` GPU
  kernel——因为分类头 `u = W_classifier·x` 和 `lora_shrink` 的 `z = Ax` 是同一种
  矩阵投影，只是输出维度从 rank 换成 num_labels，无需新写 kernel。

**关键数据**：PR 测试覆盖 Single Adapter、Mixed Adapters、TP=2 三种场景；支持范围
限定在单层 Linear 分类头 + Sequence Classification；未给出延迟/吞吐 benchmark。

**开源与链接**：`vllm-project/vllm` PR **#53555**；依赖 PEFT 的 `modules_to_save`。

**局限与待核实**：未说明 PR 合入状态（已合入/review 中）；未展开分类头在显存管理
（与普通 LoRA Adapter 共享/驱逐策略）上的具体处理方式；无性能数据。

### Serving-06：P/D 分离推理不停服升级

**讲者与公司**：张荣（vivo），GitHub @riverzhang。

**解决什么问题**：vLLM/SGLang 发版间隔均值 13.5–14.5 天（样本窗口 2026-09~11），
模型升级频繁导致四类风险：请求中断（摘流不等于旧实例已完成在途请求）、P/D 跨版本
配对（Router 为同一请求选中不同版本的 Prefill/Decode 可能导致 KV 交接失败或输出异常）、
资源受限下的容量缺口窗口、KV Cache 失效（L1/L2 必然丢失，L3 共享缓存也可能因 Mooncake
自身升级而丢失或暂时不可用）。

**核心做法**：

- **最小升级单元是完整实例/完整 TP·EP 通信组**，不能把分布式 Pod 当独立副本。
- **版本隔离路由**：自研 router 按 Revision 标签分池，仅在同 Revision 的 P/D 均 Ready
  时才参与流量分配，按版本有效实例数计算权重。
- **PreDelete Hook 卡控删除**：RBG 创建新版 P/D → router 加入版本池、按比例分流 →
  旧实例进入 PreDelete Hook → 自建 Hook Executor（**slides 标注为拟实现**）核实摘流、
  请求排空、Mooncake 缓存写出完成才解除 Hook 允许删除。
- **批次指标验收**：对比旧版基线核查成功率、TTFT（P50/P95/P99）、TPOT（P95）、吞吐，
  达标才推进下一批，否则暂停评估回切；异常时用
  `rollingUpdate.type=RecreatePod, paused=true` + `excluded-ordinals` 做部分回滚。
- RBG 的 `maxSurge`/`maxUnavailable` 控制"先建后删"或"先删后建"两种更新顺序。

**关键数据**：批次验收门槛示例（**明确标注为示例，非生产阈值**）：成功率
99.95%→≥99.90%；TTFT P50/P95/P99 0.40/0.80/1.20s→≤0.44/0.88/1.32s（约10%容忍）；
TPOT P95 40ms→≤44ms；吞吐 1000 tok/s→≥950 tok/s（约5%容忍）。

**开源与链接**：`sgl-project/rbg`（角色编排）、SGLang（`docs.sglang.io`，
pd_disaggregation/hicache_design）、`kvcache-ai.github.io/Mooncake`、llm-d
safe-rollouts 文档（`llm-d.ai/docs/operations/disaggregation/safe-rollouts`）。
参考借鉴但未使用：NVIDIA Dynamo Graceful Shutdown、Apache APISIX traffic-split、
Argo Rollouts AnalysisTemplate。

**局限与待核实**：Hook Executor、版本比例接流、RBG 原地升级缓存恢复均标注"拟实现"或
"需按实际实现验证"，不是已交付的社区标准组件；RBG 原地升级的描述引用第三方文章和
PR #1031，讲者明确说"未能独立打开该 PR"；容量缺口窗口影响程度是定性示意，非实测。

### Serving-07：llm-d × vLLM-MUSA 国产 GPU P/D 分离

**讲者与公司**：叶晓冬（@yeahdongcn）、薛景智（@gingerXue，llm-d#2531 作者），摩尔线程。

**解决什么问题**：Agent 负载（引用 Manus 数据，输入:输出 token 比约 100:1，平均每任务
约 50 次工具调用）让前缀复用成为 TTFT 和成本的决定因素，但 K8s Service 工作在 L4，
不知道各副本持有哪些 KV 块、不知道 token 负载、无法区分 Prefill/Decode——这是"调度盲区"。
同时需要把这套能力接到国产 GPU（MTT S5000/MUSA）上。

**核心做法**：

- **硬件插件而非 fork**：遵循 vLLM 官方 Hardware-Pluggable RFC（`vllm#11162`），
  通过 `vllm.platform_plugins`/`vllm.general_plugins` 两个 entry point 接入，用户
  命令与 CUDA 版完全一致。
- **CUDA-alike + 修复下沉**：能复用上游类路径的就复用（通信走 `CudaCommunicator`、
  图捕获走 `CUDAGraphWrapper`），MUSA 自研只集中在 Attention 后端和 KV 页大小；
  通用修复从兼容层→平台插件→上游 PR 逐级上移，"同一个问题只修一次"。
- **KV 感知路由信号与平台无关**：Prometheus 指标（`vllm:num_requests_waiting` 等）
  和 KV events（ZMQ PUB）完全由 vLLM 核心产生，vLLM-MUSA 无需改动即可被 llm-d 消费。
- **P/D 的 KV 传输复用上游 MooncakeConnector**，不再 monkey-patch，差异下沉到
  MUSA 版 Transfer Engine；`kv_load_failure_policy="fail"` 防止拉取失败被静默掩盖。
- **llm-d EPP 流水线**：producer（KV 视图+token 负载）→ filter（prefix-cache-affinity）
  → scorer（token-load）→ picker（max-score），P/D 各为一个 Deployment。

**关键数据**（单机4P4D、Qwen3-8B TP1、384前缀×4、1.0 req/s 开环，ON/OFF 各1536请求）：

| 指标 | OFF（weighted-random） | ON（prefix-cache affinity） | 变化 |
| --- | --- | --- | --- |
| TTFT P50 | 213.8ms | 145.6ms | -31.9% |
| TTFT P99 | 495.7ms | 483.6ms | -2.4%（基本持平） |
| 前缀缓存命中率 | 23.9% | 45.0% | +21.1 个百分点 |

补充：vLLM-MUSA 补丁治理（HEAD d6ad785，2026-11-05）——212 个构建期补丁中仅 1 个
与 Mooncake 相关，import-time 补丁 8 个，待 backport 0 个。

**开源与链接**：`vllm-project/vllm`（RFC `vllm#11162`）；`MooreThreads/vllm-musa`；
`llm-d/llm-d` PR **#2531**（2026-10-13 合入 main，新增 MTT S5000 支持）；
Mooncake MUSA 版 Transfer Engine。vllm.ai 官方硬件列表已收录 11 家厂商插件。

**局限与待核实**：A/B 样本量小且仅单轮（p99 约15个样本），slides 自己声明"不应视为
生产 SLA"；验证用的是近似模式（字符估算前缀），precise 模式（依赖 KV events）是
"下一步"；P=4/D=4 同 TP 是本次验证范围约束，异构 TP、多机 RDMA 留作后续。

### Serving-08：Kubernetes GPU 检查点与恢复

**讲者与公司**：范宝发、李越（DaoCloud）。

**解决什么问题**：推理冷启动（加载模型→引擎初始化→预热）生产规模下分钟级
（slides 引用第三方数据：小模型约90秒，GLM-5.2/744B 级在 B200 集群约7–9分钟）。
一个 18 周、918 块 GPU 的生产集群统计（arXiv 2609.25451）显示原地重启 5,762 次，
其中 77% 是引擎故障而非设备故障，恢复直接损失 2,967 GPU 小时——说明冷启动代价不只
来自扩容，也来自故障恢复。

**核心做法**：

- **Dynamo Snapshot**（标准形成前的实践）：特权 `snapshot-agent` DaemonSet 用
  CRIU + `cuda-checkpoint` 在预热完成、尚未接业务时做检查点，写入共享 PVC；新 Pod
  用占位 Pod 先持有运行环境，再读 PVC 恢复、重新注册、真实推理验证。
- 三个恢复速度优化方向：释放空 KV cache 只保留虚拟地址；CRIU 并行 memfd + 原生 AIO；
  GMS（GPU 内存服务）把核心进程状态与权重制品拆开并行恢复。
- **Kubernetes 原生化路径**（WG Checkpoint/Restore，2026年1月成立）：
  - KEP-2008（Forensic Container Checkpointing，v1.30 Beta）：特权 kubelet 端点，
    单容器，只存不恢。
  - KEP-5823（Pod 级 C/R）：`PodCheckpoint` 一等资源 + CRI `CheckpointPod`/
    `RestorePod`；`PodRestoreAuthorization` 准入做授权、nodeAffinity 钉节点、
    模板等值校验三件事；恢复后是全新 Pod（新 UID、新 IP）。
  - KEP-6274（GPU 支持）：状态机 RUNNING→LOCKED→CHECKPOINTED→RUNNING，
    All-or-Nothing（CPU/GPU 产物必须对应同一时刻，否则全部丢弃）；K8s 只感知
    `driverStackID`（不透明令牌）和最小显存需求，GPU UUID/驱动状态等留在运行时
    私有归档；Alpha 范围限单 GPU、DRA-only、需要同节点第二块兼容 GPU。

```text
RUNNING → LOCKED（限时锁）→ 显存转主机内存并释放 GPU → CHECKPOINTED（CRIU dump）
        → 恢复 GPU 状态 → unlock → RUNNING
```

**关键数据**：

| 场景 | 数值 | 条件 |
| --- | --- | --- |
| CRIU 恢复阶段耗时（gpt-oss-120b） | 119s → 54s(AIO) → 15s(AIO+并行memfd) | 文章案例，非 DaoCloud 自测 |
| GMS 路径恢复（gpt-oss-120b） | <5秒，约21倍提速 | 概念验证，8块本地NVMe，不含容器启动 |
| DaoCloud 实操（Qwen0.6B） | vLLM启动80多秒 → 快照恢复约10秒 | 仅引擎启动时间，不含调度/健康检查 |
| 生产集群统计（18周/918 GPU） | 原地重启5762次，77%为引擎故障，直接损失2967 GPU小时 | arXiv 2609.25451，第三方数据 |

**开源与链接**：`ai-dynamo/dynamo`（Snapshot 文档路径 `docs/kubernetes/snapshot.md`）；
`NVIDIA/cuda-checkpoint`；`checkpoint-restore/criu`（v4.3 起开放 CUDA plugin 选项）；
`checkpoint-restore/kubernetes`（WG 开发 fork）；KEP-5823 实现 PR
`kubernetes/kubernetes#140186`；KEP-6274（slides 称推迟至 v1.39）；
containerd #13822、cri-o #10313（RestorePod 运行时侧）。

**局限与待核实**：90秒/7-9分钟冷启动的计时起止不明，且引用数据对应 GLM-5.2 还是
GLM-5.3 存在表述不一致；GMS 表中基线 129GiB 与"核心6.7GiB+权重74GiB"之差（约48GiB）
未解释；KEP-6274 的当前合入状态和版本里程碑未明确给出；KEP Alpha 要求恢复必须同节点，
跨节点 C/R 与 live migration 仍是开放问题。

## 与本仓库已有内容的关系

- **[model-lifecycle.md](./model-lifecycle.md)** 已有 Fast Model Actuation 一节，
  覆盖 vLLM Sleep Mode、llm-d FMA（`llm-d-incubation/llm-d-fast-model-actuation`
  的 dual-pods 设计）和 Dynamo Snapshot 的对比表。Serving-02（阿里云 FMA）与文档里的
  llm-d FMA 是否同源，slides 没有说明，需要按"厂商侧另一套 FMA Controller 实现"
  理解，不要与文档里的 `llm-d-incubation` 项目混淆。文档已有的 Dynamo Snapshot 小节
  与 Serving-08 的描述一致（CRIU + `cuda-checkpoint`、~1分钟冷启动 vs ~10秒恢复），
  但**文档目前没有提到 Kubernetes KEP-2008/5823/6274 这条 Pod 级原生化路线**——
  这是 Serving-08 带来的新增内容（补充，已核实现有文档未覆盖该部分）。
- **[aibrix.md](./aibrix.md)** 现有内容以 AIBrix 的整体架构、P/D 支持和版本状态为主，
  未提及 `ModelClaim` CRD、GPU Ledger 或 kvcached 集成——Serving-04 的内容是对该文档
  模型密度/多租户能力的补充（补充，已核实现有文档未覆盖 ModelClaim）。
- **[lora.md](./lora.md)** 已有 Multi-LoRA Serving、LoRA Adapter Swaps、
  LoRA-Aware Routing 等章节，讲的是低秩矩阵本身的路由与热插拔机制。Serving-05
  的分类头支持是对"LoRA Adapter 还能携带完整训练模块"这一点的补充，文档现有内容
  未涉及（补充，已核实）。
- **[pd-disaggregation.md](./pd-disaggregation.md)** 已覆盖 SGLang RBG（workload
  solution 一节）、llm-d（项目支持状态）和 AIBrix StormService，但**没有专门讨论
  P/D 分离场景下的滚动升级/版本隔离路由**（Serving-06）或 KV 感知路由在国产 GPU
  上的落地验证（Serving-07）——两者都是对现有 P/D 文档的场景补充，不冲突。
- **[model-architectures.md](./model-architectures.md)** 现有 MoE 章节（Llama 4、
  Qwen 3、DeepSeek-V3）未覆盖线性注意力（KDA）与稀疏 MLA 的混合架构，Serving-03
  的 Hybrid KV Cache 排布是对该文档的架构补充。
- **[model-distribution-stack.md](./model-distribution-stack.md)** 已把 Dragonfly
  作为"Harbor + 公共模型仓库"路径的一环介绍，但停留在整体分发拓扑层面，未深入
  Nydus V3 的 EROFS 格式、Chunk Group、Ondemand Layer 等实现细节——Serving-01
  是对该文档 Dragonfly 路径的实现层补充。
- **[caching.md](./caching.md)** 已有 Mooncake、NIXL、Dynamo KVBM 等 KV Cache
  方案介绍，但未涉及"状态型层（KDA/Mamba）如何做前缀缓存边界快照"这一具体问题——
  Serving-03 的 KDA Prefill Checkpoint 设计是对该文档的补充。
- **[../kubernetes/pod-startup-speed.md](../kubernetes/pod-startup-speed.md)**
  已有 Forensic Container Checkpointing（KEP-2008）小节，但停留在"Alpha in v1.25、
  单容器只存不恢"的描述，未提及 KEP-5823（Pod 级 C/R）和 KEP-6274（GPU 支持）的
  后续演进——Serving-08 把这条演进路线补齐（补充，已核实该文档现状）。
- **[../kubernetes/gpu-pod-cold-start.md](../kubernetes/gpu-pod-cold-start.md)**
  的 Pre-warmed GPU Pools 方案与 Serving-02/04 的"常驻 Worker 热切换"、
  "Warm Pool + ModelClaim" 是同一思路在不同层面的具体化，可相互参照阅读。
- **[../../agent-infra/README.md](../../agent-infra/README.md)** 关注 Agent
  沙箱与运行时隔离，与 Serving-01 中 Dragonfly/Nydus 面向 Agent Sandbox 的镜像/
  内存快照加速场景（增量快照、延迟 Dump、按需恢复）属于同一需求侧，但该仓库目前
  把镜像加速放在 inference 目录而非 agent-infra 目录下。
- `model-switching.md` 未在候选列表中单独核对，但其 vLLM Sleep Mode 一节与
  Serving-02/04 使用的 Level-1 Sleep/Wake 是同一机制，读者可交叉参考。

## 参考

- 专场幻灯片目录：
  <https://github.com/cncf/presentations/tree/main/chinese/kcd-hangzhou/2026-11-28/AI%20Infra%20%26%20LLM%20Serving>
- Dragonfly：<https://github.com/dragonflyoss/dragonfly>；Nydus：
  <https://github.com/dragonflyoss/nydus>
- vLLM：<https://github.com/vllm-project/vllm>（PR #53906、#55736、#55737、#55738、
  #56960、#57169、#63102、#53555）；FlashKDA：
  <https://github.com/vllm-project/FlashKDA>
- AIBrix：<https://github.com/vllm-project/aibrix>；kvcached：
  <https://github.com/ovg-project/kvcached>；HAMi：
  <https://github.com/Project-HAMi/HAMi>
- RBG：<https://github.com/sgl-project/rbg>；Mooncake：
  <https://github.com/kvcache-ai/Mooncake>；llm-d 安全发布文档：
  <https://llm-d.ai/docs/operations/disaggregation/safe-rollouts>
- llm-d：<https://github.com/llm-d/llm-d>（PR #2531）；vLLM-MUSA：
  <https://github.com/MooreThreads/vllm-musa>；vLLM Hardware-Pluggable RFC：
  `vllm-project/vllm#11162`
- NVIDIA Dynamo：<https://github.com/ai-dynamo/dynamo>；cuda-checkpoint：
  <https://github.com/NVIDIA/cuda-checkpoint>；CRIU：
  <https://github.com/checkpoint-restore/criu>；WG Checkpoint/Restore 开发 fork：
  <https://github.com/checkpoint-restore/kubernetes>
- KEP-5823 实现 PR：`kubernetes/kubernetes#140186`
