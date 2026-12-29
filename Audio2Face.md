# Lip Sync

[All downloads](README.md) · [Model licenses and sources](LICENSES.md)

NVIDIA Audio2Face-3D generates facial motion from a PCM WAV recording. The first installation builds a local TensorRT engine for your GPU. This may take several minutes. Processing runs on your computer.

## Set up the RC9 release candidate

- Use Blender 5.2 on Windows 11 x64 or Linux x86-64 with a compatible NVIDIA driver. Linux validation uses Ubuntu 22.04 under WSL2.
- The prebuilt engine requires a supported NVIDIA RTX GPU. The Windows build targets compute capabilities 7.5, 8.6, 8.9 and 12.0. Linux targets 8.9 and 12.0. Validation hardware is an RTX 4070.
- Allow 10 GB of free storage for setup, plus room for your projects and caches.

Enable online access in Blender. Generate an avatar, then open **AVC → Pose and Animation → Lip Sync**. Review the terms before selecting **Install**. Your download includes [AVC support files](https://github.com/AVCSuite/Downloads/releases/tag/avc-engines-rc9), the model and the required platform dependencies. If interrupted, retry to resume. Wait for **Ready** before using **Apply at Current Frame**.

## Default engine folders

- Windows uses `%LOCALAPPDATA%\AVC\Engines\Audio2Face\windows-x64`.
- Linux uses `$XDG_DATA_HOME/AVC/Engines/Audio2Face/linux-x64`, normally under `~/.local/share`.

Each engine version has its own subfolder outside the extension. A model archive alone cannot be installed as an offline engine.

## Upstream projects

[NVIDIA Audio2Face-3D](https://huggingface.co/nvidia/Audio2Face-3D-v3.0) · [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) · [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/) · [CUDA terms](https://docs.nvidia.com/cuda/eula/) · [TensorRT terms](https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/reference/sla.html)
