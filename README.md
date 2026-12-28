<div align="center">

# ComfyUI Workflows
**My personal Workflows.**

![Main Artwork](./Images/main.png)
</div>

This repository is simply a place for me to keep and organize the ComfyUI Workflows I've developed and used over the years. Having learned so much from the community on Discord and Reddit, I'm happy to give something back by sharing my Workflows with everyone.

Feel free to use them, experiment with them, and customize them to suit your needs. Keep in mind that I’ve created this Workflows that suit my current setup (RTX 5060 16GB and 16GB of RAM). If you're using GGUF model formats, simply replace the corresponding loader nodes.

If you come across anything that could be improved or have suggestions you'd like to share, feel free to reach out here on GitHub or on Reddit (u/VictorDmAlves). I'm always open to feedback and new ideas.

If you'd like to stay up to date with changes and improvements to my Workflows, make sure to Watch this repository on GitHub.

> [!IMPORTANT]
> Legacy Workflows, those that are no longer in use nor used by me, can be found in versions prior to 2.0.

## Latest release

### 2.0
- Complete overhaul of the repository, including all images and Workflow presentations.
- Standardized Workflows to ensure a consistent look and structure across all models.
- Various Workflows adjustments and technical improvements.
- Removal of some `custom_nodes` that are no longer needed.

## Dependencies
I highly recommend using Straight lines in the `Lite Graph` settings under the `Graph` section, or hiding the connection lines entirely. All my Workflows were designed with these options in mind.

I'm not a fan of Subgraphs, and even less so of Nodes 2.0, so you won't be seeing either of them around here!

