# FreeSilicon Vision

**Permissionless, clean-room open software for non-NVIDIA AI silicon — from bare metal to heterogeneous runtimes.**

Modern mobile, robotics, and edge SoCs pack extraordinary compute across GPUs, systolic NPUs/TPUs, and matrix-accelerated ARMv9 CPUs sharing unified high-bandwidth RAM — yet most of that hardware sits locked behind closed vendor drivers, proprietary SDK walls (QNN/QAIRT, vendor `.so` blobs), and siloed single-accelerator runtimes that copy tensors back through the CPU on every handoff.

**FreeSilicon exists to build the open Layer 3 roads that unlock that silicon.**

---

## Core Thesis: Zero-Copy Heterogeneous Co-Design

Normal edge stacks treat each accelerator as an island: one closed driver for the GPU, a separate proprietary SDK for the NPU, and a CPU staging loop in between. Every handoff burns milliseconds and memory bandwidth.

FreeSilicon builds clean-room, **zero-vendor-`.so`** open infrastructure across the full Layer 3 execution stack:

```text
Applications  (llama.cpp / ggml, robotics Vision-Language-Action pipelines, local agents)
      │
Scheduler     (FreeSched: C11 zero-copy DMA-BUF / AHardwareBuffer + sync_file orchestration
               with upfront alignment, tiling, and coherency reconciliation across chips)
      │
Accelerators  (Google Tensor: FreeTPU + FreePVR / Mesa Volcanic + ARMv9 SME2
               Qualcomm Snapdragon: FreeHexagon v73–v85 HVX/HMX + Adreno Vulkan / Turnip)
      │
Kernel        (freesilicon/linux mainline v7.3: distro-agnostic clean-room SoC enablement + DKMS/DTBO)
      │
Silicon       (Unified-RAM mobile, industrial, and robotics hardware you actually own)
```

By negotiating **buffer alignment, hardware tiling layouts (`F16Crouton_TCM`), and fence ownership upfront (`fs_dmabuf_reconcile`)**, accelerators hand tensors directly to one another over unified memory with **`0 B` host copies**:

- **Pixel 10 (`DXT-48-1536`)**: Clean-room Mesa PowerVR Vulkan compute + Linux `v7.3` 3-bus memory-fabric OPP reaches **`15.12 t/s`** zero-env `llama.cpp` decode (`0` faults) — outperforming Google's closed stock Android driver (`14.89 t/s`).
- **Snapdragon 8 Elite Gen 5 (`SM8850`, non-root `uid=2000`)**: Shader-direct `32x32` tiled `Adreno 840 -> Hexagon v81 HMX` over a persistent `AHardwareBuffer` arena cuts DSP data movement **`112x`**, reaching **`1,170 FPS` (`3.88x` faster than Adreno 840 GPU-only)** and **`23.19 TFLOPS`** portable FP16 HMX with zero vendor SDKs.
- **Qualcomm `IQ-9075` & `Arduino VENTUNO Q`**: Clean-room `Hexagon v73` HMX + `Adreno` Vulkan/Turnip achieves **`163 FPS`** 3-arm heterogeneous VLA (**`2.68x–8.85x`** vs single-chip) and **`11.95 TFLOPS`** Dual-HTP FP16 HMX.

---

## Guiding Principles

- **Clean-room & zero vendor walls:** Public repositories ship strictly original code, clean-room hardware specifications, frozen C11 ABIs (`freesched.h`, `ggml_freesilicon.h`), and offline functional/ABI smoke validators under permissive open-source licenses (Apache-2.0 / GPL-2.0 for Linux kernel). Zero proprietary binaries or vendor SDK `.so` dependencies.
- **Ship working roads now; stay upstream-ready:** We do not block working drivers, compilers, or `llama.cpp`/VLA runtimes on external merge queues. We ship standalone working repositories that stay cleanly structured for upstream Mesa (`pvr`/`pco`/`csbgen`), Linux (`drm/imagination`), and OEM adoption.
- **Silicon-verified receipts:** Every headline claim is backed by reproducible host tests, offline ABI/smoke validators, and committed released-chip hardware proofs (`proof/` and `twin/receipts/`).
- **Serving roofline & KV-cache economics:** Under synthetic simulator assumptions for multi-turn agentic workloads (`10:1–50:1` input:output ratio, `85–97%` prefix overlap), `freesilicon-twin` models the cell-level KV-cache hit-rate roofline (`routing`, `eviction`, `alignment`, `cell_spill`, and `client_prefix_mutation` with `divergence_block_offset` prefix-break attribution) alongside SoC compute/DRAM/thermal envelopes to estimate avoidable prefill re-computation offline before deploying runtime scheduling on `FreeSched` and `FreeTPU`. Cloud TPU serving (where proposed SparseCore paged-KV compute/gather offload applies to `v5p`/`v6e`/`tpu7x` — not `v5e` — ICI stays intra-slice, and Spot preemption failover evacuates best-effort over host NICs/DRAM with fenced epoch IDs and cold-prefill fallback) remains **Target Architecture (Gated)** pending silicon-verified benchmark receipts.
- **Non-root & Linux-native paths:** Where hardware allows, runtimes target both unprivileged stock Android (`uid=2000`, SELinux Enforcing) and mainline Linux (`Ubuntu` / `Debian` / `Arch` / `Yocto ARM64`) so developers and robotics teams can deploy immediately.
