# pi-H3 workflows (ComfyUI)

**English** | [日本語](README.md)

Version: V1 (2026-11-28)

ComfyUI workflows for pi-H3 (MiniMax H3 sped up to run in 2 or 4 steps), used in the videos of the YouTube channel **AI is in Wonderland**. They make videos with sound. The workflows are free to use.

The nodes keep their original ComfyUI names (English); the notes inside the workflow files (the "read first" boxes) are in Japanese. This page has the same information in English.

## Video and article

- YouTube (Japanese): https://youtu.be/MV8GNW9q0f0
- note (Japanese article): https://note.com/modern_macaw478/n/n104806176b09

## Two workflows

| Workflow | What it does |
|---|---|
| **ti2v** (text / image to video) | From text, from a first frame, or from a first and a last frame. To skip an image, bypass its whole group (First Frame / Last Frame). |
| **r2v** (reference to video) | From reference images (1-2, e.g. a character turnaround sheet). Reference 2 is bypassed; un-bypass the "Reference 2 (un-bypass to use)" group only when you use it. |

In both, you type the length in **seconds**; a Math Expression node works out the frame count.

## Your GPU and the workflow file

Open the one file in `workflows/` that matches your GPU (the files differ only in the Spark node).

| Your GPU | ti2v | r2v |
|---|---|---|
| RTX 30 series, RTX A6000, etc. | pi-H3_ti2v_2step_4step_RTX30_SM86.json | pi-H3_r2v_2step_4step_RTX30_SM86.json |
| RTX 40 series, RTX 6000 Ada, etc. | pi-H3_ti2v_2step_4step_RTX40_SM89.json | pi-H3_r2v_2step_4step_RTX40_SM89.json |
| RTX 50 series, RTX PRO Blackwell, etc. | pi-H3_ti2v_2step_4step_RTX50_SM120.json | pi-H3_r2v_2step_4step_RTX50_SM120.json |

You can check your GPU's name in Task Manager → Performance → GPU. If your GPU is not in the table, select the Spark node and press Ctrl+B (bypass). It runs slower, but it runs.

ComfyUI 0.45.0 or newer is required.

## Custom nodes (2)

**ComfyUI-piFlow** (1.4.2 or newer): runs pi-H3

ComfyUI **Manager** → Custom Nodes Manager → search `piflow` → **ComfyUI-piFlow** (by Lakonik) → Install

[github.com/Lakonik/ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow)

**ComfyUI-Spark-H3**: sparse attention that makes it faster (Spark)

Search `Spark-H3` in the Manager → Install (it fetches files from GitHub during the install, so you need an internet connection).

[github.com/zechengtang/Spark-H3](https://github.com/zechengtang/Spark-H3)

Restart ComfyUI after installing.

Spark-H3 installs the Spark node that fits your GPU (the node names end in SM86, SM89 or SM120). It is only for NVIDIA RTX 30, 40 and 50 series (and the professional RTX cards of the same generations). Open the workflow file that matches your GPU.

## Models to download

**models/diffusion_models** (21.0 GB)

You need only one of the two (normally int8_convrot)

[minimax_h3_fl2va_pruned_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors)

[minimax_h3_fl2va_pruned_fp8_scaled](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_fp8_scaled.safetensors)

**models/text_encoders** (15.7 GB)

[qwen3vl_32b_minimax_h3_nvfp4_awq](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors)

**models/vae** (2.8 GB, 0.6 GB)

[minimax_h3_video_vae_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors)

[minimax_h3_audio_vae_fp32](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors)

**models/loras** (2.2 GB each; only the one you use)

[pi_h3_2step_dwd_adapter_int8_convrot](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_2step_dwd_adapter_int8_convrot.safetensors)

[pi_h3_4step_dwd_adapter_int8_convrot](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_4step_dwd_adapter_int8_convrot.safetensors)

The same model files work on RTX 30, 40 and 50 series. The text encoder (nvfp4) is especially fast on RTX 50 series. The int8_convrot main model (diffusion_models) needs PyTorch built for CUDA 13.0 (cu130). If you cannot use it, use the fp8_scaled version above instead (choose it again in Load Diffusion Model).

## Model folders

Put the downloaded files into these folders inside your ComfyUI folder. Then restart ComfyUI, or press R in the ComfyUI screen to reload.

```
ComfyUI/
└─ models/
   ├─ diffusion_models/
   │   └─ minimax_h3_fl2va_pruned_int8_convrot.safetensors
   ├─ text_encoders/
   │   └─ qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
   ├─ vae/
   │   ├─ minimax_h3_video_vae_int8_convrot.safetensors
   │   └─ minimax_h3_audio_vae_fp32.safetensors
   └─ loras/
       ├─ pi_h3_2step_dwd_adapter_int8_convrot.safetensors
       └─ pi_h3_4step_dwd_adapter_int8_convrot.safetensors
```

You only need the LoRA adapter you use. To compare 2 and 4 steps, put both in.

## How to use (short)

1. Drag the workflow file into the ComfyUI screen to open it.
2. Read the "read first" note (in Japanese) first.
3. Change the orange boxes (images, length in seconds, prompt) and press Run. Type the seconds into the Float node of the "Length (seconds → frames)" group.
4. How to switch between 2 and 4 steps is in a note inside the workflow (change 4 settings together).

r2v (from reference images) is not covered by the official instructions. In our tests, the face, hair clips and outfit matched the turnaround sheet. With 2 steps, the camera tends to move in closer than the prompt asks.

## Licences

- Workflows: Apache License 2.0 (`LICENSE`). The original workflow and our changes are listed in `NOTICE`.
- Models: [MiniMax H3 Community License](https://huggingface.co/Lakonik/pi-H3/blob/main/LICENSE.md). **The EU, the UK, South Korea and the US are not among the permitted regions.** Commercial products and services must show "MiniMax H3" on screen, and you need permission if your yearly revenue is over 20 million US dollars. Read the licence at the link for details. The models are not included in this repository.
