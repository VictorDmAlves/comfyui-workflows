<div align="center">

# Available Workflows (13 Workflows)

| Nº | Workflow | Description | Custom Nodes |
|---|---|---|---|
| 01 | TXT2IMG | A straightforward text-to-image Workflow for Stable Diffusion and SDXL, featuring checkpoint loading, optional LoRAs, configurable latent dimensions, and positive and negative prompts. | rgthree-comfy, ComfyUI_essentials. |
| 02 | TXT2IMG+ | An enhanced version of TXT2IMG featuring the Unified Model Loader (Checkpoint), Latent Size Picker, Hybrid Sampler, optional custom sampler selection, and a persistent image gallery. | ComfyUI VicNodes. |
| 03 | IMG2IMG | An image-to-image Workflow for refining or transforming existing images, with image resizing, adjustable denoise, optional LoRAs, and ControlNet guidance using compatible models. | comfyui_controlnet_aux, rgthree-comfy, ComfyUI-KJNodes. |
| 04 | IMG2IMG+ | An enhanced IMG2IMG Workflow featuring unified checkpoint loading, integrated VAE encoding and resizing, Hybrid Sampler, optional ControlNet guidance, a persistent image gallery, and Visual Compare. | comfyui_controlnet_aux, ComfyUI VicNodes. |
| 05 | Inpaint | A Workflow for editing selected areas of an image using a mask or optional Florence2-based segmentation, mask refinement, inpaint conditioning, and Differential Diffusion. | rgthree-comfy, ComfyUI-KJNodes, ComfyUI-Florence2, ComfyUI_essentials. |
| 06 | Inpaint+ | An enhanced Inpaint Workflow featuring unified checkpoint loading, optional Florence2-based segmentation, adjustable mask growth and blur, Differential Diffusion, Hybrid Sampler, a persistent image gallery, and Visual Compare. | ComfyUI-KJNodes, ComfyUI-Florence2, ComfyUI_essentials, ComfyUI VicNodes. |
| 07 | Outpaint | A Workflow for extending images beyond their original boundaries, with configurable padding and feathering, mask preview, inpaint conditioning, and Differential Diffusion. | rgthree-comfy, ComfyUI_essentials. |
| 08 | Outpaint+ | An enhanced Outpaint Workflow featuring unified checkpoint loading, adjustable image padding and feathering, Differential Diffusion, Hybrid Sampler, a persistent image gallery, and Visual Compare. | ComfyUI_essentials, ComfyUI VicNodes. |
| 09 | SeedVR2 | An image enhancement Workflow combining model-based upscaling, a second sampling pass for detail refinement, optional ControlNet guidance, and an optional SeedVR2 enhancement stage. | comfyui_controlnet_aux, rgthree-comfy, ComfyUI-SeedVR2_VideoUpscaler. |
| 10 | SeedVR2+ | An enhanced version of SeedVR2 featuring unified checkpoint loading, Hybrid Sampler for the refinement pass, optional SeedVR2 enhancement, a persistent image gallery, and Visual Compare. | comfyui_controlnet_aux, ComfyUI-SeedVR2_VideoUpscaler, ComfyUI VicNodes. |
| 11 | Tile SeedVR2 | A tiled image enhancement Workflow combining model-based upscaling, a second sampling pass, optional ControlNet guidance, and optional tile-based SeedVR2 processing for larger images. | rgthree-comfy, ComfyUI Impact Pack, ComfyUI-SeedVR2_VideoUpscaler, ComfyUI_essentials. |
| 12 | Tile SeedVR2+ | An enhanced version of Tile SeedVR2 featuring unified checkpoint loading, Hybrid Sampler, optional tiled SeedVR2 processing and image reassembly, a persistent image gallery, and Visual Compare. | comfyui_controlnet_aux, ComfyUI-SeedVR2_VideoUpscaler, ComfyUI VicNodes. |
| 13 | Experiment Studio+ | A Workflow designed for testing and comparing generation parameters through Experiment Studio, featuring unified checkpoint loading, Latent Size Picker, Hybrid Sampler, optional custom sampler selection, and a persistent image gallery. | ComfyUI VicNodes. |

</div>

> [!IMPORTANT]
> FWI, the red rectangle on the model-loading nodes appears because I no longer have that model specified in the Workflow.

<div align="center">

## SS TXT2IMG

![SS TXT2IMG](../../Images/SD-SDXL/Workflows/sd-sdxl_txt2img.png)

## SS TXT2IMG+

![SS TXT2IMG+](../../Images/SD-SDXL/Workflows/sd-sdxl_txt2img+.png)

## SS IMG2IMG

![SS IMG2IMG](../../Images/SD-SDXL/Workflows/sd-sdxl_img2img.png)

## SS IMG2IMG+

![SS IMG2IMG+](../../Images/SD-SDXL/Workflows/sd-sdxl_img2img+.png)

## SS Inpaint

![SS Inpaint](../../Images/SD-SDXL/Workflows/sd-sdxl_inpaint.png)

## SS Inpaint+

![SS Inpaint+](../../Images/SD-SDXL/Workflows/sd-sdxl_inpaint+.png)

## SS Outpaint

![SS Outpaint](../../Images/SD-SDXL/Workflows/sd-sdxl_outpaint.png)

## SS Outpaint+

![SS Outpaint+](../../Images/SD-SDXL/Workflows/sd-sdxl_outpaint+.png)

## SS SeedVR2

![SS SeedVR2](../../Images/SD-SDXL/Workflows/sd-sdxl_seedvr2.png)

## SS SeedVR2+

![SS SeedVR2+](../../Images/SD-SDXL/Workflows/sd-sdxl_seedvr2+.png)

## SS Tile SeedVR2

![SS Tile SeedVR2](../../Images/SD-SDXL/Workflows/sd-sdxl_tile_seedvr2.png)

## SS Tile SeedVR2+

![SS Tile SeedVR2+](../../Images/SD-SDXL/Workflows/sd-sdxl_tile_seedvr2+.png)

## SS Experiment Studio+

![SS Experiment Studio+](../../Images/SD-SDXL/Workflows/sd-sdxl_experiment+.png)

</div>