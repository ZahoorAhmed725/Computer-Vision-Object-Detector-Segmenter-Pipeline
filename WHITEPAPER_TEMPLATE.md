# Model Performance Whitepaper: Computer Vision Object Detector & Frame-By-Frame Segmenter Pipeline

**Author:** [Your name]  |  **Organisation:** Progree  |  **Date:** [date]

Target length: 5-6 pages. Fill every [bracket] using `outputs/summary.json`, `outputs/frame_metrics.csv`, `outputs/ablation.csv`, `outputs/metrics.png` and screenshots of `pipeline_output.mp4`.

---

## 1. Abstract (about 150 words)
Summarise the problem (real-time contour extraction and tracking), the approach (OpenCV classical pipeline + YOLOv8-seg), the dataset/video used, and the headline results: [FPS], [mAP50], [latency]. State the main conclusion.

## 2. Introduction (0.5 page)
- Why real-time detection and segmentation matter (traffic monitoring, retail analytics, safety).
- Limits of classical methods vs deep learning.
- Project goals and contributions.

## 3. System Architecture (1 page)
Insert a block diagram: Video frame > resize > [Branch A: Gaussian filter > adaptive threshold > morphology > contours in pixel bounds > centroid tracker] and [Branch B: YOLOv8-seg > class filter > masks/boxes] > count-vector overlay > output video + metrics log.

Describe each component and its parameters:
- Gaussian kernel: [value]; adaptive block size: [value]; constant C: [value]; area bounds: [min]-[max] px.
- YOLO weights: [yolov8n-seg.pt]; confidence threshold: [0.35]; input size: [640].
- Tracker: greedy nearest-centroid, max distance [60] px, max missing frames [10].

## 4. Experimental Setup (0.5 page)
- Hardware: [GPU/CPU model, Colab runtime].
- Software: Python, OpenCV [version], Ultralytics [version], PyTorch [version].
- Video: [source, resolution, FPS, number of frames processed].
- Evaluation data: COCO128 for detector accuracy.

## 5. Results (1.5-2 pages)
### 5.1 Detection accuracy
Table: precision, recall, F1, mAP50, mAP50-95 (from `coco128_eval.json`). Comment on the result.

### 5.2 Frame-by-frame inference metrics
Include `metrics.png`. Report mean, median and p95 latency for YOLO, the classical branch and the full frame; mean FPS; detections per frame; confidence distribution.

### 5.3 Class counts
Table of total detections per target class and the count-vector overlay screenshots.

### 5.4 Classical pipeline ablation
Table from `ablation.csv` (Gaussian kernel x block size: mean contours, ms/frame). Explain which setting balances noise suppression and shape recovery.

### 5.5 Contour tracking
Unique tracks created: [N]. Discuss ID switches and failure cases (occlusion, crowded scenes).

## 6. Discussion (0.5-1 page)
- Where YOLO outperforms the classical branch and why (semantics vs intensity edges).
- Where the classical branch is useful (speed, no training, unknown object types).
- Failure cases with screenshots: [lighting, occlusion, small objects].
- Latency/accuracy trade-off between yolov8n, yolov8s, etc.

## 7. Limitations and Future Work
- Centroid tracker is simple; consider ByteTrack/DeepSORT.
- No labelled ground truth on the demo video; metrics there are throughput and counts, not accuracy.
- Possible improvements: larger model, TensorRT/ONNX export, fine-tuning on a custom dataset.

## 8. Conclusion
Restate the results and what was achieved in 3-4 sentences.

## 9. References
- Ultralytics YOLOv8 documentation.
- OpenCV documentation: adaptive thresholding, contours.
- Lin et al., "Microsoft COCO: Common Objects in Context", 2014.
- Bradski, "The OpenCV Library", Dr. Dobb's Journal, 2000.

## Appendix
Key code snippets, parameter table, link to the GitHub repository: [URL].
