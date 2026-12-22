# Hobart's Comfy Flows.

## Repository contents

The tracked graphs are organized as reusable presets, complete workflows, and third-party/native examples.

| Area | Contents |
|---|---|
| `Workflows/` | End-to-end image and 3D workflows. The 3D graphs support Pixal3D and TRELLIS.2, with optional text-to-image and Make-It-Animatable rigging branches. |
| `Presets/` | Reusable subgraphs for image generation, background removal, multiview generation, checkpoint/loaders, 3D generation, rigging, PBR materials, and texturing. |
| `3rdParty/` | Native or community-sourced example graphs, including PixelArtistry, UltraTex, and Stable Audio. |
| `wip/` | Local work-in-progress graphs. This directory is intentionally excluded from documentation and model inventories. |

### Workflow overview

| Workflow or preset area | What it does |
|---|---|
| [Pixal3D](Presets/3D/Pixal3D/) | Generates 3D meshes from a single image or 1x4 / 2x3 multiview layouts, with optional rigging workflows. |
| [TRELLIS.2](Presets/3D/Trellis2/) | Generates 3D meshes from an image or text prompt and can feed the result into Make-It-Animatable. |
| [Hunyuan3D-v2.1](Presets/3D/Hunyuan3D-v2.1/) | Converts an image to a mesh and an optional PBR-textured 3D model. |
| [UltraTex](Presets/3D/Ultratex/) | Textures a mesh with albedo and packed metallic/roughness maps from a reference image. |
| [Stable Material](Presets/3D/Materials/StableMaterial/) | Generates tileable or standard PBR basecolor, normal, height, roughness, and metallic maps from text prompts. |
| [Make-It-Animatable](Presets/3D/MakeItAnimatable/) | Adds automatic rigging to generated meshes. |
| [Image](Presets/Image/) | Provides text-to-image, background removal, and Stable Zero123 multiview generation subgraphs. |
| [Stable Audio](3rdParty/AudioStable/) | Generates MP3 audio from a text prompt with Stable Audio Open. |
| [Checkpoint presets](Presets/Checkpoints/) | Supplies alternative image-generation checkpoints, including FLUX.2 Klein, Juggernaut XL, Krea2, MOSS Image, Qwen Image, Pony Diffusion, and Z-Image Turbo. |
| [Loader presets](Presets/Loaders/) | Provides unified standard-model, GGUF, and dual-CLIP loading subgraphs. |

## ComfyUI extensions used by the workflows

The following custom-node extensions are referenced by the non-ignored workflow and preset JSON files in this repository.

