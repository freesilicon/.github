# FreeSilicon Vision

**Permissionless, user-owned silicon — from bare metal to the model.**

Modern mobile and edge chips pack extraordinary compute — Edge TPUs, 128-wide GPUs, and matrix-accelerated ARMv9 CPUs sharing unified high-bandwidth RAM — yet almost all of it sits locked behind closed drivers, allowlisted developer programs, and sandboxed mobile operating systems.

**FreeSilicon exists to tear down that wall.**

---

## Core Thesis: Extreme Co-Design

Normal hardware stacks are built in silos: one team builds the chip, another writes the kernel driver, another writes the compiler, and another trains the model. Every handoff adds padding waste, memory copies, and abstraction tax.

**Extreme Co-Design** means designing every layer of the stack together as one unified machine:

```text
Model        (PocketCoder-13B-A3B: 48-layer looped MoE, 128-aligned shapes, ~7.5 GB 4-bit)
   │
Compiler     (FreeTile for Edge/Cloud TPU  +  FreePVR / Mesa pco for Volcanic GPU)
   │
Scheduler    (FreeSched: zero-copy DMA-BUF routing across GPU + TPU + CPU/SME2)
   │
OS & Drivers (OmaMobile + mainline Linux: bare-metal Arch ARM + Hyprland, zero walled garden)
   │
Silicon      (Unified-RAM mobile & edge hardware you actually own)
```

Because every layer is open and clean-room, we can shape the **model** for the **compiler**, shape the **kernel** for the **scheduler**, and verify changes in milliseconds before touching physical silicon.

---

## Computer 2: Digital Twin Verification

Flashing physical hardware is slow; simulation is instant.

Every FreeSilicon hardware library ships with a deterministic, host-side **Computer 2 Digital Twin** (`freesilicon-twin`, `freetile-twin`, `freepvr-twin`) so developers and coding agents can validate command streams, execute 128-lane shaders, score tile schedules, and catch bit-level encoding bugs on a laptop in milliseconds — before deploying to live silicon.

---

## The Goal: A User-Owned Pocket AI Computer

When you combine mainline Linux (`OmaMobile`), direct open TPU/GPU acceleration (`FreeTPU`, `FreePVR`, `FreeSched`), and a compact specialist model (`PocketCoder-13B-A3B`) running inside a lightweight terminal harness:

1. **Full-device agency without walled gardens** — every window, file, audio route, network profile, and tool is a clean Linux interface instead of a gated mobile sandbox.
2. **Offline-first, low-watt local intelligence** — fast token generation on unified RAM at edge power budgets, with private context staying on your hardware and seamless escalation to larger models only when needed.
3. **Permissionless hardware for every developer** — anyone can build, test, quantize, and run custom models or accelerators directly on silicon they own, with zero vendor allowlists.

---

## Guiding Principles

- **Clean-room & open standards:** Public repositories ship original code, clean-room hardware specifications, frozen C11 ABIs, and offline Digital Twin simulators under permissive open-source licenses.
- **Upstream first:** Kernel and graphics improvements target mainline Linux (`drm/imagination`) and upstream Mesa (`pvr`, `pco`) directly.
- **Silicon-verified:** Architecture claims are backed by reproducible host tests, Digital Twin bit-exact checks, and real hardware proofs.
