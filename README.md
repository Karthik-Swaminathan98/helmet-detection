# Helmet Detection System

Real-time helmet detection for bike riders using YOLOv3 and a CNN classifier. The system detects bikes and number plates in the frame, then classifies whether the rider is wearing a helmet. Output is saved as a video file.

Built and tested on **Raspberry Pi 3 Model B+**.

## How It Works

1. YOLOv3 (custom-trained weights) detects two classes in each frame: **bikes** and **number plates**
2. When a number plate is detected, the region above it (where the rider's head would be) is cropped
3. That crop is passed to a CNN classifier (`helmet-nonhelmet_cnn.h5`) which outputs `helmet` or `no-helmet`
4. The result is drawn on the frame; output is written to `output.avi`

## Project Structure

```
.
├── detect.py                    # Main detection script
├── yolov3-custom.cfg            # YOLOv3 architecture config
├── yolov3-custom_7000.weights   # Custom-trained YOLOv3 weights (via Git LFS)
├── helmet-nonhelmet_cnn.h5      # CNN classifier model (via Git LFS)
└── README.md
```

> **Model files** are stored via [Git LFS](https://git-lfs.com).  
> Run `git lfs pull` after cloning to download them.

## Requirements

- Python 3.7+
- OpenCV built with CUDA support (for GPU acceleration)
- Raspberry Pi 3 Model B+ or any machine with a webcam

Install dependencies:

```bash
pip install opencv-python tensorflow keras imutils
```

> On Raspberry Pi, use a CPU-only build of OpenCV and remove the CUDA lines
> from `detect.py` (lines 12–13).

## Usage

```bash
python detect.py
```

- Press `Esc` to quit
- Output video saved to `output.avi`

## Model Details

| Model | Purpose | Size |
|---|---|---|
| `yolov3-custom_7000.weights` | Bike + number plate detection | ~235 MB |
| `helmet-nonhelmet_cnn.h5` | Helmet classification | ~132 MB |

Both models were custom-trained for Indian road conditions.

## Notes

- CUDA backend is enabled by default in `detect.py` — comment out lines 12–13 to fall back to CPU
- The YOLOv3 config expects 2 classes: `bike` (index 0) and `number plate` (index 1)
- Confidence threshold is set to `0.3`; NMS threshold to `0.4`
