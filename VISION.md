# FreeSilicon Vision

**Permissionless, clean-room open software for non-NVIDIA AI and graphics silicon — from bare metal to heterogeneous runtimes.**

Modern mobile, edge, robotics, and cloud hardware packs extraordinary compute across GPUs, systolic NPUs/TPUs, and matrix-accelerated CPUs sharing high-bandwidth memory — yet most of that silicon sits behind closed vendor drivers, proprietary SDK walls, and siloed runtimes that copy tensors through host memory on every handoff.

**FreeSilicon exists to build the open Layer 3 roads that unlock hardware you actually own.**

---

## Core Thesis: Zero-Copy Heterogeneous Co-Design

Conventional stacks treat each accelerator as an island: one closed driver for the GPU, a separate proprietary SDK for the NPU or TPU, and a CPU staging loop in between. Every handoff wastes latency, bandwidth, and power.

FreeSilicon builds clean-room, **zero-vendor-`.so`** open infrastructure across the full execution stack:

```text
Applications  (Inference engines, robotics VLA pipelines, Vulkan compute & 3D, local agents)
      │
Scheduler     (FreeSched: C11 zero-copy DMA-BUF / AHardwareBuffer + sync_file orchestration
               with upfront alignment, tiling, and coherency reconciliation across engines)
      │
Accelerators  (Clean-room GPU drivers & ISA specs, bare-metal NPU/TPU runtimes & compilers,
               and matrix-accelerated CPU kernels)
      │
Kernel        (freesilicon/linux: distro-agnostic mainline Linux enablement)
      │
Silicon       (Mobile, edge, robotics, and cloud hardware you actually own)
```

By negotiating buffer alignment, hardware tiling layouts, and fence ownership upfront, accelerators pass tensors directly across unified memory without host copies.

For currently supported silicon, repositories, and measured hardware milestones, see [profile/README.md](profile/README.md) and each repository's proof packets. Keeping those living records separate lets this vision stay durable as new targets, contributors, and users arrive.

---

## Guiding Principles

- **Clean-room & zero vendor walls:** Public repositories ship strictly original code, clean-room hardware specifications, frozen C11 ABIs, and offline validators under permissive open-source licenses (Apache-2.0 / MIT, and GPL-2.0 for Linux kernel work) — zero proprietary blobs or vendor SDK `.so` runtime dependencies.
- **Ship working roads now; stay upstream-ready:** We do not block working drivers, compilers, or heterogeneous runtimes on external merge queues. Repositories ship standalone today while staying cleanly structured for upstream graphics, kernel, inference-engine, and OEM adoption.
- **Silicon-verified receipts over claims:** Every performance or correctness claim is backed by reproducible host tests, offline validators, and committed hardware proofs. Offline roofline or simulation modeling stays clearly labeled as modeling until verified on physical silicon.
- **Unprivileged & distro-agnostic paths:** Where hardware allows, runtimes target unprivileged userspace alongside distro-agnostic mainline Linux so developers, researchers, and robotics teams can run on standard systems without walled gardens.
