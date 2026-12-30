# MotionSmith LensArt for Unity

[![MotionSmith LensArt for Unity](docs/hero.png)](https://www.motionsmithai.com/p/motionsmith-unity.html)

AI scene texturing inside the Unity Editor. Frame a mesh with a camera, write a prompt and bake the result into its UVs. Images are generated on your own [ComfyUI](https://github.com/Comfy-Org/ComfyUI) server.

**[Product page](https://www.motionsmithai.com/p/motionsmith-unity.html)** · [Documentation](https://www.motionsmithai.com/p/motionsmith-unity-documentation.html) · [Store](https://www.motionsmithai.com/p/motionsmith-store.html) · [Free AI server setup](https://huggingface.co/Serqan/MotionSmith-LensArt-Unity) · [Support](https://www.motionsmithai.com/p/support.html)

> LensArt for Unity is a paid plugin. This repository is its information page and does not contain the plugin or its source code.

![Three grey barrels, and the same barrels textured with LensArt](docs/before-after.jpg)

*The sample barrel that comes with LensArt, textured in Unity with three different prompts.*

## Features

- **Camera projection:** texture static and skinned meshes from one or more cameras.
- **Paint and inpaint:** paint color and PBR channels, or mask an area and regenerate only that part.
- **PBR maps:** normal, roughness, metallic, height, ambient occlusion and emissive for Built-in, URP and HDRP.
- **Terrain and ground:** tileable floors, terrain masks and four surfaces that blend by slope and height.
- **Lighting and anime:** AI environment panoramas, toon shading and outlines.

| Generate | Paint and inpaint | Terrain |
|:--:|:--:|:--:|
| ![Generate window](docs/motionsmith-lensart-unity-generate-prompt-model.webp) | ![Paint window](docs/motionsmith-lensart-unity-paint-inpaint-color.webp) | ![Terrain window](docs/motionsmith-lensart-unity-terrain-surfaces.webp) |

## Requirements

- Windows 10 or 11, 64-bit
- Unity 6.3 LTS or Unity 6.6 with Built-in, URP or HDRP
- For AI generation: the [free ComfyUI setup](https://huggingface.co/Serqan/MotionSmith-LensArt-Unity), 20 GB of free disk space plus space for the AI models, and preferably an NVIDIA GPU

Camera projection and painting work without the AI server.
