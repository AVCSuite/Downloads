# Body Motion Transfer

[All downloads](README.md) · [Model licenses and sources](LICENSES.md)

SAM 3D Body estimates motion from your video. Avatar Creator transfers that motion to the rig. Processing runs on your computer.

## Set up the RC9 release candidate

- Use Blender 5.2 on Windows x64 or Linux x86-64 with a compatible NVIDIA driver. Linux validation uses Ubuntu 22.04 under WSL2.
- The engine requires CUDA compute capability 8.0 or higher and at least 8 GB of VRAM.
- Allow 16 GB of free storage for setup, plus room for your projects and caches.

Enable online access in Blender. Generate an avatar, then open **AVC → Pose and Animation → Body Motion Transfer**. Review the terms before selecting **Install**. Your download includes [AVC support files](https://github.com/AVCSuite/Downloads/releases/tag/avc-engines-rc9), the model and the required platform dependencies. If interrupted, retry to resume. Wait for **Ready** before using **Analyze Video**.

## Default engine folders

- Windows uses `%LOCALAPPDATA%\AVC\Engines\SAM3DBody\windows-x64`.
- Linux uses `$XDG_DATA_HOME/AVC/Engines/SAM3DBody/linux-x64`, normally under `~/.local/share`.

Each engine version has its own subfolder outside the extension. A model archive alone cannot be installed as an offline engine.

## Upstream projects

[Meta SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) · [Model access](https://huggingface.co/facebook/sam-3d-body-dinov3) · [SAM License](https://github.com/facebookresearch/sam-3d-body/blob/main/LICENSE) · [DINOv3 License](https://github.com/facebookresearch/dinov3/blob/main/LICENSE.md) · [CUDA terms](https://docs.nvidia.com/cuda/eula/)
