# EP004 — 5.6B vs 35 GB on an 8 GB Laptop: FLUX.3 Klein vs MiniMax-H3-Image

> **YouTube Episode:** [BareVRAM (@barevram)](https://www.youtube.com/@barevram) · **Test Bench:** RTX 3070 Laptop GPU (8 GB VRAM, 125 W TGP) · 32 GB DDR4 RAM · PCIe NVMe SSD · **$0 Cloud GPU**

---

## Core Discoveries (16 Controlled Local Runs · 0 OOM)

1. **The 8 GB Setup Trap (Step 0 Freeze Fix):** Feeding 4 raw `2560×1440` (`3.7 MP`) images directly into `ReferenceLatent` stalls `FLUX.3 Klein` at Step `0/16` on 8 GB VRAM due to full joint self-attention across 5 high-res canvases. Inserting **`ImageScaleToTotalPixels (megapixels=1.0, lanczos)`** before `VAEEncode` eliminates the freeze immediately (`1024×1024` baseline: **`13.85s`** at `7.42 GB` VRAM).
2. **The 8-Step Speed Hack (`2.0×` Faster):** Cutting `KSampler` steps from `16 → 8` on `FLUX.3 Klein INT8` drops 4-Reference `2560×1440` render time from **`2m 25s` → `1m 14s`** (`74.06s`), beating even `MiniMax-H3-Image` in fast VAE-OFF draft mode (`1m 41s`) while keeping ~98% 1:1 facial detail (skin pores, freckles, eyelashes, clean hands).
3. **The Native 4K (`16.8 MP`) Cliff (`9.7×` Slower):** At `4096×4096` (`2` watch refs + `VAEDecodeTiled 512`), `FLUX.3 Klein` stays under 8 GB VRAM (`7.95 GB`), but 16-step full quadratic `O(N²)` attention takes **`34m 33s`** (`2072.6s`) vs **`3m 34s`** on `MiniMax-H3-Image` — and Klein shifted the watch crown to 12 o'clock and dropped 1 hour marker.
4. **Native Bounding Box Control:** `Flux3LayoutPrompt` gives pixel-accurate spatial placement on 8 GB VRAM — shrinking only the watch box `[580,420,940,920] → [720,740,860,880]` on the exact same seed (`5501`) locks the room, actor, and sign while resizing the watch from giant sculpture to real wristwatch (`88.8s` / `90.5s`).
5. **6-Reference Stress Test:** Both models placed all 6 simultaneous assets (`station + woman + man + jacket + watch + white-and-orange Mars helmet`) at `2560×1440` with **0 OOM**: Klein **`3m 30s`** (`30.4 GB` Commit) vs MiniMax **`2m 19s` VAE OFF / `5m 44s` VAE ON** (`39.0 GB` Commit). Tiebreaker: **FLUX.3 Klein matched the exact white-and-orange reference helmet**, while MiniMax bled the jacket's orange onto the helmet shell (though MiniMax held cleaner 6-ref faces).

---

## Included Free ComfyUI Workflows

| File | Description |
|---|---|
| [`BareVRAM_FLUX3_Klein_8GB_Studio.json`](./BareVRAM_FLUX3_Klein_8GB_Studio.json) | Drag-and-drop ComfyUI UI workflow with `ImageScaleToTotalPixels (1.0 MP)` pre-encoder fix, `KSampler` 8-step daily-driver preset, and `VAEDecodeTiled (512)` |
| [`BareVRAM_FLUX3_Klein_8GB_Studio_API.json`](./BareVRAM_FLUX3_Klein_8GB_Studio_API.json) | ComfyUI API-format graph for batch automation |

---

## Full 16-Run 8 GB Telemetry Table

*Hardware: NVIDIA GeForce RTX 3070 Laptop GPU (8 GB VRAM) · 32 GB DDR4 RAM · Windows 11 System-Managed NVMe Page File (`>= 40 GB` free).*

| Run ID | Model | Task / Resolution | Refs / Steps | Wall Time | Peak VRAM | Peak Commit | Notes |
|---|---|---|---|---:|---:|---:|---|
| `T0` | FLUX.3 Klein INT8 | Smoke Baseline (`1024×1024`) | 0 ref · 16 steps | **13.85s** | 7.42 GB | 28.20 GB | Clean baseline after 1.0 MP fix |
| `T1 (cold)` | FLUX.3 Klein INT8 | 4-Ref Cinema (`2560×1440`) | 4 ref · 16 steps | **2m 25s** (`145.4s`) | 7.84 GB | 32.09 GB | Cold-load pass (same 4 refs) |
| `T1 (warm)` | FLUX.3 Klein INT8 | 4-Ref Cinema (`2560×1440`) | 4 ref · 16 steps | **3m 00s** (`179.8s`) | 7.86 GB | 34.41 GB | Warm pass (`seed + 1`) |
| `T8b` | FLUX.3 Klein INT8 | 4-Ref Speed Hack (`2560×1440`) | 4 ref · **12 steps** | **1m 45s** (`105.1s`) | 7.80 GB | 31.85 GB | Same seed `7001` |
| `T8a` | FLUX.3 Klein INT8 | 4-Ref Speed Hack (`2560×1440`) | 4 ref · **8 steps** | **1m 14s** (`74.1s`) | 7.76 GB | 31.42 GB | **2.0× faster** · beats H3 VAE OFF (`1m 41s`) |
| `T2` | FLUX.3 Klein INT8 | Photo Relight (`2560×1440`) | 1 ref · 16 steps | **67.3s** | 7.49 GB | 29.85 GB | Dawn → midnight rain (vs H3 `57.5s`) |
| `T3 (Klein)` | FLUX.3 Klein INT8 | Swiss Typography (`2048×2048`) | 0 ref · 16 steps | **60.7s** | 7.51 GB | 27.60 GB | **100% clean** · zero stray glyphs |
| `T3 (H3)` | MiniMax-H3-Image | Swiss Typography (`2048×2048`) | 0 ref · 6 PDD | **41.0s** | 7.44 GB | 36.80 GB | 100% spelling, **stray giant 'L'** in center |
| `T7a` | FLUX.3 Klein INT8 | Resolution Scaling (`2048×2048`) | 0 ref · 16 steps | **57.3s** | 7.54 GB | 27.90 GB | 4.2 MP (vs H3 `20.8s`) |
| `T7b` | FLUX.3 Klein INT8 | Resolution Scaling (`3072×3072`) | 1 ref · 16 steps | **3m 56s** (`235.7s`) | 7.88 GB | 32.10 GB | 9.4 MP (vs H3 `1m 32s`) |
| `T4` | FLUX.3 Klein INT8 | Native 4K Watch (`4096×4096`) | 2 ref · 16 steps | **34m 33s** (`2072.6s`) | 7.95 GB | 34.68 GB | **9.7× slower** than H3 (`3m 34s`); 11 markers |
| `T5` | FLUX.3 Klein INT8 | Bounding Box Huge (`2560×1440`) | 2 ref · 16 steps | **88.8s** | 7.52 GB | 29.40 GB | Box `[580,420,940,920]` → giant watch |
| `T5b` | FLUX.3 Klein INT8 | Bounding Box Fixed (`2560×1440`) | 2 ref · 16 steps | **90.5s** | 7.53 GB | 29.45 GB | Box `[720,740,860,880]` → exact wrist size |
| `T6 (Klein)` | FLUX.3 Klein INT8 | 6-Ref Stress Test (`2560×1440`) | 6 ref · 16 steps | **3m 30s** (`210.4s`) | 7.87 GB | 30.35 GB | All 6 placed · **exact white/orange ref helmet** |
| `T6 (H3 OFF)` | MiniMax-H3-Image | 6-Ref Stress Test (`2560×1440`) | 6 ref · VAE OFF | **2m 19s** (`139.2s`) | 7.62 GB | 38.40 GB | Fast draft · cleaner faces, helmet orange bleed |
| `T6 (H3 ON)` | MiniMax-H3-Image | 6-Ref Stress Test (`2560×1440`) | 6 ref · VAE ON | **5m 44s** (`344.1s`) | 7.89 GB | 39.01 GB | Cleaner 6-ref faces · helmet orange bleed |

*Note on cold vs warm runs: Cold-load passes follow `POST /free` and a GPU cooldown to `<= 60°C`; warm passes increment `seed + 1` to avoid ComfyUI node caching.*

---

## Required Weights & Launch Flags

- **FLUX.3 Klein INT8 ConvRot Stack (`10.26 GB` total):**
  - `flux3-image-klein-int8-convrot.safetensors` (`5.43 GB`) → `ComfyUI/models/diffusion_models/`
  - `qwen3vl_4b_int8_convrot.safetensors` (`4.52 GB`) → `ComfyUI/models/text_encoders/`
  - `flux2-vae.safetensors` (`0.31 GB`) → `ComfyUI/models/vae/`
- **ComfyUI Launch Flags:**
  ```bash
  python main.py --lowvram --reserve-vram 1.0 --use-sage-attention
  ```
- **Licenses:**
  - `FLUX.3 Klein`: Black Forest Labs Non-Commercial / Commercial under `$5M/yr` (verify official license terms before commercial deployment).
  - `MiniMax-H3-Image`: MiniMax Community License (commercial under `$1M/yr`, no hosted API resale).
