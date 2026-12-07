# FreeSilicon

**Clean-room open silicon runtimes, drivers, and zero-copy schedulers for non-NVIDIA edge hardware** — shipping standalone Apache-2.0 / GPL-2.0 infrastructure across **Google Tensor (Pixel 10 & Pixel 11)** and **Qualcomm Snapdragon (`IQ-9075`, `VENTUNO Q`, `Snapdragon 8 Elite Gen 5`)** with zero proprietary vendor runtime walls.

Read the open-stack thesis in **[VISION.md](../VISION.md)**.

---

## Verified Shipped Silicon Milestones

| Silicon | Stack | Verified Clean-Room Result | Repository |
| --- | --- | --- | --- |
| **Pixel 10 (`DXT-48-1536`, Tensor G5)** | Clean-room Mesa PowerVR Volcanic Vulkan + Linux `v7.3` 3-bus memory-fabric OPP | **Zero-env `151.22 t/s` prefill / `15.12 t/s` decode** on `llama.cpp` (**faster than Google stock Android 17 `DDX 25.3` `14.89 t/s`**, `0/0` faults), `3.66x` decode lift from 3-bus OPP, GPU-accelerated `Hyprland` | [freesilicon/mesa](https://github.com/freesilicon/mesa), [freesilicon/linux-omamobile](https://github.com/freesilicon/linux-omamobile) |
| **Snapdragon 8 Elite Gen 5 (`SM8850`, `uid=2000` Enforcing)** | Clean-room `Adreno 840` shader-direct `32x32` `AHardwareBuffer` <-> `Hexagon v81` HMX VLA | **`1,170 FPS` (`M=256`) / `625 FPS` (`M=1024`) — `3.88x` faster than Adreno 840 GPU-only**, `112x` less DSP copy, **`23.19 TFLOPS`** portable `v73–v85` FP16 HMX (`0` mismatches, zero QNN/QAIRT) | [freesilicon/freesched](https://github.com/freesilicon/freesched) |
| **Qualcomm `IQ-9075` & `Arduino VENTUNO Q`** | Clean-room Dual/Single `Hexagon v73` HMX + `Adreno` (`Vulkan`/`Turnip`) zero-copy `DMA-BUF` | **`163 FPS`** 3-arm heterogeneous VLA (**`2.68x–8.85x`** vs single-chip), **`11.95 TFLOPS`** Dual-HTP FP16 HMX, non-root Ubuntu Turnip zero-recompile parity | [freesilicon/freesched](https://github.com/freesilicon/freesched) |
| **Pixel 10 EdgeTPU (`buenos_a0`, Tensor G5)** | Bare-metal `/dev/edgetpu-soc` VLIW runtime (`libopenbuenos` + `FreeTile`) | **`34.84 t/s` `SmolLM2`**, `20 µs` EdgeTPU <-> GPU `DMA-BUF`, `5.55 TOPS/W`, `17.43 GiB` 2-Pixel `Qwen2.5-32B` cluster | [freesilicon/freetpu](https://github.com/freesilicon/freetpu) |
| **Pixel 11 (`CXTP-48-1536`, Tensor G6)** | Clean-room Volcanic ISA specs (`FreeUSC` / `FreeCS`) & non-root `CXTP` calibration | Non-root **`50.66 GB/s` / `3.2 TFLOPS` FP16** calibrated baseline, offline `freepvr-twin` & `freesilicon-twin` validators | [freesilicon/freepvr](https://github.com/freesilicon/freepvr), [freesilicon/freesilicon-twin](https://github.com/freesilicon/freesilicon-twin) |

---

## The Open Stack

| Layer | Repository | What It Does |
| --- | --- | --- |
| **Cross-Vendor Zero-Copy Runtime** | [freesilicon/freesched](https://github.com/freesilicon/freesched) | Clean-room C11 `DMA-BUF` / `AHardwareBuffer` + `sync_file` scheduler and `ggml` adapter coordinating GPU + NPU/TPU + CPU (`SME2`/`NEON`) across Qualcomm Snapdragon (`FreeHexagon` `v73–v85` + `Adreno`) and Google Tensor (`FreeTPU` + `FreePVR`). |
| **Volcanic Vulkan Driver** | [freesilicon/mesa](https://github.com/freesilicon/mesa) | Clean-room Mesa fork implementing PowerVR Volcanic (`DXT-48-1536` / `CXTP-48-1536`) Vulkan compute (`15.12 t/s` `llama.cpp` zero-env, beating stock Android) and 3D/Zink bring-up. |
| **GPU Clean-Room ISA & Validators** | [freesilicon/freepvr](https://github.com/freesilicon/freepvr) | Clean-room PowerVR Volcanic specifications (`FreeUSC` shader ISA + `FreeCS` DCE/PPP/CDM/PBE packet specs), offline `freepvr-twin` validators, and 33-shader differential SPIR-V probes. |
| **TPU Runtime & VLIW Compiler** | [freesilicon/freetpu](https://github.com/freesilicon/freetpu) | Clean-room bare-metal EdgeTPU (`libopenbuenos`) & Cloud TPU (`libopentpu`) C11/C++17 runtimes, `FreeTile` VLIW synthesizer, and `ggml-edgetpu` `llama.cpp` backend with zero vendor `.so` dependencies. |
| **Mainline Linux Kernel** | [freesilicon/linux-omamobile](https://github.com/freesilicon/linux-omamobile) | Mainline Linux `v7.3` kernel bringing up Pixel 10 (`laguna`: `mustang` Pro XL & `rango` Pro Fold) with `pvr_laguna`, 3-bus memory-fabric OPP (`3.66x`), and event-driven `iif` DMA-fence bridge. |
| **Mobile Linux OS** | [freesilicon/omamobile](https://github.com/freesilicon/omamobile) | Arch Linux ARM + Hyprland + Omarchy device packaging extending Omamobile to Pixel 10 (`mustang`/`rango` Fold). |
| **Digital Twin & Serving Roofline** | [freesilicon/freesilicon-twin](https://github.com/freesilicon/freesilicon-twin) | Clean-room SoC operational envelopes, LOOCV-gated calibration contracts, and deterministic `$0` **Serving Roofline & Cell-Level KV-Cache** trace simulator (`round_robin` / `prefix_affinity` / `kv_pressure_ttl` across `routing`, `eviction`, `alignment`, `cell_spill`, and `client_prefix_mutation` prefix-break attribution). |
| **Open Weights** | [huggingface.co/freesilicon](https://huggingface.co/freesilicon) | Compact open-weight showcase models aligned for local edge execution. |

---

## Architecture

```text
  [ Applications: llama.cpp / ggml / robotics VLA / local agents ]
                                 |
  [ freesilicon/freesched: C11 Zero-Copy DMA-BUF / AHB + sync_file ]
        +------------------------+------------------------+
        v                        v                        v
  [ Google Tensor ]       [ Qualcomm Snapdragon ]     [ ARMv9 CPU ]
   freetpu (EdgeTPU)       FreeHexagon v73-v85 HMX     NEON / SME2
   freepvr + mesa (PVR)    Adreno 623/663/840 VK
        +------------------------+------------------------+
                                 v
  [ OS & Kernel: freesilicon/omamobile + freesilicon/linux-omamobile ]

  [ Planning & Calibration: freesilicon/freesilicon-twin ]
   - SoC compute/DRAM/thermal roofline + LOOCV receipts
   - Cell-level KV-cache trace roofline (FreeTPU + FreeSched)
```

---

## Clean-Room Standard

Every public repository under `github.com/freesilicon` ships original clean-room code, hardware specifications, frozen C11 ABIs, and offline functional/ABI smoke validators with **zero proprietary blobs, zero vendor `.so`/SDK runtime dependencies, and automated clean-room CI audits**.
