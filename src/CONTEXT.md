# src
> ← add description

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `box3d.py` | `Box3D` | 3D bounding box combining physical dimensions and 6-DOF pose |
| `depth.py` | `DepthEstimator`, `process`, `get`, `show` | DepthEstimator: wraps DepthAnythingV2 to produce per-frame depth maps from RGB |
| `geometry.py` | `Geometry`, `process`, `create_box`, `show` | lifts 2D detections to 3D boxes using depth maps and camera intrinsics |
| `hpe.py` | `PoseEstimator`, `process`, `get`, `show`, `extract_gaze_and_head` | hpe stands for human pose estimator |
| `input.py` | `Input` | threaded mouse and keyboard listener for real-time interaction |
| `pose6dof.py` | `Pose6DOF` | 6-degree-of-freedom pose with position and direction vectors |
| `segment.py` | `Segmenter`, `show`, `process`, `get` | Segmenter: YOLO11-seg instance segmentation wrapper producing masks and bounding boxes |
| `visualizer3d.py` | `Cube`, `Visualizer3D`, `mouse_callback`, `mouse_callback`, `show` | OpenCV overlay renderer for 3D bounding cube projections |
| `window.py` | `Window`, `process`, `show` | tracks the active OS window to associate detections with the foreground application |
<!-- routing:end -->
