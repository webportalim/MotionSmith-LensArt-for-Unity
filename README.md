<div align="center">

<a href="https://www.motionsmithai.com/p/motionsmith-unity.html"><img src="docs/hero.png" alt="MotionSmith LensArt for Unity" width="100%"></a>

<sub>Concept image</sub>

# MotionSmith LensArt for Unity

**AI scene texturing inside the Unity Editor.**<br>
Frame a mesh with a camera, write a prompt and bake the result into its UVs.

![Unity](https://img.shields.io/badge/Unity-6.3%20LTS%20%7C%206.6-000000?logo=unity&logoColor=white)
![Pipelines](https://img.shields.io/badge/Pipelines-Built--in%20%7C%20URP%20%7C%20HDRP-3b82f6)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![AI server](https://img.shields.io/badge/AI%20server-your%20own%20ComfyUI-94f5df)

[**Product page**](https://www.motionsmithai.com/p/motionsmith-unity.html) ·
[**Documentation**](https://www.motionsmithai.com/p/motionsmith-unity-documentation.html) ·
[**Store**](https://www.motionsmithai.com/p/motionsmith-store.html) ·
[**Free AI server setup**](https://huggingface.co/Serqan/MotionSmith-LensArt-Unity) ·
[**Support**](https://www.motionsmithai.com/p/support.html)

</div>

> **LensArt for Unity is a paid plugin.** This repository is its information page. It does not contain the plugin or its source code. The AI server setup is a separate, free download.

**Contents:** [Results](#one-mesh-three-prompts) · [How it works](#how-it-works) · [Features](#features) · [Presets](#presets-included) · [Pipelines](#render-pipelines) · [Requirements](#requirements) · [Getting started](#getting-started) · [Your own ComfyUI](#use-your-own-comfyui) · [FAQ](#faq) · [Other tools](#lensart-for-other-tools)

## One mesh, three prompts

<div align="center">

<img src="docs/before-after.jpg" alt="Three grey barrels, and the same barrels textured with LensArt" width="85%">

<sub>The sample barrel that comes with LensArt, textured in Unity with three different prompts and four camera views each.</sub>

</div>

## How it works

1. **Frame.** Choose a mesh in your scene and one or more cameras that look at it.
2. **Describe.** Write a prompt or start from a preset. With depth guidance turned on, the image follows the shape of the mesh.
3. **Bake.** Your ComfyUI server creates the image. LensArt projects it onto the mesh and saves a texture in its UVs.
4. **Refine.** Paint over it, regenerate one spot, fill the empty parts and build the PBR maps.

The results are normal Unity assets in `Assets/LensArtGenerated`. LensArt works in the editor only and adds nothing to your game build.

## Features

### Generate

- **Quick Setup** for FLUX.1, SDXL, SD 1.5, Qwen-Image and Z-Image picks an installed model and its recommended settings
- **Several cameras** in one run, or one view at a time
- **ControlNet guidance** from the depth, normals and edges of the mesh
- **Style image** to take the look from a reference picture
- **Up to 8 variations**; click the one you want to apply
- **Textures up to 4096 px**
- **Optional detail passes:** Hires Fix, Refiner, ADetailer and Skin Detailer
- **Your own workflow:** load a ComfyUI workflow in API JSON format

**Workflow modes**

| Mode | What it does |
|:--|:--|
| Projections Masking | Changes only what the active camera contributes |
| Total Object Single | Textures the model from one camera |
| Total Object Multi-Angle | Textures the whole model from all cameras with one seed |
| Inpaint (Color) | Regenerates the painted area, guided by your colors |
| Inpaint (No-Color) | Regenerates the area under your mask |
| Where Empty | Fills only the parts without a texture |
| Anti-Shade | Reduces baked light and shadows |

<table><tr>
<td width="50%" valign="top">

<a href="docs/motionsmith-lensart-unity-generate-prompt-model.webp"><img src="docs/motionsmith-lensart-unity-generate-prompt-model.webp" alt="Generate window with server, Quick Setup, prompt and model" width="100%"></a>

</td>
<td width="50%" valign="top">

<a href="docs/motionsmith-lensart-unity-generate-target-controlnet.webp"><img src="docs/motionsmith-lensart-unity-generate-target-controlnet.webp" alt="Generate window with target, cameras and ControlNet" width="100%"></a>

</td>
</tr></table>

### Paint and inpaint

<table><tr>
<td width="54%" valign="top">

Paint directly on the model in the Scene view. Painting by hand needs no AI server.

- **Brush, erase, clone, image stamp** and UV island fill
- **PBR channels:** paint roughness, metallic, normal or emissive
- **Erase or restore the last generation** where you brush
- **Pen pressure and tilt**, stroke stabilizer and symmetry
- **UDIM** support for models with several texture tiles
- **Inpaint:** mask an area and regenerate only that part
- **Color guidance:** paint a brown patch, ask for rust, and choose how closely the result follows your colors

</td>
<td width="46%" valign="top">

<a href="docs/motionsmith-lensart-unity-paint-inpaint-color.webp"><img src="docs/motionsmith-lensart-unity-paint-inpaint-color.webp" alt="Paint window with the Inpaint Color tools" width="100%"></a>

</td>
</tr></table>

### PBR maps, ground and decals

<table><tr>
<td width="54%" valign="top">

- **Normal, roughness, metallic and height** maps from the base color
- **Ambient occlusion** baked from the mesh, without AI
- **Emissive** maps from glowing areas
- **Tileable walls and floors** from a preset, a prompt or your own picture
- **Anti-tiling** that hides the repeat on large floors
- **Decals** from AI or a file, with background removal; place them or paint with them
- **Upscale** any texture up to 4 times
- **Export** all maps of a mesh to PNG

</td>
<td width="46%" valign="top">

<a href="docs/motionsmith-lensart-unity-surface-pbr-maps.webp"><img src="docs/motionsmith-lensart-unity-surface-pbr-maps.webp" alt="Surface and Ground window with the PBR map tools" width="100%"></a>

</td>
</tr></table>

### Terrain and Mask Studio

<table><tr>
<td width="54%" valign="top">

- **Four surfaces** on a Unity Terrain that blend by slope and height
- **Cliff mode, height blending and noise** for natural transitions
- **Your own PBR folders** can fill any slot
- **Parallax relief** for close views
- **Up to 8 masks** from slope, height or a surface
- **Exclusion brush** to keep plants out of an area
- **Biome Scatter** places your prefabs by these masks

</td>
<td width="46%" valign="top">

<a href="docs/motionsmith-lensart-unity-terrain-surfaces.webp"><img src="docs/motionsmith-lensart-unity-terrain-surfaces.webp" alt="Terrain window with four surface slots" width="100%"></a>

</td>
</tr></table>

### Lighting, anime and sequences

<table><tr>
<td width="54%" valign="top">

- **360° environments** from a prompt, a file or your scene, used for lighting and sky
- **Lighting presets** with key, rim and ambient light, fog and extra lights; one button restores your own lighting
- **Anime looks** with toon shading and outlines, for one object or the whole view
- **Camera shots and turnarounds** rendered as PNG frames, or as MP4 with FFmpeg

</td>
<td width="46%" valign="top">

<a href="docs/motionsmith-lensart-unity-lighting-environment.webp"><img src="docs/motionsmith-lensart-unity-lighting-environment.webp" alt="Lighting window with lights and the 360 environment" width="100%"></a>

</td>
</tr></table>

## Presets included

| Presets | Count | Examples |
|:--|--:|:--|
| Environments | 190 | Studio, outdoor, night, urban, interior, sci-fi, fantasy, anime |
| Floors and walls | 165 | Cobblestone, parquet, spaceship deck, weathered brick, shrine path |
| Terrain biomes | 8 | Forest Floor, Rocky Meadow, Desert, Volcanic, Alpine, Anime Meadow |
| Anime object looks | 8 | Soft Anime, Classic Cel, Bold Ink, Manga, Sakura Pastel |

The Generate window also has a prompt preset builder and hundreds of ready-made styles.

## Render pipelines

One package covers all three pipelines. LensArt detects the one your project uses and connects the maps to its materials.

| | Built-in | URP | HDRP |
|:--|:--:|:--:|:--:|
| **Unity 6.3 LTS** | ✓ | ✓ | ✓ |
| **Unity 6.6** | ✓ | ✓ | ✓ |

- **URP:** placed decals need the Decal renderer feature. LensArt can add it for you.
- **Built-in and URP:** area lights work only after baking.

## Requirements

| | Without AI | With AI generation |
|:--|:--|:--|
| **System** | Windows 10 or 11, 64-bit | The same |
| **Unity** | 6.3 LTS or 6.6 | The same |
| **AI server** | Not needed | ComfyUI, with the free setup or your own |
| **Graphics card** | One that runs Unity | NVIDIA with a current driver recommended; without one, generation is very slow |
| **Disk space** | About 5 MB | 20 GB for the setup, plus space for the AI models |

Camera projection, painting, ambient occlusion and terrain masks work without AI.

## Getting started

1. **Import the plugin** into your project. The windows appear in **Tools > MotionSmith > LensArt**.
2. **Install the AI server.** Download [MotionSmith-LensArt-Comfyui.zip](https://huggingface.co/Serqan/MotionSmith-LensArt-Unity/resolve/main/Backend/MotionSmith-LensArt-Comfyui.zip), extract the folder to `C:\` and run `install.bat`. It brings its own Python; you do not need Git or CUDA.
3. **Add models.** Open **Setup & Models** and start with the ones marked **core**. The list shows the official page, the file name and the folder of each model.
4. **Connect.** In the **Generate** window press **Start**, wait for the server to load, then press **Connect**.
5. **Create a texture.** Set the target and the camera, write a prompt and press **Generate and Apply**. The included sample barrel is a good first mesh.

<div align="center">

<a href="docs/motionsmith-lensart-unity-setup-models.webp"><img src="docs/motionsmith-lensart-unity-setup-models.webp" alt="Setup and Models window with the model list" width="60%"></a>

<sub>Setup & Models lists the file name, the folder and the official page of each model.</sub>

</div>

The [documentation](https://www.motionsmithai.com/p/motionsmith-unity-documentation.html) explains every step and window with screenshots.

## Use your own ComfyUI

LensArt can connect to a ComfyUI you already have. Some features need extra custom nodes:

| Feature | Custom node |
|:--|:--|
| PBR maps, Anti-Shade (CHORD) | ComfyUI-Chord |
| Anti-Shade (Shadow_R) | ComfyUI-ShadowR |
| Style image | ComfyUI_IPAdapter_plus |
| Upscale | ComfyUI_UltimateSDUpscale |
| ADetailer | ComfyUI-Impact-Pack, ComfyUI-Impact-Subpack |
| ControlNet preprocessors | comfyui_controlnet_aux |

The free setup installs all of them.

## FAQ

<details>
<summary><b>Do I need an account, a subscription or cloud credits?</b></summary>

No. Images are created on your own ComfyUI server.
</details>

<details>
<summary><b>Are AI models included?</b></summary>

No. You download them from their official pages. Each model has its own license; check it before you use the results commercially.
</details>

<details>
<summary><b>Does LensArt change my project or my build?</b></summary>

It is an editor plugin. It adds no packages, does not change your project settings on import and is not part of your game build.
</details>

<details>
<summary><b>Which meshes work?</b></summary>

Static and skinned meshes with UVs. Terrain has its own window.
</details>

<details>
<summary><b>Can I keep my original materials?</b></summary>

Yes. LensArt works on copies, and <b>Reset Texture</b> brings the originals back.
</details>

<details>
<summary><b>I also use LensArt for Unreal Engine. Do I need a second AI server?</b></summary>

No. Both versions can share the installation in <code>C:\MotionSmith-LensArt-Comfyui</code>.
</details>

<details>
<summary><b>It does not connect. What can I do?</b></summary>

The server may still be loading. Wait, then press <b>Connect</b> again. The <a href="https://www.motionsmithai.com/p/motionsmith-unity-documentation.html">documentation</a> has a troubleshooting table.
</details>

## LensArt for other tools

| Version | Links |
|:--|:--|
| **Unreal Engine** | [Product page](https://www.motionsmithai.com/p/motionsmith-lensart-ue.html) · [Documentation](https://www.motionsmithai.com/p/motionsmith-lensart-docs.html) |
| **Substance 3D Painter** | [Product page](https://www.motionsmithai.com/p/motionsmith-lensart-adobe-painter-3d.html) · [Documentation](https://www.motionsmithai.com/p/motionsmith-lensart-adobe-painter-docs.html) |
| **Photoshop** (free, open source) | [Product page](https://www.motionsmithai.com/p/motionsmith-lensart-photoshop.html) · [GitHub](https://github.com/webportalim/MotionSmith-Photoshop) |
| **Blender** (in development) | [Product page](https://www.motionsmithai.com/p/motionsmith-lensart-blender.html) |

## Support

Questions or problems? Contact [MotionSmith Support](https://www.motionsmithai.com/p/support.html). Please include your Unity version, render pipeline and the message you see.

<div align="center">

**MotionSmith AI** · [motionsmithai.com](https://www.motionsmithai.com/)

</div>
