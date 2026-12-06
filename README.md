# Hand Gesture Recognition System (YOLOv5)

Real-time recognition of 10 hand gestures that control the computer: volume, brightness, restart, shutdown and voice assistant.

Project page: [abdullahhussien.me/work/hand-gesture-yolov5](https://abdullahhussien.me/work/hand-gesture-yolov5/)

Built on [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) (AGPL-3.0).

## What this repo adds

Compared against upstream Ultralytics YOLOv5 (commit `85acef3a`), this repository adds:

- [`notebooks/webcam-inference.ipynb`](./notebooks/webcam-inference.ipynb) — Jupyter notebook that installs requirements, loads `yolov5s` through PyTorch Hub (`torch.hub.load("ultralytics/yolov5", "yolov5s", pretrained=True)`), and runs live webcam detection with OpenCV (`cv2.VideoCapture(0)`).
- [`README.md`](./README.md) — project summary and setup instructions.

The remaining root files (`detect.py`, `train.py`, `val.py`, `export.py`, `benchmarks.py`, `hubconf.py`, `tutorial.ipynb`, `requirements.txt`, `pyproject.toml`, `CITATION.cff`, `LICENSE`) are unmodified upstream Ultralytics YOLOv5 files.

## Usage

```bash
git clone https://github.com/Abdullah-dev2/YOLO_MODEL.git
cd YOLO_MODEL
pip install -r requirements.txt
```

Pretrained `yolov5s.pt` weights are not tracked in git; YOLOv5 downloads them automatically on first run.

To run the webcam detection notebook:

```bash
jupyter notebook notebooks/webcam-inference.ipynb
```

Press `q` in the OpenCV window to stop the webcam loop.

## Attribution and license

Built on Ultralytics YOLOv5 (AGPL-3.0). See [CITATION.cff](./CITATION.cff) for upstream citation details and [LICENSE](./LICENSE) for the GNU Affero General Public License v3.0.
