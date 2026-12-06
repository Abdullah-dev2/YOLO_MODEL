# Hand Gesture Recognition System (YOLOv5)

Real-time computer vision training & detection pipeline for a **published undergraduate research project** exploring hardware-free human-computer interaction using a standard webcam.

> **Interactive preview:** Try the simulated 10-command gesture preview on **[abdullahhussien.me/#work](https://abdullahhussien.me/#work)**.

---

## Overview

Built on top of **Ultralytics YOLOv5**, this project investigates low-latency touchless workstation control without specialized depth cameras or wearables. A curated, annotated 10-class hand gesture dataset was used to fine-tune a lightweight YOLOv5 detector capable of running smoothly on live webcam frames and triggering desktop OS actions plus a voice assistant wake hook.

### Key Highlights

- **10 Distinct Gesture Classes** covering audio, display brightness, media playback, screen capture, voice assistant activation, and power controls.
- **Real-Time Webcam Inference** built around lightweight `yolov5s` (`yolov5s.pt`) and OpenCV frame capture.
- **Safety-First Power Guard** design principle for destructive actions (restart / shutdown) to prevent accidental triggers under varying indoor lighting.
- **End-to-End YOLOv5 Tooling** including training (`train.py`), validation (`val.py`), inference (`detect.py`), export (`export.py`), and benchmarking (`benchmarks.py`).

## Gesture Command Categories

| Category | Target Workstation Actions |
| :--- | :--- |
| **Audio** | Volume Up, Volume Down, Toggle Mute |
| **Display** | Brightness Up, Brightness Down |
| **Media & Capture** | Play / Pause, Screen Capture |
| **Assistant** | Voice Assistant Wake |
| **System *(guarded)*** | Restart Prompt, Shutdown Prompt |

## Repository Structure

```text
YOLO_MODEL/
├── detect.py          # Image, video, and live webcam inference (--source 0)
├── train.py           # Custom dataset fine-tuning script
├── val.py             # Evaluation and mAP validation script
├── export.py          # Model export (ONNX, TorchScript, TFLite, etc.)
├── benchmarks.py      # Inference speed and accuracy benchmarking
├── hubconf.py         # PyTorch Hub entrypoint
├── yolov5s.pt         # YOLOv5s pretrained baseline weights
├── Untitled1.ipynb    # Live OpenCV + PyTorch Hub webcam capture notebook
├── tutorial.ipynb     # Upstream YOLOv5 walkthrough notebook
├── requirements.txt   # Python dependencies
├── LICENSE            # GNU AGPL-3.0 license
└── CITATION.cff       # Upstream Ultralytics citation metadata
```

## Quick Start

### 1. Install Dependencies

```bash
git clone https://github.com/Abdullah-dev2/YOLO_MODEL.git
cd YOLO_MODEL
pip install -r requirements.txt
```

### 2. Run Live Webcam Detection

```bash
python detect.py --weights yolov5s.pt --source 0
```

*(Replace `yolov5s.pt` with your fine-tuned custom gesture weights `best.pt` after training.)*

### 3. Fine-Tune on a Custom Gesture Dataset

```bash
python train.py --img 640 --batch 16 --epochs 100 --data your_dataset.yaml --weights yolov5s.pt
```

### 4. Validate & Export

```bash
python val.py --weights path/to/best.pt --data your_dataset.yaml
python export.py --weights path/to/best.pt --include onnx
```

## Tech Stack

- **Python** · **PyTorch** · **YOLOv5 (Ultralytics)** · **OpenCV** · **TensorFlow** *(research & export pipeline)*

## Attribution & License

The core detection, training, validation, and export scripts in this repository are derived from **[Ultralytics YOLOv5](https://github.com/ultralytics/yolov5)** (see [CITATION.cff](./CITATION.cff)).  
Distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [LICENSE](./LICENSE) for full terms.

## Author

**Abdullah Hussien** — AI Engineer · B.Sc. Artificial Intelligence (Kafr El-Sheikh University)  
[abdullahhussien.me](https://abdullahhussien.me) · [GitHub](https://github.com/Abdullah-dev2) · [LinkedIn](https://www.linkedin.com/in/abdullah-hussein-0a7334258)
