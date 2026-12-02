# EP002 — The RAM Wall: 16 GB vs 32 GB RAM & Windows Page File Telemetry (8 GB VRAM Laptop)

Full 16-run local benchmark telemetry and ComfyUI workflows tested on a single **NVIDIA RTX 3070 Laptop (8 GB VRAM, 125 W TGP)** with **32 GB DDR4 RAM** and PCIe NVMe SSD (`$0` cloud GPUs).

## Included ComfyUI Workflow (New in EP002)
- `Wan22_TI2V_5B_8GB_Q4KM_T2V.json` — **Wan 2.2 TI2V-5B** (`Q4_K_M`, `3.43 GB` GGUF, Apache 2.0) — the only tested model that survives on 32 GB RAM with Page File OFF (`28.3 GB` Commit) and slows down by only `+4.5%` on 16 GB RAM.
- For the `LTX-2.5 22B` and `MiniMax H3` 8 GB workflows also tested in this episode, see `../EP001_LTX25_vs_MiniMax_H3/`.

## Full 16-Run Measured Telemetry (`CTRL-01` Rain · 5s · 121f @ 24 FPS)

| Config | Model | Res | Status | Warm Render | Peak VRAM | Peak Commit | SSD Read | SSD Write | Peak Temp |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **R1** (32G Auto PF) | Wan 2.2 5B | 832×480 | PASS | `4m 09s` | `7.76 GB` | `32.4 GB` | `6.8 GB` | `0.93 GB` | `83°C` |
| **R1** (32G Auto PF) | LTX-2.5 22B | 832×480 | PASS | `45.2s` | `7.83 GB` | `42.7 GB` | `65.9 GB` | `1.51 GB` | `71°C` |
| **R1** (32G Auto PF) | LTX-2.5 22B | 1280×704 | PASS | `1m 36s` | `7.69 GB` | `43.1 GB` | `63.9 GB` | `0.40 GB` | `79°C` |
| **R1** (32G Auto PF) | MiniMax H3 | 832×480 | PASS | `2m 10s` | `7.50 GB` | `42.2 GB` | `79.8 GB` | `0.49 GB` | `80°C` |
| **R2** (32G No PF · `31.8G`) | Wan 2.2 5B | 832×480 | **PASS** | `4m 12s` | `7.81 GB` | `28.3 GB` | `17.2 GB` | `0.33 GB` | `82°C` |
| **R2** (32G No PF · `31.8G`) | LTX-2.5 22B | 832×480 | **OOM_RAM** | Crash `22.5s` | `7.88 GB` | `31.2 GB` | `13.4 GB` | `0.06 GB` | `64°C` |
| **R2** (32G No PF · `31.8G`) | LTX-2.5 22B | 1280×704 | **OOM_RAM** | Crash `25.6s` | `7.88 GB` | `31.5 GB` | `9.7 GB` | `0.12 GB` | `54°C` |
| **R2** (32G No PF · `31.8G`) | MiniMax H3 | 832×480 | **OOM_RAM** | Crash `12.4s` | **`7.01 GB`** | **`31.76 GB`** | `15.6 GB` | `0.05 GB` | `47°C` |
| **R3** (32G Fixed 8G PF · `39.8G`) | Wan 2.2 5B | 832×480 | PASS | `4m 12s` | `7.83 GB` | `28.2 GB` | `13.7 GB` | `0.33 GB` | `83°C` |
| **R3** (32G Fixed 8G PF · `39.8G`) | LTX-2.5 22B | 832×480 | PASS | `47.6s` | `7.89 GB` | `36.0 GB` | `51.0 GB` | `0.12 GB` | `78°C` |
| **R3** (32G Fixed 8G PF · `39.8G`) | LTX-2.5 22B | 1280×704 | PASS | `1m 39s` | `7.89 GB` | `36.0 GB` | `49.2 GB` | `0.04 GB` | `80°C` |
| **R3** (32G Fixed 8G PF · `39.8G`) | MiniMax H3 | 832×480 | PASS | `2m 12s` | `7.62 GB` | `36.7 GB` | `68.8 GB` | `0.12 GB` | `80°C` |
| **R4** (16G Usable · Auto PF) | Wan 2.2 5B | 832×480 | PASS | `4m 20s` (+4.5%) | `7.75 GB` | `42.6 GB*` | `44.1 GB` | `0.43 GB` | `82°C` |
| **R4** (16G Usable · Auto PF) | LTX-2.5 22B | 832×480 | PASS | `1m 10s` (**+55%**) | `7.89 GB` | `42.5 GB*` | **`223.2 GB`** | `0.62 GB` | `76°C` |
| **R4** (16G Usable · Auto PF) | LTX-2.5 22B | 1280×704 | PASS | `2m 04s` (**+29%**) | `7.90 GB` | `46.7 GB*` | **`199.2 GB`** | `1.51 GB` | `79°C` |
| **R4** (16G Usable · Auto PF) | MiniMax H3 | 832×480 | PASS | `2m 27s` (+13%) | `7.73 GB` | `47.8 GB*` | **`218.3 GB`** | `1.65 GB` | `79°C` |

