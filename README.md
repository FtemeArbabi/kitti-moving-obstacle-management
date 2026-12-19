# Detection and Management of Moving Obstacles for Autonomous Vehicles (KITTI)

Bachelor's thesis project. A camera-based pipeline that detects objects, tracks them, decides whether each one is
**really moving or only appears to move because the ego-vehicle is moving**, checks whether it is **on the road**,
and maps the result to a simple action with a rule-based decision tree.

> Summary in Persian: این پروژه با استفاده از تصاویر دوربین، موانع را تشخیص و ردیابی می‌کند، با کمک سرعت و نرخ چرخش
> خودرو (OXTS) حرکت واقعی را از حرکت ظاهری جدا می‌کند، داخل/خارج جاده بودن را تعیین می‌کند و با یک درخت تصمیم
> یکی از چهار اقدام (پایش، دور زدن، توقف/انتظار، سبقت اختیاری) را پیشنهاد می‌دهد.

## Pipeline

```mermaid
flowchart LR
    V["Video frames"] --> D["YOLOv8 detection"]
    D --> T["DeepSORT tracking"]
    T --> M["Ego-motion compensation<br/>(OXTS speed + yaw rate, depth)"]
    M --> L["moving / stationary"]
    V --> S["SegFormer road mask"]
    S --> R["on road / off road"]
    L --> C["crossing vs same-direction"]
    C --> X["Decision tree"]
    R --> X
    X --> A["monitor / steer around / yield / optional overtake"]
```

## Results (what was actually measured)

| Item | Result |
|---|---|
| YOLOv8n on KITTI 2D detection, mAP@0.5 | **0.824** |
| Per-class AP@0.5 | Car 0.961, Van 0.943, Truck 0.984, Tram 0.959, Misc 0.885, Cyclist 0.841, Pedestrian 0.795, Person_sitting 0.752 |
| Tracked boxes matched to KITTI ground truth (IoU >= 0.5) | 93.8 % |
| Correlation: pixel speed vs. ground-truth relative speed | about 0.27 (weak: pixel motion without depth is not enough) |

## Known limitations

- Depth comes from KITTI ground truth (`z3d` of the matched box), not from stereo vision, so it is available only for matched detections.
- Moving/stationary labels and the decision tree were checked visually on video; there is **no quantitative accuracy** for them yet.
- The translation-compensation step (rotation + forward motion using depth) is implemented; its effect has not been evaluated quantitatively.
- Lane markings are not detected separately (Cityscapes treats them as part of `road`). Bumps and road slope are not modelled.
- Rule thresholds (residual threshold, crossing ratio, confidence/IoU) were tuned by hand on a few sequences.
- Evaluated on 5 KITTI sequences only. No simulator (e.g. CARLA) testing yet.

## Repository layout

```
notebooks/
  01_train_yolov8_kitti.ipynb              train and evaluate YOLOv8 on KITTI 2D detection
  02_tracking_trajectories_gt_speed.ipynb  YOLO + DeepSORT -> trajectories.csv, ground-truth speed/depth matching
  03_oxts_egomotion_road_decision.ipynb    OXTS parsing, ego-motion compensation, road mask, decision tree
  extras/                                  earlier experiments, not part of the reported results
data/README.md                             how to obtain and lay out the data
requirements.txt
```

Run the notebooks in order (they were written for Google Colab with Google Drive; edit the path constants at the top).
Each notebook saves its output as CSV so later notebooks can be re-run without repeating the expensive video processing.

## Data and licenses

- KITTI data is **not** included. It is released under CC BY-NC-SA 3.0 (non-commercial, share-alike).
- Code license: TODO, choose one (for example MIT) before publishing.

## References

- A. Geiger, P. Lenz, R. Urtasun, "Are we ready for autonomous driving? The KITTI vision benchmark suite," CVPR 2012.
- J. Redmon et al., "You Only Look Once: Unified, Real-Time Object Detection," CVPR 2016; Ultralytics YOLOv8.
- N. Wojke, A. Bewley, D. Paulus, "Simple online and realtime tracking with a deep association metric," ICIP 2017.
- E. Xie et al., "SegFormer: Simple and efficient design for semantic segmentation with transformers," NeurIPS 2021.
- M. Cordts et al., "The Cityscapes dataset for semantic urban scene understanding," CVPR 2016.
