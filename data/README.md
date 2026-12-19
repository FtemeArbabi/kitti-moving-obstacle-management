# Data layout

No data is stored in this repository. KITTI is published under CC BY-NC-SA 3.0, so download it yourself from
<https://www.cvlibs.net/datasets/kitti/>.

## What is needed

| Used for | KITTI download | Notebook |
|---|---|---|
| Training YOLOv8 | 2D Object Detection (images + labels), converted to YOLO format | 01 |
| Tracking and evaluation | Tracking benchmark: left color images (`image_02`), training labels (`label_02`), GPS/IMU (`oxts`) | 02, 03 |

Evaluation uses five sequences from the **training** split of the tracking benchmark: `0015, 0016, 0018, 0019, 0020`.
The training and test splits are numbered independently, and labels (`label_02`) exist only for the training split.

## Folder layout expected by the notebooks (Google Drive)

```
Autonomous Vehicles/
├── YOLO Models/best.pt          # weights trained in notebook 01
├── Videos/0015.mp4 ...          # one mp4 per sequence, built from the image_02 frames
├── KITTI_tracking/
│   ├── label_02/0015.txt ...
│   └── oxts/0015.txt ...
└── (CSV and video outputs are written here)
```

The path constants are defined in the first cells of each notebook (`MODEL_PATH`, `VIDEO_DIR`, `LABEL_DIR`, `OXTS_DIR`).
Edit them to match your own folders.
