# FreeSilicon Vision

**Clean-room open drivers, compilers, and zero-copy runtimes for non-NVIDIA mobile, edge, and robotics silicon.**

Modern mobile, edge, and robotics SoCs combine capable GPUs, systolic NPUs/TPUs, and matrix-accelerated CPUs over shared memory. In practice, that hardware stays locked behind closed vendor drivers, proprietary SDKs, and single-accelerator runtimes that bounce tensors through host CPU copies on every handoff.

**FreeSilicon builds the open execution stack that lets developers run directly on unrooted consumer and OEM hardware — with zero vendor `.so` blobs.**

---

## Core Thesis: Zero-Copy Heterogeneous Co-Design

Closed stacks isolate each accelerator behind its own proprietary runtime and memory allocator. Every handoff between GPU, NPU/TPU, and CPU pays extra copies, latency, and power.

FreeSilicon builds clean-room, **zero-vendor-`.so`** infrastructure from the kernel boundary to heterogeneous scheduling:

```text
Applications    Inference engines, robotics VLA pipelines, Vulkan compute & 3D, local agents
      │
Scheduler       Zero-copy DMA-BUF / AHardwareBuffer + sync_file orchestration
                with upfront alignment, tiling, and coherency reconciliation
      │
Accelerators    Clean-room GPU drivers & ISA specs · bare-metal NPU/TPU runtimes & compilers
                · matrix-accelerated CPU kernels
      │
Kernel          Distro-agnostic mainline Linux SoC enablement & memory-fabric control
      │
Silicon         Mobile, edge, and robotics hardware with shared unified memory
```

By reconciling buffer alignment, hardware tiling layouts, and fence ownership before dispatch, accelerators exchange tensors directly over unified memory without host copies.

For current hardware targets, active repositories, and measured silicon receipts, see [profile/README.md](profile/README.md) and each repository's proof packets.

---

## Guiding Principles

- **Clean-room & zero vendor walls:** Public repositories ship original code, clean-room hardware specifications, frozen C11 ABIs, and offline validators under permissive open-source licenses (`Apache-2.0` / `MIT`, and `GPL-2.0` for Linux kernel work) — zero proprietary blobs or vendor SDK runtime dependencies.
- **Unrooted consumer & OEM deployment:** Where hardware permits, userspace drivers and runtimes run directly on unrooted stock devices alongside distro-agnostic mainline Linux, without requiring locked vendor toolchains or custom system partitions.
- **Ship working drivers now; stay upstream-ready:** Working drivers, compilers, and schedulers ship standalone today while staying cleanly structured for upstream graphics, kernel, inference-engine, and OEM adoption.
- **Silicon-verified receipts over claims:** Every performance or correctness claim is backed by reproducible host tests, offline validators, and committed hardware proofs on physical silicon. Any roofline or simulation estimate stays explicitly labeled as modeling until measured on hardware.
