# Hand Gesture Recognition System (YOLOv5)

Training and detection pipeline for a published undergraduate research project on touchless workstation control using a standard webcam.

Interactive command preview: [abdullahhussien.me/#work](https://abdullahhussien.me/#work)

## Overview

Built on Ultralytics YOLOv5 (`yolov5s`), this project uses a curated 10-class hand gesture dataset to run real-time webcam detection and trigger desktop OS controls without depth cameras or wearables. Power commands (restart and shutdown) use a hold-to-confirm guard to avoid accidental triggers under changing indoor light.

### Gesture categories

| Category | Target actions |
| :--- | :--- |
| **Audio** | Volume up, volume down, toggle mute |
| **Display** | Brightness up, brightness down |
| **Media & capture** | Play / pause, capture screen |
| **Assistant** | Voice assistant wake |
| **System (guarded)** | Restart prompt, shutdown prompt |

## Repository layout

```text
YOLO_MODEL/
├── detect.py          # Image, video, and webcam inference (--source 0)
├── train.py           # Custom dataset fine-tuning
├── val.py             # Evaluation and mAP validation
├── export.py          # Model export (ONNX, TorchScript, TFLite)
├── benchmarks.py      # Speed and accuracy benchmarks
├── hubconf.py         # PyTorch Hub entrypoint
├── yolov5s.pt         # Pretrained YOLOv5s baseline weights
├── Untitled1.ipynb    # Live OpenCV + PyTorch Hub webcam capture notebook
├── tutorial.ipynb     # Upstream YOLOv5 walkthrough notebook
├── requirements.txt   # Python dependencies
├── LICENSE            # GNU AGPL-3.0
└── CITATION.cff       # Upstream Ultralytics citation
```

## Usage

```bash
git clone https://github.com/Abdullah-dev2/YOLO_MODEL.git
cd YOLO_MODEL
pip install -r requirements.txt
```

Run webcam inference (swap `yolov5s.pt` for your fine-tuned `best.pt` weights):

```bash
python detect.py --weights yolov5s.pt --source 0
```

Fine-tune, validate, or export on a custom gesture dataset:

```bash
python train.py --img 640 --batch 16 --epochs 100 --data your_dataset.yaml --weights yolov5s.pt
python val.py --weights path/to/best.pt --data your_dataset.yaml
python export.py --weights path/to/best.pt --include onnx
```

## Attribution and license

Core training, detection, validation, and export scripts come from [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) (see [CITATION.cff](./CITATION.cff)) and are distributed under the GNU Affero General Public License v3.0 ([LICENSE](./LICENSE)).
