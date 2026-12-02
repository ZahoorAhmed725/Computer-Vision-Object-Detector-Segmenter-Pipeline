# Computer Vision Object Detector & Frame-By-Frame Segmenter Pipeline

Mini project (Artificial Intelligence Task 4): a real-time computer vision pipeline that extracts and tracks target contours in video using OpenCV and a pre-trained YOLOv8 model.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZahoorAhmed725/Computer-Vision-Object-Detector-Segmenter-Pipeline/blob/main/Computer_Vision_Object_Detector_Frame_By_Frame_Segmenter_Pipeline.ipynb)

![Demo](outputs/demo.gif)

## What it does

- **Classical pipeline (OpenCV):** grayscale, Gaussian filter, adaptive threshold, morphological clean-up, then contour extraction filtered by pixel-area bounds.
- **Contour tracking:** a from-scratch centroid tracker gives every extracted contour a persistent ID and motion trail.
- **Deep learning (YOLOv8-seg):** frame-by-frame object detection and instance segmentation for target classes (person, car, bus, truck, bicycle, motorcycle).
- **Dynamic text count vectors:** live per-class counts and a count vector such as `[3, 2, 0, 1, 0, 0]` overlaid on every frame.
- **Frame-by-frame metrics:** latency per stage, FPS, detections, confidence, contour counts, active tracks, saved to CSV and plots.
- **Evaluation:** COCO128 validation (precision, recall, F1, mAP) and an ablation of Gaussian kernel size vs adaptive-threshold block size.

## Quick start

1. Click the **Open In Colab** badge.
2. Set the runtime to GPU (Runtime > Change runtime type > T4 GPU).
3. Run all cells. In section 2 choose `SOURCE = "sample"`, `"upload"` or `"synthetic"`.
4. Results are written to `outputs/`.

Run locally instead:

```bash
pip install -r requirements.txt
jupyter notebook Computer_Vision_Object_Detector_Frame_By_Frame_Segmenter_Pipeline.ipynb
```

## Repository layout

```
.
├── Computer_Vision_Object_Detector_Frame_By_Frame_Segmenter_Pipeline.ipynb
├── README.md
├── PROJECT_GUIDE.md
├── WHITEPAPER_TEMPLATE.md
├── requirements.txt
├── LICENSE
├── .gitignore
└── outputs/
    ├── demo.gif
    ├── pipeline_output.mp4
    ├── metrics.png
    ├── summary.json
    ├── frame_metrics.csv
    ├── config.json
    └── ablation.csv
```

## Results

Run on Google Colab (T4 GPU), `yolov8n-seg.pt`, 300 frames at 640 px panel width (a 25 s street/parking-lot clip). Full numbers are in [`outputs/summary.json`](outputs/summary.json) and [`outputs/frame_metrics.csv`](outputs/frame_metrics.csv).

| Metric | Value |
|---|---|
| Device | GPU (Colab T4) |
| Frames processed | 300 |
| Mean YOLO latency | 11.5 ms (p95 14.95 ms) |
| Mean classical-branch latency | 3.4 ms |
| Mean total latency per frame | 17.7 ms |
| Mean / median end-to-end FPS | 58.7 / 58.2 |
| Total YOLO detections | 102 (person 70, car 32) |
| Mean detection confidence | 0.76 |
| Mean contours per frame (classical) | 4.9 |
| Unique contour track IDs created | 17 |

![Metrics](outputs/metrics.png)

### Classical pipeline ablation

Mean contours kept per frame (pixel bounds 500-60000 px) for each Gaussian kernel size and adaptive-threshold block size (from [`outputs/ablation.csv`](outputs/ablation.csv)):

| Gaussian kernel | block 11 | block 35 | block 71 |
|---|---|---|---|
| 3 | 0.0 | 4.72 | 3.07 |
| 5 | 0.0 | 4.62 | 2.38 |
| 9 | 0.0 | 1.00 | 0.97 |
| 15 | 0.0 | 0.72 | 0.75 |

Runtime grows with both settings (1.4 ms at kernel 3 / block 11 up to 8.4 ms at kernel 15 / block 71). The default (kernel 5, block 35) keeps the most contours at about 3 ms per frame.

### Observations and limitations

- YOLO detects the person (frames ~15-82) and a car (frames ~196-228) when they are in view; the clip is mostly an empty lot, so most frames have no target-class detections.
- The classical branch is class-agnostic: its steady 4-5 contours include painted lane markings (see the demo), which an adaptive threshold cannot tell apart from objects. YOLO adds the semantics.
- Some detections have low confidence (0.35-0.5), e.g. just before the person leaves the view (frames ~77-81) and for the car as it enters (frames ~196-200).
- The centroid tracker creates new IDs when contours split or merge (17 IDs for a handful of real objects). A tracker such as ByteTrack would reduce ID switches.
- Occasional latency spikes occur (e.g. frame 10 at ~94 ms YOLO time); they were not investigated, and the run averages ~59 FPS.
- COCO128 accuracy (mAP/precision/recall/F1) is computed in notebook section 8a; add the numbers from `coco128_eval.json` here after your run if you want them in the README.

## Tech stack

Python, OpenCV, Ultralytics YOLOv8, PyTorch, NumPy, pandas, Matplotlib.

## License

MIT   ZahoorAhmed725 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ZahoorAhmed725/Computer-Vision-Object-Detector-Segmenter-Pipeline/blob/main/Computer_Vision_Object_Detector_Frame_By_Frame_Segmenter_Pipeline.ipynb)
