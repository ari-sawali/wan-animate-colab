# Wan 2.2 Animate — Motion Control Gratis (Colab)

Transfer gerakan dari video referensi ke gambar karakter — fitur ala **Kling Motion Control**, tapi open-source, tanpa kredit, tanpa watermark.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ari-sawali/wan-animate-colab/blob/master/wan_animate_colab.ipynb)

## Isi
- `wan_animate_colab.ipynb` — notebook utama (7 cell: cek GPU → install → download model → start ComfyUI → Gradio UI)
- `workflows/wan_animate_api.json` — workflow API terbukti (Kijai WanVideoWrapper, GGUF Q3_K_M, block-swap 40, sdpa) untuk Gradio
- `workflows/wan_animate_gui.json` — workflow GUI 12GB-VRAM untuk dibuka manual di ComfyUI

## Spesifikasi
- Model: **Wan2.2-Animate-14B GGUF Q3_K_M** (QuantStack, ~8.6 GB) + UMT5-XXL fp16 + Wan2.1 VAE + CLIP Vision H + LoRA relight & LightX2V
- Runtime: Google Colab **T4 15 GB** (free tier) — setup ±15–25 mnt, generate 5 dtk @480p ±5–15 mnt
- Output: mp4 base 16 FPS + versi interpolated (RIFE), tersimpan di `ComfyUI/output/` dan di-copy ke Drive `wan-animate/outputs/` bila Drive ter-mount

## Tips kualitas
- Pose gambar karakter harus mirip pose frame awal video referensi (faktor #1).
- Video referensi: 1 orang, 3–15 detik, gerakan jelas, jangan banyak potongan kamera.
- OOM di T4 → resolusi 384, durasi ≤5 detik.

## Kredit & lisensi
- Model Wan2.2: Alibaba Wan Team, Apache 2.0
- Workflow & nodes: Kijai (ComfyUI-WanVideoWrapper), QuantStack (GGUF)
- Adaptasi Colab dari setup Kaggle T4 terbukti: `architectum/wan-2.2-animate-comfyui-kaggle`