| Extension | Used by / purpose | Nodes referenced | Project |
|---|---|---|---|
| Comfyroll Custom Nodes | 3D output-path construction and the text-to-image LoRA stack; `Presets/3D/Pixal3D/ImageTo3D.json`, `Presets/3D/Trellis2/ImageTo3D.json`, `Presets/Image/TextToImage.json` | `CR Integer To String`, `CR LoRA Stack`, `CR Apply LoRA Stack` | [GitHub](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) |
| comfyui-stable-materials | Generates tileable PBR material maps from text prompts; `Presets/3D/Materials/StableMaterial/TextToPBR.json` | `LoadStableMaterials`, `StableMaterialsGenerate` | [GitHub](https://github.com/P5ina/comfyui-stable-materials) |
| ComfyUI External Workflows | Loads referenced preset/sub-workflow graphs from the main workflows and other presets; including Hunyuan3D-v2.1 and UltraTex; `Workflows/**/*.json`, `Presets/**/*.json` | `ExternalWorkflow::…` | [GitHub](https://github.com/Hobart2967/ComfyUI-ExternalWorkflows) |
| ComfyUI-GGUF | GGUF checkpoint loader presets for FLUX.2 Klein and Z-Image Turbo; `Presets/Loaders/GGUF-Loader.json` and its checkpoint presets | `UnetLoaderGGUF`, `CLIPLoaderGGUF` | [GitHub](https://github.com/city96/ComfyUI-GGUF) |
| ComfyUI-JNodes | Model passthrough in text-to-image and output-directory lookup in rigged text-to-3D workflows | `JNodes_ModelInOut`, `JNodes_GetOutputDirectory` | [GitHub](https://github.com/JaredTherriault/ComfyUI-JNodes) |
| ComfyUI-MieNodes | Resolves input mesh paths for rigged image-to-3D workflows | `GetAbsolutePath\|Mie` | [GitHub](https://github.com/MieMieeeee/ComfyUI-MieNodes) |
| Stable Zero123 custom nodes | Generates multiview images from a square input image; `Presets/Image/ImageToMultiview.json` | `Stablezero123` | [GitHub](https://github.com/deroberon/stablezero123-comfyui) |
| comfyui-sg-nodes | Orders the rigging workflow after the mesh-generation step | `WaitForPassthrough` | [GitHub](https://github.com/sebagallo/comfyui-sg-nodes) |
| ComfyUI Make-It-Animatable | Auto-rigs generated 3D meshes in workflows with rigging enabled | `MakeItAnimatableRig` | [GitHub](https://github.com/speige/ComfyUI_Make-It-Animatable) |
| ComfyUI native Hunyuan3D / UltraTex subgraphs | Hunyuan3D-v2.1 mesh generation and UltraTex PBR texturing are shipped as tracked workflow subgraphs; no additional custom-node extension is declared for these graphs | Hunyuan3D-v2.1 and UltraTex subgraph nodes | [ComfyUI Hunyuan3D template](https://huggingface.co/Comfy-Org/hunyuan3D_2.1_repackaged) · [UltraTex](https://huggingface.co/Comfy-Org/UltraTex) |

Other node types in these files—including native TRELLIS.2/Pixal3D, MoGe, mesh processing, image, and sampling nodes—are provided by ComfyUI itself and are not separate extensions.

### Zero123Plus custom node

[StableZero123](https://github.com/deroberon/stablezero123-comfyui) generates multiple views from a single square input image. It is used by [Presets/Image/ImageToMultiview.json](Presets/Image/ImageToMultiview.json).

Before using the node, download both Hugging Face repositories **in full**, each into its own dedicated local folder. Preserve each repository's directory structure; do not distribute individual files across the usual model folders. For example, using the [Hugging Face CLI](https://huggingface.co/docs/huggingface_hub/guides/cli):

```powershell
hf download sudo-ai/zero123plus-v1.2 --local-dir "C:\ComfyUI\models\zero123plus-v1.2"
hf download sudo-ai/zero123plus-pipeline --local-dir "C:\ComfyUI\models\zero123plus-pipeline"
```

In the `Stablezero123` node, set `ckpt_name` to the local model folder (`C:\ComfyUI\models\zero123plus-v1.2` in this example) and `pipeline_name` to the local pipeline folder (`C:\ComfyUI\models\zero123plus-pipeline`). Replace these examples with the actual absolute paths on your system. The model folder must contain `model_index.json` and its component directories; the pipeline folder must contain `pipeline.py`.

The pipeline includes executable Python code, so only use a source you trust. These additional repositories are not included in the storage total below.

## Models and files used by the workflows

This inventory covers the workflow and preset JSON files in `Workflows/`, `Presets/`, and `3rdParty/`. Files under the git-ignored `wip/` directory are intentionally excluded. Checkpoint and loader presets provide alternatives; they are not all loaded at the same time. Sizes are rounded to decimal GB; local sizes are used where the repository does not record an upstream source.

**Total storage for all listed model files:** approximately **157.21 GB (146.41 GiB)**, with shared files counted once. This includes optional checkpoint preset alternatives, generic loader defaults, and the StableMaterials repository; it is not the minimum needed to run one workflow. The total excludes local input images, Zero123Plus repositories, and alternative full-precision UltraTex files.

### Diffusion models and checkpoints

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| Diffusion for the Pixal3D image-to-3D branch; `Workflows/3D/Pixal3D/*`, `Presets/3D/Pixal3D/ImageTo3D.json`, `3rdParty/PixelArtistry_Pixal3D_native.json` | 11.00 GB | `pixal3d_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/diffusion_models/pixal3d_bf16.safetensors) |
| StableMaterials text-to-PBR preset; `Presets/3D/Materials/StableMaterial/TextToPBR.json` | 12.36 GB | `gvecchio/StableMaterials` repository | [Download repository](https://huggingface.co/gvecchio/StableMaterials) |
| Diffusion for the TRELLIS.2 image-to-3D branch; `Workflows/3D/Trellis2/*`, `Presets/3D/Trellis2/ImageTo3D.json`, `3rdParty/PixelArtistry_Trellis2_native.json` | 5.25 GB | `trellis_2_int8_convrot.safetensors` | [Download](https://huggingface.co/Comfy-Org/TRELLIS.2/resolve/main/diffusion_models/trellis_2_int8_convrot.safetensors) |
| Pixal3D multiview image-to-3D branch; `Presets/3D/Pixal3D/ImageTo3D-Multiview.json`, `Presets/3D/Pixal3D/ImageTo3D-Multiview-2x3.json` | 5.20 GB | `pixal3d_multiview_int8_convrot.safetensors` | [Download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/diffusion_models/pixal3d_multiview_int8_convrot.safetensors) |
| Hunyuan3D-v2.1 mesh generation; `Presets/3D/Hunyuan3D-v2.1/ImageTo3D.json`, `Presets/3D/Hunyuan3D-v2.1/ImageToMesh.json` | 6.86 GB | `hunyuan_3d_v2.1.safetensors` | [Download](https://huggingface.co/Comfy-Org/hunyuan3D_2.1_repackaged/resolve/main/hunyuan_3d_v2.1.safetensors) |
| UltraTex PBR texturing; `Presets/3D/Ultratex/Texturize-Model.json`, `3rdParty/Ultratex-Texture-3D.json`, plus `Presets/3D/Hunyuan3D-v2.1/ImageTo3D.json` as a texturing stage | 9.44 GB | `flux-2-klein-base-9b_int8_convrot.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/diffusion_models/flux-2-klein-base-9b_int8_convrot.safetensors) |
| Optional UltraTex full-precision alternative | 18.16 GB | `flux-2-klein-base-9b_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/diffusion_models/flux-2-klein-base-9b_bf16.safetensors) |
| Stable Audio text-to-audio workflow; `3rdParty/AudioStable/TextToAudio.json` | 4.52 GB | `stable-audio-open-1.0.safetensors` | [Download](https://huggingface.co/Comfy-Org/stable-audio-open-1.0_repackaged/resolve/main/stable-audio-open-1.0.safetensors) |
| Checkpoint used by text-to-image and text-to-3D; `Workflows/Image/TextToImage.json`, `Workflows/3D/*/T-2-3D*.json`, `Presets/Checkpoints/Juggernaut XL-v9.json` | 7.11 GB | `Juggernaut-XL_v9_RunDiffusionPhoto_v2_RunDiffusion_Juggernaut-XL-v9.safetensors` | [Download](https://huggingface.co/RunDiffusion/Juggernaut-XL-v9/resolve/main/Juggernaut-XL_v9_RunDiffusionPhoto_v2.safetensors) |
| Checkpoint for the Krea2 Turbo text-to-image branch; `Workflows/Image/TextToImage.json`, `Presets/Checkpoints/Krea2 Turbo.json` | 13.14 GB | `krea2_turbo_fp8_scaled.safetensors` | [Download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors) |
| Optional checkpoint preset: `Presets/Checkpoints/Krea2 Raw.json` | 13.14 GB | `krea2_raw_fp8_scaled.safetensors` | [Download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_raw_fp8_scaled.safetensors) |
| Optional checkpoint preset: `Presets/Checkpoints/MOSS Image Base.json` (local name includes `MOSS Image`) | 5.41 GB | `moss_image_base_int8_convrot_MOSS Image.safetensors` | [Download](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_base_int8_convrot.safetensors) |
| Optional checkpoint preset: `Presets/Checkpoints/MOSS Image SFT.json` (local name includes `MOSS Image`) | 5.41 GB | `moss_image_sft_int8_convrot_MOSS Image.safetensors` | [Download](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors) |
| Optional checkpoint preset: `Presets/Checkpoints/Qwen-Image-Turbo 2.1.json` | 7.26 GB | `qwen_image_2.1_turbo_int8_convrot.safetensors` | [Download](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) |
| Optional checkpoint preset: `Presets/Checkpoints/Pony Diffusion V6 XL NSFW.json` | 6.94 GB | `v6.safetensors` | [Direct download](https://civitai.com/api/download/models/290640?fileId=228616) |
| Optional checkpoint preset: `Presets/Checkpoints/Flux.2_Klein_4B.json` (local filename is a descriptive alias) | 2.60 GB | `flux-2-klein-4b-Q4_K_M_Unsloth - FLUX.2-Klein-4B-GGUF (Distilled).gguf` | [Download](https://huggingface.co/unsloth/FLUX.2-klein-4B-GGUF/resolve/main/flux-2-klein-4b-Q4_K_M.gguf) |
| Optional checkpoint preset: `Presets/Checkpoints/Z-Image_Turbo_Q4_K.json` | 3.86 GB | `z_image_turbo-Q4_K.gguf` | [Download](https://huggingface.co/leejet/Z-Image-Turbo-GGUF/resolve/main/z_image_turbo-Q4_K.gguf) |
| Optional checkpoint preset: `Presets/Checkpoints/Z-Image_Turbo_Q6_K.json` | 5.39 GB | `z-image-turbo-Q6_K.gguf` | [Download](https://huggingface.co/unsloth/Z-Image-Turbo-GGUF/resolve/main/z-image-turbo-Q6_K.gguf) |

### Text encoders

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| Krea2 Turbo/Raw and Qwen Image Turbo 2.1 checkpoint presets | 5.24 GB | `qwen3vl_4b_fp8_scaled.safetensors` | [Download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors) |
| Stable Audio text-to-audio workflow | 0.85 GB | `t5-base.safetensors` | [Download](https://huggingface.co/ComfyUI-Wiki/t5-base/resolve/main/t5-base.safetensors) |
| MOSS Image Base/SFT checkpoint presets | 7.34 GB | `qwen3.5_9b_w4a8_gptq.safetensors` | [Download](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors) |
| FLUX.2 Klein and Z-Image Turbo checkpoint presets | 8.04 GB | `qwen_3_4b.safetensors` | [FLUX.2 Klein download](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) · [Z-Image Turbo download](https://huggingface.co/Comfy-Org/Z-Image-Turbo/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) |
| Generic loader preset CLIP selection | 0.34 GB | `fluxVaeSft_aeSft_Flux vae.sft.safetensors` | Upstream source not documented; local default |

### VAE

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| Pixal3D and TRELLIS.2 image-to-3D workflows; shape decoding | 1.10 GB | `trellis_2_shape_vae_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_shape_vae_bf16.safetensors) |
| Pixal3D and TRELLIS.2 image-to-3D workflows; texture decoding | 0.95 GB | `trellis_2_texture_vae_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_texture_vae_bf16.safetensors) |
| Krea2 Turbo/Raw checkpoint presets | 0.25 GB | `qwen_image_vae.safetensors` | [Download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) |
| Qwen Image Turbo 2.1 checkpoint preset | 0.68 GB | `qwen_image_2.1_vae_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) |
| MOSS Image Base/SFT checkpoint presets | 0.25 GB | `flux2-vae_small.safetensors` | [Download](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors) |
| FLUX.2 Klein checkpoint preset | 0.34 GB | `flux2-vae.safetensors` | [Download](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/main/split_files/vae/flux2-vae.safetensors) |
| UltraTex PBR texturing | 0.34 GB | `ultratex_flux2_vae_fp32.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/vae/ultratex_flux2_vae_fp32.safetensors) |
| Generic loader preset VAE default | 0.17 GB | `diffusion_pytorch_model.safetensors` | Upstream source not documented; local default |
| Z-Image Turbo Q4/Q6 checkpoint presets | 0.34 GB | `ae.safetensors` | [Download](https://huggingface.co/Comfy-Org/Z-Image-Turbo/resolve/main/split_files/vae/ae.safetensors) |

### CLIP Vision

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| Image conditioning in Pixal3D and TRELLIS.2 image-to-3D workflows | 1.22 GB | `dino_v3_L_naf_fp32.safetensors` | [Download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/clip_vision/dino_v3_L_naf_fp32.safetensors) |

### LoRA and conditioning files

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| UltraTex distillation LoRA; `Presets/3D/Ultratex/Texturize-Model.json`, `3rdParty/Ultratex-Texture-3D.json` | 1.96 GB | `flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors) |
| UltraTex albedo LoRA | 0.48 GB | `ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors) |
| UltraTex metallic/roughness LoRA | 0.48 GB | `ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/loras/ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors) |
| Pre-encoded UltraTex empty prompt; no separate text encoder is loaded | 0.025 GB | `flux-2-klein-9b_empty_prompt.safetensors` | [Download](https://huggingface.co/Comfy-Org/UltraTex/resolve/main/embeddings/flux-2-klein-9b_empty_prompt.safetensors) |

### Geometry estimation

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| MoGe-2 geometry and normal estimation in Pixal3D/TRELLIS.2 image-to-3D workflows | 0.66 GB | `moge_2_vitl_normal_fp16.safetensors` | [Download](https://huggingface.co/Comfy-Org/MoGe/resolve/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors) |

### Background removal

| Used for / workflows | Size | Workflow filename | Exact download |
|---|---:|---|---|
| Remove Background workflow and Pixal3D/TRELLIS.2 image-to-3D workflows. The TRELLIS.2 preset uses a legacy local name for these BiRefNet weights. | 0.88 GB | `birefnet.safetensors` / `SDXL 1.0_\General_BiRefNet Background Removal.safetensors` | [Download](https://huggingface.co/fashn-ai/BiRefNet/resolve/main/birefnet.safetensors) |

The generic loader defaults without documented upstream sources are included in the export; their displayed sizes are from the local files.

## Workflow sources and external inputs

| Workflow area | Source |
|---|---|
| Pixal3D, TRELLIS.2, Hunyuan3D-v2.1, MoGe, and Stable Audio model repositories | [Comfy-Org on Hugging Face](https://huggingface.co/Comfy-Org), with Stable Audio files under the [stable-audio-open-1.0_repackaged repository](https://huggingface.co/Comfy-Org/stable-audio-open-1.0_repackaged) |
| UltraTex paper and implementation | [UltraTex on arXiv](https://arxiv.org/abs/2609.23169), [UltraTex source project](https://github.com/yiboz2001/UltraTex), and [Comfy-Org UltraTex weights](https://huggingface.co/Comfy-Org/UltraTex) |
| Hunyuan3D-v2.1 weights | [Comfy-Org Hunyuan3D 2.1 repackaged](https://huggingface.co/Comfy-Org/hunyuan3D_2.1_repackaged) |
| StableMaterials PBR generation | [gvecchio/StableMaterials](https://huggingface.co/gvecchio/StableMaterials) and [comfyui-stable-materials](https://github.com/P5ina/comfyui-stable-materials) |
| Zero123Plus multiview generation | [sudo-ai/zero123plus-v1.2](https://huggingface.co/sudo-ai/zero123plus-v1.2), [sudo-ai/zero123plus-pipeline](https://huggingface.co/sudo-ai/zero123plus-pipeline), and [stablezero123-comfyui](https://github.com/deroberon/stablezero123-comfyui) |
| Stable Audio T5 text encoder | [ComfyUI-Wiki T5 base](https://huggingface.co/ComfyUI-Wiki/t5-base) |
| Character turnaround-sheet inputs | [ComfyUI workflow templates turnaround-sheet example](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_google_nano_banana_create_turnaround_sheet.json) |
| Background removal weights | [fashn-ai/BiRefNet](https://huggingface.co/fashn-ai/BiRefNet) |
| Community/native workflow references | [PixelArtistry models and Discord](https://pixel-artistry.com/discord), [ComfyUI workflow-template repository](https://github.com/Comfy-Org/workflow_templates) |
