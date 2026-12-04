# metric_depth
> ← add description

<!-- routing:start -->
## Routing

| Subdirectory | Description |
|--------------|-------------|
| [`dataset/`](dataset/CONTEXT.md) | — |
| [`depth_anything_v2/`](depth_anything_v2/CONTEXT.md) | — |

| File | API | Description |
|------|-----|-------------|
| `README.md` | — | Depth Anything V2 for Metric Depth Estimation |
| `_train_loop.py` | `run_train_epoch`, `run_eval_epoch`, `reduce_eval_results`, `log_and_save` | Training loop and evaluation helpers for DepthAnythingV2 metric depth fine-tuning. |
| `depth_to_pointcloud.py` | `main` | Depth-to-point-cloud: back-projects metric depth maps to colored 3D PLY point clouds |
| `dist_train.sh` | — | ← add first-line comment |
| `requirements.txt` | — | ← add first-line comment |
| `run.py` | — | Inference script: runs DepthAnythingV2 metric depth on images, video, or live camera |
| `train.py` | `main` | Training script: fine-tunes DepthAnythingV2 on HyperSim/KITTI/vKITTI2 for metric depth |
| `util/dist_helper.py` | `setup_distributed` | Distributed training helper: sets up PyTorch DDP and queries GPU count via CUDA |
| `util/loss.py` | `SiLogLoss`, `forward` | SiLogLoss: scale-invariant logarithmic loss for metric depth regression |
| `util/metric.py` | `eval_depth` | Depth evaluation metrics: Abs-Rel, Sq-Rel, RMSE, delta thresholds for metric depth |
| `util/utils.py` | `init_log` | Training utilities: logging setup, seed fixing, distributed gather, and checkpoint helpers |
<!-- routing:end -->
