# FreeSilicon Vision

**Permissionless, user-owned silicon — from bare metal to the model.**

Modern mobile and edge chips pack extraordinary compute — Edge TPUs, 128-wide GPUs, and matrix-accelerated ARMv9 CPUs sharing unified high-bandwidth RAM — yet almost all of it sits locked behind closed drivers, allowlisted developer programs, and sandboxed mobile operating systems.

**FreeSilicon exists to tear down that wall.**

---

## Core Thesis: Extreme Co-Design

Normal hardware stacks are built in silos: one team builds the chip, another writes the kernel driver, another writes the compiler, and another trains the model. Every handoff adds padding waste, memory copies, and abstraction tax.

**Extreme Co-Design** means designing every layer of the stack together as one unified machine:

```text
Model        (PocketCoder-13B-A3B: domain-pruned 4-bit looped MoE, lossless loop
              controllers, ~400 MB speculative drafter, 128-aligned shapes, ~7.9 GB)
   │
Compiler     (FreeTile for Edge/Cloud TPU  +  FreePVR / Mesa pco for Volcanic GPU)
   │
Scheduler    (FreeSched: upfront zero-copy DMA-BUF reconciliation & routing across
              GPU + TPU + CPU/SME2)
   │
OS & Drivers (OmaMobile + mainline Linux: bare-metal Arch ARM + Hyprland, zero walled garden)
   │
Silicon      (Unified-RAM mobile & edge hardware you actually own)
```

Because every layer is open and clean-room, we can shape the **model** for the **compiler**, negotiate **zero-copy buffer alignment, stride, layout, and non-coherent cache rules before allocation** (`fs_dmabuf_reconcile`), and verify changes in milliseconds before touching physical silicon.

---

## Computer 2: Speed-of-Light Digital Twin Verification

Flashing physical hardware is slow; simulation is instant.

Every FreeSilicon hardware library ships with a deterministic, host-side **Computer 2 Digital Twin** (`freesilicon-twin`, `freetile-twin`, `freepvr-twin`) calibrated against real silicon:

- **Correctness before silicon:** Validates command streams, executes 128-lane shaders, checks SRAM/VMEM fit, and runs **few-layer model divergence tests** (`layers 0..2` + loop entry) to catch bit-level compiler or quantization bugs in milliseconds on a laptop.
- **Speed-of-Light roofline calibration:** Scores every kernel side-by-side against its **theoretical physics floor** (`sol_floor_us`), **twin prediction** (`twin_pred_us`), and **measured silicon latency** (`measured_hw_us`) — telling engineers instantly whether to optimize the kernel or recalibrate the twin, while doubling as a hardware-grounded RL reward oracle.

---

## The Goal: A User-Owned Pocket AI Computer

When you combine mainline Linux (`OmaMobile`), direct open TPU/GPU acceleration (`FreeTPU`, `FreePVR`, `FreeSched`), and a compact **Linux Phone Operator** model (`PocketCoder-13B-A3B`) running inside a lightweight terminal harness:

1. **Full-device agency without walled gardens** — every window, file, audio route, network profile, and tool is a clean Linux interface instead of a gated mobile sandbox.
2. **Offline-first, low-watt local intelligence** — specialist tool-calling and system automation running locally on unified RAM at edge power budgets, with private context staying on your hardware and seamless escalation to frontier models only when needed.
3. **Permissionless hardware for every developer** — anyone can build, test, quantize, and run custom models or accelerators directly on silicon they own, with zero vendor allowlists.

---

## Guiding Principles

- **Clean-room & open standards:** Public repositories ship original code, clean-room hardware specifications, frozen C11 ABIs, and offline Digital Twin simulators under permissive open-source licenses.
- **Upstream first:** Kernel and graphics improvements target mainline Linux (`drm/imagination`) and upstream Mesa (`pvr`, `pco`) directly.
- **Silicon-verified:** Architecture claims are backed by reproducible host tests, Speed-of-Light Digital Twin receipts, and real hardware proofs.
