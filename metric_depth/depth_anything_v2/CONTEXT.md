# depth_anything_v2
> ← add description

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`dinov2_layers/`](dinov2_layers/CONTEXT.md) | — |

| File | API | Description |
|------|-----|-------------|
| `_dpt_head.py` | `ConvBlock`, `DPTHead`, `forward`, `forward` | DepthAnythingV2 (metric depth variant): DPT decoder head — projects and fuses multi-scale ViT features. |
| `_vit_core.py` | `DinoVisionTransformer`, `init_weights`, `forward` | Copyright (c) Meta Platforms, Inc. and affiliates. |
| `_vit_factory.py` | `vit_small`, `vit_base`, `vit_large`, `vit_giant2`, `DINOv2` | Copyright (c) Meta Platforms, Inc. and affiliates. |
| `_vit_helpers.py` | `named_apply`, `BlockChunk`, `init_weights_vit_timm`, `DinoVisionTransformerFeatures`, `forward` | Copyright (c) Meta Platforms, Inc. and affiliates. |
| `dinov2.py` | — | Copyright (c) Meta Platforms, Inc. and affiliates. |
| `dpt.py` | `DepthAnythingV2`, `forward`, `infer_image`, `image2tensor` | DepthAnythingV2 DPT model (metric depth variant): encoder-decoder for metric depth estimation |
| `util/blocks.py` | `ResidualConvUnit`, `FeatureFusionBlock`, `forward`, `forward` | DPT building blocks (metric variant): scratch layers, residual conv, feature fusion, and head |
| `util/transform.py` | `Resize`, `NormalizeImage`, `PrepareForNet`, `constrain_to_multiple_of`, `get_size` | Image pre-processing transforms (metric variant): resize, normalize, and prepare for net |
<!-- routing:end -->
