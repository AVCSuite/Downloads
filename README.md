<p align="center">
  <img src="avatar-creator.png" alt="Avatar Creator" width="112" height="112">
</p>
<h1 align="center">Avatar Creator</h1>
<p align="center">Optional animation engines for Blender 5.2</p>

## Install from Blender

1. Install Avatar Creator and the three content packs supplied with your purchase. Enable online access in Blender.
2. Generate an avatar and open **AVC → Pose and Animation**.
3. Review the [model licenses](LICENSES.md) and the terms linked next to your engine. Choose **Install** to accept the terms and start the download. Wait for **Ready**.

The RC9 installer selects the files for your operating system and checks their SHA-256 digests. It downloads [support files](https://github.com/AVCSuite/Downloads/releases/tag/avc-engines-rc9) and models from this repository and obtains the remaining dependencies directly from their suppliers. If a transfer stops, retry to reuse verified downloads.

| Feature | Setup and requirements | Model archive |
| --- | --- | --- |
| Body Motion Transfer | [Video to body animation](SAM-3D-Body.md) | [SAM 3D Body · DINOv3](https://github.com/AVCSuite/Downloads/releases/tag/sam-3d-body-model-11aaa346) |
| Lip Sync | [Audio to facial animation](Audio2Face.md) | [NVIDIA Audio2Face-3D · 3.0](https://github.com/AVCSuite/Downloads/releases/tag/audio2face-model-v3.0) |

Both engines require a compatible NVIDIA GPU and driver. RC9 targets Windows x64 and Linux x86-64. Lip Sync on Windows requires Windows 11. Linux validation uses Ubuntu 22.04 on WSL2. RC9 is a release candidate.

**Offline installation** requires a complete engine package for your platform. Model archives, support ZIPs and GitHub source snapshots cannot be used with **Install Pack** or **Offline Engine Setup**. Avatar Wrap and AVC Sync use separate external engines.

[Licenses and sources](LICENSES.md) · [All releases](https://github.com/AVCSuite/Downloads/releases)
