# Helmet Detection

Detects whether bike riders are wearing helmets using a two-stage pipeline. Tested on Raspberry Pi 3 Model B+.

First, a custom YOLOv3 model (`yolov3-custom_7000.weights`) scans each frame for bikes and number plates. When a number plate is found, the script crops the region above it (where the rider's head should be) and passes that crop to a CNN classifier (`helmet-nonhelmet_cnn.h5`), which outputs either `helmet` or `no-helmet`. Results are drawn on the frame and the whole thing is saved to `output.avi`.

Both models were trained on Indian road conditions.

## Files

```
.
├── detect.py                    — main script
├── yolov3-custom.cfg            — YOLOv3 architecture config
├── yolov3-custom_7000.weights   — YOLOv3 weights, ~235 MB (Git LFS)
├── helmet-nonhelmet_cnn.h5      — CNN classifier, ~132 MB (Git LFS)
└── README.md
```

Model files are stored in Git LFS. After cloning, run `git lfs pull` to download them.

## Setup

```bash
pip install opencv-python tensorflow keras imutils
```

By default `detect.py` uses the CUDA backend (lines 12-13). On Raspberry Pi, comment those out to fall back to CPU.

## Run

```bash
python detect.py
```

Press `Esc` to quit. Output saved to `output.avi`.

## Notes

- YOLOv3 confidence threshold: `0.3`, NMS threshold: `0.4`
- Two classes: `bike` (index 0), `number plate` (index 1)
