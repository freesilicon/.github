# FreeSilicon

**Extreme Co-Design for open, user-owned AI silicon** — designing **Model + Compiler + Scheduler + OS/Driver + Silicon** together as one clean-room machine.

Read our full manifesto in **[VISION.md](../VISION.md)**.

---

## The Stack

| Layer | Repository | What It Does |
| --- | --- | --- |
| **TPU Runtime & Tile Compiler** | [freesilicon/freetpu](https://github.com/freesilicon/freetpu) | Clean-room Edge TPU (`libopenbuenos`) & Cloud TPU (`libopentpu`) C11 runtimes, `FreeTile` compiler, `ggml-edgetpu` / `ggml-cloudtpu` `llama.cpp` backends, and `freetile-twin` Digital Twin (`51K+` evals/min). |
| **GPU Clean-Room ISA & Twin** | [freesilicon/freepvr](https://github.com/freesilicon/freepvr) | Clean-room PowerVR Volcanic GPU specifications (`FreeUSC` shader ISA + `FreeCS` VDM/PPP/CDM/PBE packet specs), 128-lane `freeusc-sim` shader simulator, and `freecs-validate` command-stream validator feeding upstream Mesa `pvr` / `pco`. |
| **Cross-Accelerator Scheduler** | [freesilicon/freesched](https://github.com/freesilicon/freesched) | Thin C11 zero-copy `DMA-BUF` runtime coordinating **GPU (prefill/vision) + EdgeTPU (low-watt decode) + CPU/SME2 (attention/control)** on unified RAM, plus the unified `freesilicon-twin` CLI & `REWARD-SCHEMA.json`. |
| **Mainline Linux Kernel** | [freesilicon/linux-omamobile](https://github.com/freesilicon/linux-omamobile) | Mainline Linux `v7.3` kernel port bringing up modern mobile silicon (display, touch, UFS, PCIe/Wi-Fi, EdgeTPU, PowerVR Volcanic GPU, audio/BT, modem) without closed userspace walls. |
| **Mobile Linux OS** | [freesilicon/omamobile](https://github.com/freesilicon/omamobile) | Arch Linux ARM + Hyprland + Omarchy device packaging and persistent rootfs tooling for mainline Linux phones. |
| **Open Edge Models** | [huggingface.co/freesilicon](https://huggingface.co/freesilicon) | Compact, hardware-aligned open models (`PocketCoder-13B-A3B`) co-designed for local edge inference and Linux device operation. |

---

## Architecture

```text
  [ Models: huggingface.co/freesilicon ]
                     │
  [ Scheduler: freesched (zero-copy DMA-BUF + freesilicon-twin) ]
            ┌────────┼────────┐
            ▼        ▼        ▼
       [ freetpu ] [ freepvr -> Mesa ] [ CPU / SME2 ]
            └────────┼────────┘
                     ▼
  [ OS & Kernel: omamobile + linux-omamobile ]
```
