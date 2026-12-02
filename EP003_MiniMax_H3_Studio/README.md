# EP003 — A 35 GB AI Image Model on an 8 GB Laptop (MiniMax-H3-Image Studio Workflow)

Free ComfyUI workflow, 5 battle-tested 8 GB VRAM rules, and full measured telemetry for running **MiniMax-H3-Image** (`35.2 GB` total weights) locally on an **8 GB VRAM laptop GPU** with **zero LoRAs**, **zero FaceSwap**, and **zero ControlNet**.

- **Watch EP003 on YouTube:** [youtube.com/@barevram](https://www.youtube.com/@barevram)
- **Workflow File:** [`BareVRAM_MiniMaxH3_Image_8GB_Studio.json`](./BareVRAM_MiniMaxH3_Image_8GB_Studio.json)

---

## Test Bench & Required Launch Flags

- **GPU:** NVIDIA GeForce RTX 3070 Laptop GPU (`8 GB` GDDR6 VRAM · `125 W` TGP)
- **System RAM:** `32 GB` DDR4 (`3200 MHz`)
- **Storage:** Internal PCIe NVMe SSD (Windows Virtual Memory / Page File set to **System Managed**, `40+ GB` free space)
- **Weights (`35.2 GB` total):**
  - DiT: `minimax_h3_image_pruned_int8_convrot.safetensors` (`19.54 GB`)
  - Text/Vision Encoder: `qwen3_vl_32b_nvfp4_awq.safetensors` (`14.61 GB`)
  - VAE: `minimax_h3_image_vae_fp16.safetensors` (`1.09 GB`)
- **Launch Command:**

```bash
python main.py --lowvram --reserve-vram 1.0 --use-sage-attention
```

> **License Note:** `MiniMax-H3-Image` is released under the MiniMax-H3-Image Community License (free for commercial projects under $1M annual revenue; hosted API/SaaS services excluded).

---

## The 5 Rules for 8 GB VRAM Studio Control

1. **Use `SamplerCustomAdvanced` + `ManualSigmas` (`pdd_sigmas`), never default `KSampler`:**
   The checkpoint header declares `pdd_steps: 6` and exact sigmas:
   `1.0, 0.9675237, 0.8875485, 0.75, 0.5327739, 0.2320089, 0.0`
   Default `KSampler` (`simple`) produces mushy 1024p outputs; `ManualSigmas` snaps native `2048×2048` into razor-sharp focus in `20.8s`.
2. **Use `euler` ONLY — never `res_multistep`:**
   Controlled same-seed A/B (`seed=5001`) proved `res_multistep` over-sharpens and burns contrast on 6-step PDD sigmas. `euler` renders clean native `2560×1440` in `17.0s`.
3. **The One-Cable Speed Hack (`VAE` Wire Toggle on `MiniMaxH3ImageConditioning`):**
   - **Drafting / Iteration (`VAE` Unplugged):** `4-Ref` render drops from **`3m 34s` → `1m 41s`** (**`-53%` / `2.1×` faster**), keeping ~95% visual consistency.
   - **Final Hero Lock (`VAE` Plugged In):** Reconnect the `VAE` wire on your winning prompt/seed for 1:1 pixel-level face, eye, and fabric fidelity.
4. **Always Use Clean Modern Digital Reference Images:**
   Never feed vintage film grain, dust, scratches, or baked-in text into `<Picture 1–4>` slots — H3 will lock those artifacts onto every downstream scene. Shoot clean neutral references and grade in post.
5. **Use `VAEDecodeTiled` (`tile_size=512`, `overlap=64`) + System-Managed NVMe Page File:**
   Unlocks native **`9.4 MP` (`3072×3072`)** and **`16.8 MP` (`4096×4096`)** on `8 GB` VRAM (`7.51–7.56 GB` peak VRAM, **0 OOM**). Peak Windows Commit Charge hits **`37.1–40.4 GB`**, so `32 GB` RAM machines require a System-Managed NVMe Page File.

---

## Measured Telemetry Summary (RTX 3070 8 GB · 32 GB RAM)

### 1. Native Resolution Scaling (`euler` + `pdd_sigmas` + `VAEDecodeTiled`)

| Resolution | Megapixels | Setup | Render Time | Peak VRAM | Peak Commit Charge | Status |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| `2560×1440` (2K 16:9) | `3.7 MP` | Text-to-Image (`P1b`) | `17.0s` | `7.34 GB` | `37.1 GB` | PASS |
| `2048×2048` (2K 1:1) | `4.2 MP` | Text-to-Image (`T1c`) | `20.8s` | `7.40 GB` | `37.4 GB` | PASS |
| `3072×3072` (9.4 MP) | `9.4 MP` | 1-Ref (`T4a`) | `1m 32s` | `7.51 GB` | `39.1 GB` | PASS |
| `4096×4096` (16.8 MP) | `16.8 MP` | 1-Ref (`T4b`) | `2m 22s` | `7.56 GB` | `40.4 GB` | PASS |
| `4096×4096` (16.8 MP) | `16.8 MP` | 2-Ref Watch Print (`W3c`) | `3m 34s` | `7.56 GB` | `40.4 GB` | PASS |

### 2. Multi-Reference Scaling & One-Cable VAE Speed Hack (`2560×1440`)

| Test | Reference Slots | `VAE` Wire | Render Time | Speedup | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `P1b` | `0 Refs` (T2I) | N/A | `17.0s` | — | Clean 16:9 baseline |
| `T2b` | `1 Ref` | ON | `38.2s` | — | Single-subject lock |
| `W3a` | `2 Refs` | ON | `1m 51s` | — | Product + Surface lock (`2560×1440`) |
| `M1` | `4 Refs` | **ON** | **`3m 34s`** | `1.0×` | 1:1 hero facial & fabric lock |
| `M2` | `4 Refs` | **OFF** | **`1m 41s`** | **`2.1×` (`-53%`)** | Fast iteration draft mode |
| `M4` | Relight (1 Ref) | **OFF** | `57.5s` | — | Dawn platform → Midnight rain relight |

> **Note on Cold vs Warm Runs:** First run after `POST /free` includes ~`35–45s` disk-to-RAM weight staging for the `35.2 GB` stack. All timings above represent warm render passes (`seed + 1`) after models are staged in system RAM.
