# RGB MoCap for Game Dev

Turn fixed-camera footage into baked character animation on Windows. This free, unofficial setup profile for [toyxyz's RGB MoCap](https://github.com/toyxyz/toyxyz_RGBMocap) uses **GEM-X, native SOMA-X, and LibreYOLOX-S**. It is intended for indie developers making animations for games they plan to sell.

## Get started

1. Download the [Windows setup ZIP](RGB-MoCap-for-Game-Dev-Windows-v0.1.0.zip) and extract it.
2. Follow [the Windows setup guide](GEM-X-Windows-Setup.txt). Apply the included patch before running the upstream installer.
3. Open a fixed-camera clip of one actor, reconstruct the motion, and retarget it to your game rig. Export the baked animation.

Requirements include Git for Windows, an NVIDIA Turing or newer GPU with an R580-series or newer driver, and about 50 GiB of free space during installation. The setup was tested with a 12 GiB RTX 4070 Ti. The first download requires internet access. Capture runs locally after setup.

## What's included

- A source patch for the exact RGB MoCap revision in the setup guide.
- Pinned URLs and SHA-256 hashes for the nine model files the setup uses.
- Install, verification, and export instructions, with upstream license and attribution notices.

This download contains setup files. The app, runtime components, and model weights download from their respective sources during installation.

## Commercial use

The selected models permit commercial use under their own terms. Bake onto a rig you have commercial rights to, using footage you have permission to use. Check the applicable terms separately before redistributing model files or native assets.

- RGB MoCap source is MIT. [RGB MoCap license](LICENSE)
- GEM-X weights use the NVIDIA Open Model License. [GEM-X model license](https://huggingface.co/nvidia/GEM-X/blob/main/LICENSE)
- GEM-X source, native SOMA-X, and the pinned LibreYOLOX-S detector use Apache-2.0. [GEM-X source](https://github.com/NVlabs/GEM-X/blob/4aef1452e5df171deff4f293c08e643eb450981e/LICENSE) · [SOMA-X terms](https://huggingface.co/nvidia/SOMA-X) · [LibreYOLOX-S license](LibreYOLOX-S-LICENSE.txt) · [Detector notice](LibreYOLOX-S-NOTICE.txt)

Credit to toyxyz and the RGB MoCap contributors, NVIDIA, LibreYOLO, and the YOLOX contributors.