To use these Workflows as intended, you'll need to install the following custom node packs, some of which you probably already have:
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager).
- [ComfyUI Essentials](https://github.com/cubiq/ComfyUI_essentials).
- [ComfyUI's ControlNet Auxiliary Preprocessors](https://github.com/Fannovel16/comfyui_controlnet_aux/).
- [WAS Node Suite (Revised)](https://github.com/ltdrdata/was-node-suite-comfyui).
- [ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack).
- [ComfyUI-Inspire-Pack](https://github.com/ltdrdata/ComfyUI-Inspire-Pack).
- [KJNodes for ComfyUI](https://github.com/kijai/ComfyUI-KJNodes).
- [ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler).
- [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite).
- [Z-Image Power Nodes](https://github.com/martin-rizzo/ComfyUI-ZImagePowerNodes).
- [ComfyUI-Krea2Edit](https://github.com/lbouaraba/comfyui-krea2edit).
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy).

## Optional (Recommended)
I personally use only the Workflows marked with a "+" at the end of their names. These Workflows incorporate my own custom nodes, developed with the help of ChatGPT Pro, to optimize canvas space, simplify maintenance and integration of new models, and improve image quality.

To use these Workflows, you'll need to install the following:
- [ComfyUI VicNodes](https://github.com/VictorDmAlves/comfyui-vicnodes).

Also, I'm using the ClownsharKSampler to some of my Workflows. For that, you'll need to install the following:
- [RES4LYF](https://github.com/ClownsharkBatwing/RES4LYF).

## Tips and Tricks
- Change Models: For every model featured in this repository, I also provide dedicated Upscale Workflows. Beyond improving image quality and resolution, these Workflows allow you to reinterpret images using a different model, thanks to the second sampling pass. For example, you can take an image generated with ZImage Turbo and feed it directly into the Krea2 SeedVR2 Workflow. This allows you to apply Krea's visual characteristics while preserving as much of the original image's composition, appearance, and details as possible, thanks to the relatively low denoise value.
- Swap Characters: For Flux2 Klein, let's say you want to swap characters between X (a real-life photo) and Y (an art-style image). In that case, the best approach is to first replace X's background with plain white, then adjust X so it matches Y's art style as closely as possible. Once those two changes are in place, you can ask Klein to swap X with Y, while optionally preserving the original pose. Thanks to [arthan1011](https://www.reddit.com/r/comfyui/comments/1qs2h6p/replace_this_character_workflow_with_flux2_klein/) for this find.
- Upscale technique: For nearly all models, I've included an upscaling technique that combines tiled processing with SeedVR2. By dividing the image into smaller tiles, upscaling each one individually, and stitching them back together, this approach can produce truly impressive results, particularly in terms of detail and overall image quality. Thanks to [Wei Mao](https://www.youtube.com/watch?v=QHn6Qg59e8Y) for this find.

Folder with examples of this [Tips and Tricks](./Images/EXAMPLES/).

## Z-Image-Turbo (13 Workflows)
![Z-Image-Turbo Collage](./Images/Z-Image-Turbo.png)

My favorite model! Not only for its speed and image quality, but also for its consistency and prompt adherence. It's incredibly versatile. Although Z-Image Base is recommended for training, I don't plan to create a separate Workflow for it, as the Turbo version is already more than capable for my needs. I've also been loving creating LoRAs for this model, and I hope to share some of them with you all someday!

### Featured Custom Nodes
I've started using Wildcards to generate more dynamic and unique images, so I created a custom node to make better use of it. For now, I'm using entire prompts rather than individual keywords, switching between them to maintain a bit more control over the results. I'm also sharing some of the [Wildcards](./Wildcards/) I use with this model.

I've also created two Spatial Workflows using another of my custom nodes, which allows you to apply up to three different LoRAs to specific regions of an image, all within a single node. It gives you more control over where each LoRA is applied while helping maintain the integrity of the final image. My goal is to eventually bring this concept to all the models I use.

I also wanted to create a versatile node that would allow me to experiment with different parameters and configurations within a single Workflow, without being limited to a specific model. It makes comparing results much easier and allows you to export them either as individual images or as an XY Plot for a more comprehensive visual comparison.

### Workflows and Examples
Folder to the [Z-Image](./Workflows/Z-IMAGE/Z-Image-Turbo/) Workflows and README | Folder with example [Images](./Images/Z-IMAGE/Z-Image-Turbo/).

## MOSS-Image Base, SFT and Turbo (28 Workflows)
![MOSS-Image Collage](./Images/MOSS.png)

MOSS-Image is a 5B generation model developed by the OpenMOSS team. It stands out for its impressive ability to render text directly into images, advanced layout control, and support for long, detailed prompts. One of its most interesting features is the ability to interpret JSON-based layouts containing bounding boxes (BBoxes), allowing for more precise control over image composition. It can also be used as an Edit model, provided that you use the custom editing node and the LoRA trained for this purpose.

I've been really enjoying this model! It's incredibly impressive and versatile. I'm still exploring its capabilities, but so far, the results have been fantastic. All MOSS-Image derivatives (Base, SFT, and Turbo) are worth testing and evaluating; they bring different qualities and goals.

### Featured Custom Nodes
For this model, I chose to build a few nodes that would not only save space but also optimize the Workflow and make it easier to use.

I created a custom node designed to load multiple images within a single node, with the image itself and its mask (if used) as the outputs; this feature was very useful to use in conjunction with the Edit LoRA.

I've also created a custom Sampler dedicated entirely to this model, which works for any of its derivatives, that functions like a conventional Sampler but includes new and interesting features.

### Workflows and Examples
Folder to the [MOSS-Image](./Workflows/MOSS/) Workflows and README | Folder with example [Images](./Images/MOSS/).

## Krea2 Turbo (11 Workflows)
![Krea2 Turbo Collage](./Images/Krea2_Turbo.png)

In my opinion, Krea2 is one of the most impressive open models available in 2026. It delivers exceptional photorealism, while its Turbo variant offers an excellent balance of speed, quality, and flexibility. One of its most interesting features is the ability to interpret JSON-based layouts containing bounding boxes (BBoxes), allowing for more precise control over image composition.

I'm still learning how to get the most out of this model, and there are quite a few things I haven't explored yet, such as ControlNet integration. But one step at a time!

### Featured Custom Nodes
I developed a custom node, initially dedicated for this model, that combines all types of Sampler Selectors into a single node, allowing for more tailored customizations of the Sampler.

Just like Z-Image and MOSS-Image, I also created a custom Sampler entirely dedicated to Krea2 that functions like a conventional Sampler but includes new and interesting features such as prompt adherence so that the model follows the prompt used more effectively.

### Workflows and Examples
Folder to the [Krea2 Turbo](./Workflows/FLUX-2/Krea2%20Turbo/) Workflows and README | Folder with example [Images](./Images/FLUX-2/Krea2%20Turbo/).

## Klein2 4B and 9B (11 Workflows)
![Klein2 Collage](./Images/Klein2.png)

This is probably the model that has impressed me the most so far! It's incredibly easy to use, delivers spectacular image quality, and offers excellent generation speed.

One of its most impressive features is the ability to perform context-aware image editing, allowing you to make changes through natural language instructions, much like Gemini and ChatGPT. I believe this represents a major step forward for local image generation, especially considering how accessible and versatile this model is.

### Featured Custom Nodes
I developed a custom node that takes the concept of a SamplerCustomAdvanced and integrates it into a traditional KSampler, combining their features while adding further layers of customization to create a more comprehensive and dynamic Sampler. I use this node for many other Workflows as well.

I also created a set of custom nodes that allow for the bulk editing of a collection of images from a given folder, saving them sequentially into another folder. This process has saved me a significant amount of time when adapting and improving image samples for training; also extremely useful for captioning images.

In addition, I created a custom node that replaces the need to chain a separate VAE Encode and Set Reference Latent for every reference image, keeping Workflows compact and simple.

### Workflows and Examples
Folder to the [Klein2 4B and 9B](./Workflows/FLUX-2/Klein2%204B%20and%209B/) Workflows and README | Folder with example [Images](./Images/FLUX-2/Klein2%204B%20and%209B/).

## Ideogram 4.6 (10 Workflows)
![Ideogram 4.6 Collage](./Images/Ideogram46.png)

Ideogram 4.6 is a new interaction of the Ideogram model with a promising future! Fast, high-quality, and highly flexible, it is a model that is significantly less censored than its predecessors.

One of its biggest advantages is the ability to interpret JSON-based layouts containing bounding boxes (BBoxes), allowing you to specify exactly where different objects should appear within a scene. This gives you much greater control over image composition, which is one of the things I find most interesting about this model. Furthermore, this model is not restricted solely to the JSON-based layout language, as it is also capable of interpreting long, descriptive texts.

I'm still exploring the model and figuring out the best ways to work with it, but despite that, the results have been quite impressive! Unfortunately, for a number of reasons, including licensing, we likely won’t see any merged model base on it.

### Featured Custom Nodes
Just like the other models in this list, I also created a custom Sampler entirely dedicated to Ideogram 4.6 that functions like a conventional Sampler but includes new and interesting features, for example, by incorporating all the parameters necessary to create an image with this model, eliminating the need to use various other nodes in conjunction with SamplerCustomAdvanced.

Furthermore, drawing inspiration from my Z-Image’s Spatial LoRA, I’ve created a custom node that allows you to draw bounding boxes (BBoxes) and input prompts directly within them, streamlining the process of generating JSON-formatted text without ever having to leave the Workflow.

### Workflows and Examples
Folder to the [Ideogram 4.6](./Workflows/IDEOGRAM/Ideogram%204.6/) Workflows and README | Folder with example [Images](./Images/IDEOGRAM/Ideogram%204.6/).

## Qwen 2.1 Base and Turbo (13 Workflows)
![Qwen 2.1 Collage](./Images/Qwen21.png)

Qwen-Image 2.1 is a model developed by the Qwen team, bringing significant improvements in image quality, prompt understanding, text rendering, and high-resolution image generation. Beyond text-to-image generation, it also offers powerful image editing capabilities, allowing you to modify existing images through natural language instructions. With support for multiple reference images, you can change clothing, objects, environments, artistic styles, and other visual elements while maintaining better control over the original composition and subject identity.

One of its most interesting features is the ability to generate images at native 2K resolution, producing impressive levels of detail without necessarily requiring additional upscaling or a second sampling pass. I've been particularly impressed by its photorealistic results, especially at higher resolutions. The Turbo version is also surprisingly capable, delivering excellent image quality in just 8 steps!

For the Turbo model, I strongly recommend using its dedicated sigma schedule instead of a conventional scheduler. From my own tests, I've noticed a significant improvement in image quality with this approach.

### Featured Custom Nodes (WIP)
For now, I am testing a custom Sampler for the model, but the results are inconsistent; I am continuing to explore this approach. The goal is also to remove the custom sigma schedule from the Turbo model, by incorporating it directly into the Sampler instead.

### Workflows and Examples
Folder to the [Qwen 2.1](./Workflows/QWEN/) Workflows and README | Folder with example [Images](./Images/QWEN/).

## Wan 2.2 (10 Workflows)
![Wan 2.2 Collage](./Images/Wan22.png)
<details class="details-reset border rounded-2" align="center">
  <summary>🎬 Example Video</summary>
  
  <div align="center">
	<video src="https://github.com/user-attachments/assets/1ae683c9-6088-47b3-bf30-367c5f38506a" width="70%" poster=""> </video>
  </div>
</details>

Honestly, this model is extremely impressive! I'm genuinely surprised by its flexibility and realism, especially considering it's primarily designed for video generation. Combined with the huge collection of LoRAs available for it, WAN has proven to be a very capable and versatile model for both image and video generation.

I've been enjoying experimenting with its different capabilities, especially how well it handles image generation despite being a video-focused model. There's still plenty for me to explore, particularly with VACE and its more advanced features.

### Featured Custom Nodes
For this model, I focused on creating custom nodes to assist in the process of generating videos for the 5B model.

I developed tools to help adapt the necessary frames to achieve a specific video duration, as well as to handle the video composition itself, including the ability to save the end frame for use in subsequent video generations, thereby extending the video.

I also created a node that combines these videos into a single file, featuring a couple transition methods between them.

### Workflows and Examples
Folder to the [Wan 2.2](./Workflows/WAN/Wan%202.2) Workflows and README | Folder with example [Images](./Images/WAN/Wan%202.2/).

## SD-SDXL (13 Workflows)
![SD-SDXL Collage](./Images/SD-SDXL.png)

Still one of my favorite models for generating both illustrative and semi-photorealistic content! Despite having been around for quite some time, it remains incredibly versatile and capable of producing impressive results.

One of its biggest strengths is its massive ecosystem of Checkpoints, LoRAs, and other community resources. Whether you're looking for realistic photography, anime, digital illustrations, or something entirely different, there's probably a model or LoRA out there that fits exactly what you need.

And honestly, that's what makes this model so special. Even with newer and more advanced alternatives becoming available, it continues to be incredibly useful, especially when you want more control over the final result.

### Workflows and Examples
Folder to the [SD-SDXL](./Workflows/SD-SDXL/) Workflows and README | Folder with example [Images](./Images/SD-SDXL/).

## Anima Turbo (8 Workflows)
![Anima Collage](./Images/Anima.png)

Anima is an extraordinary model being developed by the folks at CircleStone Labs, in collaboration with Comfy Org. Currently in its 1.0 release, it already offers different variants, including Base, Aesthetic, and Turbo (the latter being my personal recommendation!).

I see a lot of potential in this model, especially when it comes to overall image quality, prompt adherence, and consistency in generating anime-style images. Although anime is clearly its main focus, I've also seen some surprisingly good results with more realistic styles.

I'm still exploring its capabilities and experimenting with different approaches to get the most out of it.

### Workflows and Examples
Folder to the [Anima](./Workflows/ANIMA/) Workflows and README | Folder with example [Images](./Images/ANIMA/).

## Made with ♥ from Brazil
![Thank you Artwork](./Images/main2.png)