*\*Note on R4 Methodology:* Windows 11 Secure Boot blocks kernel RAM caps (`bcdedit removememory`). To simulate a 16 GB laptop accurately without disabling Secure Boot, we pinned exactly `16.00 GB` of physical DDR4 memory using Windows `SetProcessWorkingSetSizeEx` + `VirtualLock` (non-pageable), leaving `15.81 GB` of real physical RAM for Windows and ComfyUI. Peak Commit in R4 includes the `16.00 GB` pinned block.

## Multi-Scene Verification Runs (6 Extra Runs · 22 Total Local Tests)
To verify whether simpler prompts shrink the RAM Wall, we ran 2 additional contrasting scenes (`SIMPLE-01` studio desk macro & `DAYLIGHT-01` golden-hour concrete courtyard) across all 3 models at `832×480` (121f @ 24 FPS) on 32 GB RAM + Auto Page File:

| Scene | Model | Pass Type | Render Time | Peak VRAM | Peak Commit | SSD Read | SSD Write |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `SIMPLE-01` (Macro) | LTX-2.5 22B | Cold Load | `1m 10s` (`70.2s`) | `7.75 GB` | `38.0 GB` | `40.1 GB` | `0.15 GB` |
| `DAYLIGHT-01` (Courtyard) | LTX-2.5 22B | Single-Pass Warm | `1m 08s` (`68.3s`) | `7.75 GB` | `39.5 GB` | `31.8 GB` | `0.47 GB` |
| `SIMPLE-01` (Macro) | MiniMax H3 | Cold Load | `2m 29s` (`149.4s`) | `7.60 GB` | `39.0 GB` | `58.5 GB` | `0.10 GB` |
| `DAYLIGHT-01` (Courtyard) | MiniMax H3 | Single-Pass Warm | `2m 26s` (`146.3s`) | `7.76 GB` | `38.9 GB` | `50.1 GB` | `0.08 GB` |
| `SIMPLE-01` (Macro) | Wan 2.2 5B | Cold Load | `4m 49s` (`289.0s`) | `7.48 GB` | `30.3 GB` | `10.6 GB` | `0.05 GB` |
| `DAYLIGHT-01` (Courtyard) | Wan 2.2 5B | Single-Pass Warm | `4m 39s` (`279.0s`) | `7.37 GB` | `30.5 GB` | **`0.22 GB`** | `0.09 GB` |

*Note on `45.2s` vs `68–70s` for LTX-2.5 480p:* The `CTRL-01` `45.2s` figure is a back-to-back cached warm render on the exact same prompt/text-encoder state, whereas `SIMPLE-01` (`70.2s`) and `DAYLIGHT-01` (`68.3s`) include fresh text-encoder prompt evaluation (`14.6 GB Gemma4 TE`).

## Exact Windows Page File Recommendation
- **Never disable Page File** on a local AI video workstation (even with 32 GB RAM).
- **32 GB RAM Laptops:** Leave on **System Managed** OR set a **Custom Size** of `8192 MB` min / `16384 MB` max on your fastest NVMe SSD.
- **16 GB RAM Laptops:** Keep **System Managed** on an NVMe SSD with at least **40 GB free**, and keep `ComfyUI/models` on that same NVMe drive (never HDD/SATA/USB).
