# 🎨 Ideogram 4.6 (Text-to-Image & Multi-Image Edit) in Google Colab

This repository provides a ready-to-use Google Colab notebook for running **Ideogram 4.6** powered by ComfyUI. Using T4-friendly `int8_convrot` quantized checkpoints alongside the **Qwen3-VL-8B** encoder, **Magic Prompt LoRA**, and **FLUX.2 VAE**, you can generate photorealistic images with accurate typography in just 12 steps and edit single or multiple images with **Ideogram 4.6 Snapback**—completely free on a Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=soon)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1YU_p1_rI_kdQ1znlSDjAolBbnulHSCit?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/Ideogram-4.6-dev-in-Google-Colab/blob/main/Ideogram_4_6_dev_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/YTKXEWH62T6MC)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete Ideogram 4.6 ComfyUI Text-to-Image and Image Edit pipelines into 4 automated cells:

1. **⚙️ Setup Environment**: Automatically installs the latest ComfyUI, `aria2`, `uv`, and `xformers` optimized for Google Colab T4 GPUs.
2. **📥 Smart Auto-Model Downloader (4 Assets)**: Automatically resolves public Hugging Face mirrors and downloads all 4 T4-friendly models into the exact ComfyUI directories using Aria2c (with automatic `huggingface_hub` retry fallback and file-size verification):
   * **UNet:** `ideogram_4.6_int8_convrot.safetensors`
   * **Text Encoder:** `qwen3vl_8b_int8_convrot.safetensors`
   * **Magic Prompt LoRA:** `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors`
   * **VAE:** `flux2-vae.safetensors`
3. **🎨 Text to Image (Cell 3)**:
   * **Exact Typography & Color Control:** Put exact words you want printed inside `"quotes"` and optionally include `#HEX` color codes directly in your prompt.
   * **Built-in Magic Prompt (`MAGIC_PROMPT`):** Automatically expands short prompts into detailed Ideogram 4.6 captions via `Ideogram46MagicPrompt` and displays the expanded caption inline—or uncheck it to send your exact wording verbatim.
   * **Fast 12-Step Ideogram 4 Scheduler:** Runs with `STEPS = 12`, `euler` sampler, and native `Ideogram4Scheduler` defaults (`MU = 1.25`, `STD = 2.25`, `ALPHA = 0.25`) on a `--lowvram` ComfyUI backend.
   * **Flexible Sizing & Auto-Download:** Pick from 7 aspect ratios (`1:1`, `2:3`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`), scale from `1`–`4` MP (aligned to multiples of `32`), preview inline, and auto-download results.
4. **🖌️ Single & Multi-Image Edit with Snapback (Cell 4)**:
   * **Single or Multi-Image Uploads:** Upload 1 source image to edit, or select multiple images at once (`Image 1` = edit target, `Image 2+` = extra references you can mention by slot, e.g., `the jacket from image 2`).
   * **Ideogram 4.6 Snapback:** Preserves unchanged pixels from your primary source image so edits stay crisp and natural, with configurable `CHANGE_THRESHOLD` (`15`), `BLUR` (`8`), `FEATHER` (`60`), and `SHADE_MATCH` (`True`).
   * **Smart Reuse & Multiple-of-32 Resize:** Uncheck `UPLOAD_NEW_IMAGES` to re-run your last uploaded image(s) with a new prompt, and enable `RESIZE_TO_MULTIPLE_32` when uploading images whose dimensions are not divisible by 32.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Setup Environment)** to install ComfyUI and all required packages.
4. Run **Cell 2 (Download Models)** to automatically fetch all 4 Ideogram 4.6 model files.
5. **For Text to Image (Cell 3):**
   * Type your description in `PROMPT` (put exact text in `"quotes"` and optional `#HEX` colors).
   * Keep `MAGIC_PROMPT` checked to auto-expand short prompts (or uncheck it to use your exact prompt as-is).
   * Choose your `ASPECT_RATIO` and `MEGAPIXELS` (keep `MEGAPIXELS = 1` on free T4 if you hit Out of Memory), leave the scheduler defaults (`STEPS = 12`, `euler`, `MU = 1.25`, `STD = 2.25`, `ALPHA = 0.25`), and click **Play**.
6. **For Image Edit (Cell 4):**
   * Keep `UPLOAD_NEW_IMAGES` checked to upload 1 or more images (or uncheck it to reuse your previously uploaded image(s)).
   * Describe only what you want changed in `PROMPT` (for multi-image edits, reference slots like `image 2`).
   * Keep `MAGIC_PROMPT` and the Snapback defaults (`15 / 8 / 60 / SHADE_MATCH = True`) enabled, check `RESIZE_TO_MULTIPLE_32` if your photo size isn't divisible by 32, and click **Play**.

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Ideogram 4.6 Models:** [ideogram-ai / Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
* **Text Encoder & VAE:** [Comfy-Org / Qwen3-VL](https://huggingface.co/Comfy-Org/Qwen3-VL) & [Comfy-Org / Ideogram-4](https://huggingface.co/Comfy-Org/Ideogram-4)
* **Core Engine:** [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
