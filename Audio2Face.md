# Lip Sync

[All downloads](README.md) · [Model licenses and sources](LICENSES.md)

Lip Sync uses NVIDIA Audio2Face-3D to generate facial movement from audio. The Avatar Creator engine prepares a local inference plan for your GPU. The first run may take longer.

**Availability** · The Windows installer has not been published yet.

## Preparing your system

- The configuration tested so far uses Windows 11 x64, Blender 5.2 and an NVIDIA GeForce RTX 4070 with a compatible driver.
- Allow at least 9 GB of free storage for the online installation, plus space for caches and project files.
- The default engine directory is `%LOCALAPPDATA%\AVC\Engines\Audio2Face\windows-x64`, with a separate folder for each version.

When an installer is available, generate an avatar and choose **Pose and Animation → Lip Sync → Install**. Enable Blender online access for downloads. If a download stops, retry to reuse verified parts.

## Upstream projects

[NVIDIA Audio2Face-3D](https://huggingface.co/nvidia/Audio2Face-3D-v3.0) · [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) · [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/)
