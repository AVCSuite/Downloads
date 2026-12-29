# Model licenses and sources

These model files support Avatar Creator’s **Body Motion Transfer** and **Lip Sync** features. Each archive contains model data, the applicable agreements and a `SHA256SUMS.txt` file. Using these files requires the compatible Blender extension and inference engine.

Review the agreements before using or sharing the files. Each model retains its original terms. Keep the agreements, attributions and notices with any copies you distribute. The original model files are unchanged.

## Body Motion Transfer

### SAM 3D Body with DINOv3

Meta Platforms, Inc. and affiliates supply the SAM 3D Body model and the DINOv3 backbone. The [SAM 3D Body model card](https://huggingface.co/facebook/sam-3d-body-dinov3) describes the model and Meta’s requirements for access through Hugging Face.

| File | Purpose |
| --- | --- |
| `weights/model.ckpt` | SAM 3D Body checkpoint with the DINOv3 backbone |
| `weights/model_config.yaml` | Matching model configuration |
| `weights/assets/mhr_model.pt` | Momentum Human Rig (MHR) model supplied with the SAM checkpoint |

The model files come from revision `11aaa346c7204874a1cbafe3d39a979080b2c55a` of `facebook/sam-3d-body-dinov3`. The [SAM License](SAM-LICENSE.txt), updated November 19, 2025, covers the SAM snapshot, including the MHR model. The [DINOv3 License](DINOv3-LICENSE.md), updated August 19, 2025, applies to the DINOv3 materials.

Both agreements address redistribution, research credit, privacy, trade controls and restricted uses. See section 1 of the [SAM agreement](https://github.com/facebookresearch/sam-3d-body/blob/b5c765a0d89d789985e186d396315e7590887b94/LICENSE) and section 1 of the [DINOv3 agreement](https://github.com/facebookresearch/dinov3/blob/6876159a11b4df116f30f667f8c9888617df0751/LICENSE.md).

The separate [MHR source project](https://github.com/facebookresearch/MHR) uses the [Apache License 2.0](MHR-LICENSE.txt). That license covers the project code. The MHR weights in this archive come from Meta’s SAM release.

### YOLOX-S person detector

`upstream/detector/object_detection_yolox_2022nov.onnx` comes from [OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/48b10fa505aeb51fbd127fc60a5c660040e823b7/models/object_detection_yolox) and is distributed under the [Apache License 2.0](YOLOX-LICENSE.txt). It uses the [YOLOX project](https://github.com/Megvii-BaseDetection/YOLOX) by Megvii-BaseDetection. The [OpenCV model notes](https://github.com/opencv/opencv_zoo/blob/48b10fa505aeb51fbd127fc60a5c660040e823b7/models/object_detection_yolox/README.md) credit Sri Siddarth Chakaravarthy, Google Summer of Code 2022.

## Lip Sync

### NVIDIA Audio2Face-3D v3.0

NVIDIA Corporation supplies the [Audio2Face-3D v3.0 model](https://huggingface.co/nvidia/Audio2Face-3D-v3.0/tree/b74132732fd9a9d29b237bec193ded64c9745e91). See the [original model card](https://huggingface.co/nvidia/Audio2Face-3D-v3.0/blob/b74132732fd9a9d29b237bec193ded64c9745e91/README.md) for intended uses and limitations.

The geometry workflow uses ten files in `model/`. They include `network.onnx`, `model.json`, `network_info.json`, `trt_info.json` and the paired `model_config_*.json` and `model_data_*.npz` files for Claire, James and Mark. The inference engine builds `network.trt` locally for the selected GPU. The optional blendshape files referenced in NVIDIA’s configuration are outside this geometry workflow.

The [NVIDIA Open Model License](NVIDIA-Open-Model-License.html), dated October 24, 2025, covers these model files. Keep the agreement and [Notice.txt](Notice.txt) together. See section 3 of the [official agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) for redistribution requirements and the [NVIDIA Trustworthy AI terms](https://www.nvidia.com/en-us/agreements/trustworthy-ai/terms/) for use restrictions.

Licensed by NVIDIA Corporation under the NVIDIA Open Model License
