# Traffic Analytics using RF-DETR

Transformer-based traffic detection and spatial density heatmap pipeline built with **RF-DETR Nano**, **Roboflow Supervision**, and **OpenCV**. Generates side-by-side annotated outputs with decaying traffic density heatmaps and live per-class count overlays.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![RF-DETR](https://img.shields.io/badge/Model-RF--DETR%20Nano-0F3D66)
![Supervision](https://img.shields.io/badge/Roboflow-Supervision-6706CE)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Features

- **Transformer Object Detection:** Runs `RFDETRNano` at configurable resolution (`640`) and confidence threshold (`0.5`).
- **Decaying Density Heatmap:** Accumulates detections with configurable temporal decay (`HEAT_DECAY = 0.995`), Gaussian blur (`HEAT_BLUR = 31`), and alpha blending (`HEAT_ALPHA = 0.60`).
- **Per-Class Live Counters:** Renders crisp class-level vehicle/object counts in styled overlay boxes.
- **Side-by-Side Output Video:** Exports annotated detections alongside the density heatmap view (`tcs_side_by_side.mp4`).

## Quick Start

```bash
pip install rfdetr supervision opencv-python numpy pillow
python final.py
```

Update `VIDEO_IN`, `VIDEO_OUT`, `RESOLUTION`, and `THRESHOLD` at the top of `final.py` to process your own traffic footage.

## Related Project

For drone/aerial YOLOv8 traffic analytics with dwell-weighted congestion heatmaps and 5 live analytics panels, see [**Aerial-Traffic-Monitoring**](https://github.com/ammarali2004/Aerial-Traffic-Monitoring).

## Author

**Ammar Ali** — Computer Vision & AI Engineer
[GitHub](https://github.com/ammarali2004) · [LinkedIn](https://www.linkedin.com/in/mammarali) · [Portfolio](https://v0-ammarali2004.vercel.app/)
