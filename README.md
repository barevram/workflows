# BareVRAM — Free 8 GB VRAM ComfyUI Workflows & Telemetry

Independent local AI video hardware benchmarks on consumer GPUs (**RTX 3070 Laptop · 8 GB VRAM · 32 GB System RAM · $0 Cloud**).

- **YouTube Channel:** [youtube.com/@barevram](https://www.youtube.com/@barevram)
- **Zero Paywall:** Every tested `.json` workflow and full telemetry table is linked here free.

---

## Episodes

### [EP003 — A 35 GB AI Image Model on an 8 GB Laptop (MiniMax-H3-Image Studio)](./EP003_MiniMax_H3_Studio/)
- **Key Discovery:** Running **`MiniMax-H3-Image`** (`35.2 GB` total weights) locally on **8 GB VRAM** with **zero LoRAs**, **zero FaceSwap**, and **zero ControlNet** — up to native **`16.8 MP` (`4096×4096`)** in `2m 22s` (1-Ref) / `3m 34s` (2-Ref Watch Print) at `7.56 GB` peak VRAM (**0 OOM**).
- **One-Cable Speed Hack:** Unplugging the `VAE` wire on `MiniMaxH3ImageConditioning` cuts 4-Reference render time by **`53%`** (`3m 34s → 1m 41s`, **`2.1×` faster**) for fast drafting; plug it back in for final 1:1 hero lock.
- **5 Studio Rules:** `ManualSigmas (pdd_sigmas)`, `euler` only (never `res_multistep`), `VAE` wire toggle, clean modern digital references, and `VAEDecodeTiled (512)` + System-Managed NVMe Page File (`40.4 GB` Commit Charge).

### [EP002 — Your GPU Isn't the Problem. Your RAM Is. (The RAM Wall)](./EP002_The_RAM_Wall/)
- **Key Discovery:** `MiniMax H3` throws a **fake CUDA Out of Memory** error at only `7.01 / 8.00 GB` VRAM when Windows Commit Charge hits `31.76 / 31.81 GB` (Page File OFF).
- **The 16 GB Laptop Trap:** On `16 GB` RAM + Auto Page File, `LTX-2.5 22B` does not crash — it streams **`223.2 GB` of NVMe SSD reads** (`0.62 GB` written, `0.3%` of disk I/O) to render one 5-second 480p clip (`+55%` slower: `45.2s → 70.0s`).
- **22 Local Benchmarks:** 16 RAM-matrix tests (`R1`–`R4`) + 6 multi-scene verification runs (`SIMPLE-01` & `DAYLIGHT-01`) across `Wan 2.2 TI2V-5B (Q4_K_M)`, `LTX-2.5 22B`, and `MiniMax H3`.

### [EP001 — LTX-2.5 22B vs MiniMax H3 on 8 GB VRAM](./EP001_LTX25_vs_MiniMax_H3/)
- **Winning 8 GB Recipe:** `LTX-2.5 22B` (`INT8_ConvRot`) **480p → 2× Latent Spatial Upscaler (`1664×960`)** in **`1m 49s`** (`2.7×` faster than direct 1080p, zero letterbox bars, cleaner rain audio).
- **Hidden Bottleneck:** All 15 runs peaked between **`41.7 GB` and `44.6 GB` Windows Commit Charge** — `32 GB` physical RAM requires a System-Managed **NVMe Page File** or both models crash.
- **Audio Hallucination Fix:** MiniMax H3 requires its structured audio prompt schema (`dialogue: N/A | non_diegetic_music: N/A`) to prevent unprompted speech/piano tracks.

---

## Required Launch Flags (8 GB VRAM + 32 GB RAM)

```bash
python main.py --lowvram --reserve-vram 1.0 --use-sage-attention
```

- **Windows Virtual Memory (Page File):** Set to *System Managed* on an internal PCIe NVMe SSD with at least **40+ GB free space** (keeps SLC read cache active and total Windows Commit Limit ≥ `55 GB`).
- **Benchmark Protocol:** `POST /free` → GPU cooldown to `≤ 60°C` → Cold Load pass → Warm Render pass (`seed + 1` to prevent node cache hits).
