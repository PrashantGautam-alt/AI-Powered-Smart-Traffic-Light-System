# AI-Powered-Smart-Traffic-Light-System

# Smart Signal Controller — YOLO + Max-Pressure Demo

Compact demo that runs YOLOv8 object detection, a simple centroid tracker, and a Max-Pressure traffic-signal controller on an input video. Produces an annotated output MP4 with region overlays, motion trails, a right-hand dashboard (counts, pressures, phase, timers, sparkline), and implements spillback guarding and optional emergency preemption.

---

## Key features

* YOLOv8 detection of vehicles (car, truck, bus, motorcycle/motorbike, bicycle).
* Greedy nearest-neighbor tracker with id + short motion trail.
* Auto-generated ROIs (N, S, E, W triangular approaches + CENTER box) or load custom ROI JSON.
* Max-Pressure controller:

  * decision epoch, min/max green, clearance time, spillback penalty, emergency preemption.
* Writes annotated video to disk for analysis.

---

## Quick start

1. Create virtual environment and install:

```bash
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -U pip
pip install numpy opencv-python ultralytics
```

2. Run demo (default args):

```bash
python demo.py --video "Surveillance Camera Footage.mp4" --out "out_demo.mp4" --model "yolov8n.pt" --device cpu
```

3. Useful variants:

```bash
# GPU
python demo.py --device cuda

# Limit frames for quick test
python demo.py --max_frames 500

# Emergency preemption demo
python demo.py --emergency_at 10 --emergency_for 8 --emergency_dir NS
```

---

## Important CLI options (most-used)

* `--video` (path) — input video.
* `--out` (path) — output MP4.
* `--roi` (path) — optional ROI JSON.
* `--model` — YOLO model (default `yolov8n.pt`).
* `--device` — `cpu`, `cuda`, `mps`.
* `--imgsz` — detection image size (int).
* `--conf` — detection confidence threshold.
* `--epoch`, `--min_green`, `--max_green`, `--clearance`, `--alpha`, `--spill_limit` — controller params.
* `--emergency_at`, `--emergency_for`, `--emergency_dir` — preemption.

---

## ROI JSON format

Provide `--roi my_rois.json` where keys are `"N"`, `"S"`, `"E"`, `"W"` (required) and `"CENTER"` (optional). Points are image `[x,y]` pairs.

Example:

```json
{
  "N": [[0,0],[1280,0],[640,360]],
  "S": [[0,720],[1280,720],[640,360]],
  "E": [[1280,0],[1280,720],[640,360]],
  "W": [[0,0],[0,720],[640,360]],
  "CENTER": [[520,320],[760,320],[760,400],[520,400]]
}
```

If not provided, ROIs are auto-generated from frame size.

---

## How it works (short)

1. **Detect:** YOLO → keep vehicle labels → convert to centroids.
2. **Track:** greedy nearest-neighbor tracker (centroid, velocity, trail).
3. **Count:** test centroids against ROIs (N/S/E/W/CENTER).
4. **Smooth:** short moving average across frames.
5. **Control:** compute pressures:
   `P(NS) = qN + qS - alpha * (center_load if center_load >= spill_limit else 0)`
   choose phase = argmax{P(NS), P(EW)} with min/max green, clearance, and emergency handling.
6. **Render:** annotated frame + right dashboard panel; write MP4.

---

## Quick tuning tips

* If many missed detections: try larger YOLO model (`yolov8m`/`yolov8l`) or lower `--conf`.
* Slow? lower `--imgsz`, use `--device cuda`.
* Tracker `dist_thresh` tuned for vehicle pixel size (default 48).
* For sensitive spillback detection adjust `--spill_limit` and `--alpha`.
* If switching too often, increase `--min_green` or `--epoch`.

---

## Troubleshooting

* Video not opening → check path and quoting.
* No detections → ensure `ultralytics` installed and model file exists.
* Output unplayable → confirm write permissions and codec (uses `mp4v`).
* ROI mismatch → create a `--roi` JSON matching exact frame coordinates.

---

## Suggested improvements

* Replace greedy tracker with ByteTrack/DeepSORT for stronger ID persistence.
* Add turn-movement estimation and lane-level spillback (homography + lane masks).
* Export decisions & counts to CSV for offline analysis.
* Add MQTT/HTTP export to test with a traffic-controller hardware-in-loop.

---

## Files

* `demo.py` — main script (single-file demo).
* (Optional) add `my_rois.json`, models, or sample video in repo.

---

## License

Add a `LICENSE` (e.g., MIT) if you plan to publish.

