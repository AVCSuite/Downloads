<p align="center">
  <img src="avatar-creator.png" alt="Avatar Creator" width="112" height="112">
</p>
<h1 align="center">Avatar Creator</h1>
<p align="center">Model downloads for Blender</p>

| Feature | Model files | Setup guide |
| --- | --- | --- |
| Body Motion Transfer | [SAM 3D Body · DINOv3](https://github.com/AVCSuite/Downloads/releases/tag/sam-3d-body-model-11aaa346) | [Requirements](SAM-3D-Body.md) |
| Lip Sync | [NVIDIA Audio2Face-3D · 3.0](https://github.com/AVCSuite/Downloads/releases/tag/audio2face-model-v3.0) | [Requirements](Audio2Face.md) |

Choose a model above and download the named ZIP under **Assets**. Each archive includes the model files, license terms and SHA-256 checksums. The two **Source code** links contain this repository’s documentation.

**Installing Avatar Creator?** Use the Blender extension and three content packs supplied with your purchase. The model ZIPs do not include an engine and cannot be loaded with **Install Pack** or **Offline Engine Setup**.

## Windows and Linux

You can download the model files on either system. Running a model requires a compatible engine, GPU and driver. Both current Avatar Creator engines use NVIDIA CUDA. Audio2Face also uses TensorRT.

- **Windows** · The complete engine installers are undergoing distribution checks. Automated installation requires Windows x64 for Body Motion Transfer and Windows 11 x64 for Lip Sync.
- **Linux** · The Blender extension does not yet install the engines automatically on Linux. Windows executables and DLLs cannot be used as Linux runtimes.

In Blender, generate an avatar and open **Pose and Animation**. **Ready** means the local engine passed its checks. **Download unavailable** means the installed build has no active download source for that engine.

[Model licenses and sources](LICENSES.md) · [All releases](https://github.com/AVCSuite/Downloads/releases)

Avatar Wrap and AVC Sync have separate installation packages.
