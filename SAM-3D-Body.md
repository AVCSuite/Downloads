# Body Motion Transfer

[All downloads](README.md) · [Model licenses and sources](LICENSES.md)

Body Motion Transfer uses SAM 3D Body to estimate motion from a video on your computer. An Avatar Creator engine release includes the inference runtime, models and the software that connects them to Blender.

**Availability** · The Windows installer has not been published yet.

## Preparing your system

- The configuration tested so far uses Windows 11 x64, Blender 5.2 and an NVIDIA GeForce RTX 4070 with a compatible driver.
- Allow at least 14 GB of free storage for the online installation, plus space for your video and project files.
- The default engine directory is `%LOCALAPPDATA%\AVC\Engines\SAM3DBody\windows-x64`, with a separate folder for each version.

When an installer is available, generate an avatar and choose **Pose and Animation → Body Motion Transfer → Install**. Enable Blender online access for downloads. If a download stops, retry to reuse verified parts.

## Upstream projects

[Meta SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) · [Model access](https://huggingface.co/facebook/sam-3d-body-dinov3) · [SAM License](https://github.com/facebookresearch/sam-3d-body/blob/main/LICENSE) · [DINOv3 License](https://github.com/facebookresearch/dinov3/blob/main/LICENSE.md)
