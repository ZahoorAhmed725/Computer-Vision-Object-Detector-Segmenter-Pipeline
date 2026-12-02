# Project Guide: finish, publish and showcase Task 4

## Step 1: Run the notebook in Google Colab
1. Go to colab.research.google.com > File > Upload notebook > choose `Computer_Vision_Object_Detector_Frame_By_Frame_Segmenter_Pipeline.ipynb`.
2. Runtime > Change runtime type > **T4 GPU**.
3. Runtime > Run all. If the sample video fails to download, set `SOURCE = "upload"` and upload any street/traffic video (10-30 seconds is enough).
4. Check that these appear: output video, `metrics.png`, `outputs/summary.json`, COCO128 metrics, ablation tables.
5. Download `cv_pipeline_outputs.zip` (the last code cell does this).

## Step 2: Create the GitHub repository
1. On github.com click **New repository**. Name: `Computer-Vision-Object-Detector-Segmenter-Pipeline`. Set it to Public, add no extra files.
2. Option A (from Colab): **File > Save a copy in GitHub**, pick the repo, commit.
3. Option B (from your computer):

```bash
git clone https://github.com/YOUR_USERNAME/Computer-Vision-Object-Detector-Segmenter-Pipeline.git
cd Computer-Vision-Object-Detector-Segmenter-Pipeline
# copy in: the notebook, README.md, requirements.txt, .gitignore,
# PROJECT_GUIDE.md, WHITEPAPER_TEMPLATE.md, and the unzipped outputs/ folder
git add .
git commit -m "Add computer vision detector and segmenter pipeline"
git push origin main
```

4. In `README.md` replace every `YOUR_USERNAME` with your GitHub username so the Open in Colab badge works.
5. Fill in the results table in the README from `summary.json`.

## Step 3: Make it visible
- Add repo topics: `computer-vision`, `yolov8`, `opencv`, `object-detection`, `segmentation`, `object-tracking`.
- Pin the repository on your GitHub profile.
- Keep `demo.gif` in `outputs/` so the README shows a live demo.
- Optional: upload the output video to YouTube (unlisted) and link it in the README.
- Optional: create a GitHub Release (v1.0) with the PDF whitepaper attached.

## Step 4: Write the whitepaper (5-6 pages)
1. Open `WHITEPAPER_TEMPLATE.md` and fill in each section using your outputs.
2. Paste it into Google Docs or Word, insert `metrics.png`, the architecture diagram and 2-3 video screenshots.
3. Export as PDF, name it `Model_Performance_Whitepaper.pdf` and add it to the repo.

## Step 5: Submission checklist
- [ ] Notebook runs top to bottom on Colab without errors
- [ ] Gaussian filter + adaptive threshold + pixel-bound contour extraction
- [ ] YOLO detection/segmentation on the video
- [ ] Dynamic text count vectors overlaid on target classes
- [ ] Frame-by-frame metrics (CSV + plots)
- [ ] Whitepaper PDF, 5-6 pages
- [ ] Public GitHub repo with README, demo GIF and results
- [ ] Optional: LinkedIn post with the repo link, tagging Progree

## Troubleshooting
- **Out of memory / slow:** lower `max_frames` or `panel_width` in the config cell, or use a GPU runtime.
- **Video won't play inline:** download `outputs/pipeline_output.mp4` from the Colab file browser.
- **No detections:** use real street footage; the synthetic video has no real objects.
- **`ultralytics` import error after install:** Runtime > Restart session, then run all again.
