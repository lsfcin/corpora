# Corpora
> Real-time 3D computer vision pipeline — depth, pose, segmentation from webcam
> goal: none

Pipeline (`Python · PyTorch · OpenCV · DepthAnythingV2 · MediaPipe`): `Webcam → Input → [Depth|Pose|Segment] → Geometry → Window`.
`depth_anything_v2/` and `metric_depth/` are upstream code (wrap/subclass, never edit); checkpoints unversioned (`requirements.txt`).
`src/visualizer3d.py` is disabled (heavy 3D deps). Module details and architecture: [SPECS.md](SPECS.md).

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`depth_anything_v2/`](depth_anything_v2/CONTEXT.md) | — |
| [`metric_depth/`](metric_depth/CONTEXT.md) | — |
| [`src/`](src/CONTEXT.md) | — |

| File | Description |
|------|-------------|
| `ISSUES.md` | What is currently untrue that we know about in this repo: hand-written issues first, every measured number inside its own generated block. |
| `main.py` | Main pipeline: orchestrates depth estimation, segmentation, HPE, geometry, and input modules |
| `requirements.txt` | ← add first-line comment |
<!-- routing:end -->
