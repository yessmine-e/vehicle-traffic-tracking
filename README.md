# Vehicle detection, tracking and counting from roadside video

Single-camera baseline in Google Colab: **YOLO11n → ByteTrack → trajectories → homography → line counts → entry/exit movement counts**.

Test video: AI City Challenge 2021 Track 1, `Dataset_A/cam_1.mp4` (1280×960, 10 FPS, 300 s, 3,000 frames).

## Status

This is a **working prototype, not a validated counting system**. Detection and tracking run end to end and produce usable trajectories. The line and movement counts are **not yet reliable**: they have not been compared with ground truth, and the diagnostics below point to under-counting.

## Contents

| File | Description |
|---|---|
| `vehicle_traffic_pipeline_colab.ipynb` | Notebook with code and outputs (the embedded video output was removed to keep the file small) |
| `results/trajectories.csv` | One row per vehicle per frame: pixel position (bottom-centre of the box) and projected road coordinates |
| `results/track_summary.csv` | One row per track ID: class, first/last frame, observations, mean confidence |
| `results/line_counts.csv` | Crossings of a horizontal counting line, by class and direction |
| `results/movement_counts.csv` | Entry zone → exit zone movements |

## Results

### Detection and tracking

| Metric | Value |
|---|---|
| Frames with at least one tracked vehicle | 2,660 / 3,000 (88.7 %) |
| Observations (detections kept by the tracker) | 9,425 |
| Mean vehicles per frame | 3.5 |
| Unique track IDs | 575 (499 car, 58 truck, 18 bus) |
| Median track length | 7 frames (0.7 s) |
| Tracks shorter than 10 frames | 55 % |
| Mean detection confidence | 0.53 |

### Counts (not validated)

| Line event | Count |
|---|---|
| above → below | 12 |
| below → above | 5 |
| total (all cars) | 17 |

| Movement | Count |
|---|---|
| entry_left → exit_left | 14 |
| entry_left → exit_right | 5 |
| entry_right → exit_right | 3 |

## Analysis

What works:
- The detector finds vehicles in almost 90 % of frames, and the pipeline writes reproducible frame-level trajectories.
- The code is modular: detection, tracking, counting and evaluation are separate steps.

Known limitations:
1. **Fragmented tracks.** 575 IDs over 5 minutes, with a median length of 0.7 s, means ByteTrack often loses vehicles and gives them new IDs (occlusion, small distant vehicles, a nano detector at 10 FPS). Fragmented tracks rarely cover a full entry → exit path, so movements are under-counted.
2. **Unreliable line counting.** Only 11 tracks span the counting line, but 17 crossings were counted: jitter of the box bottom near the line counts the same vehicle more than once. A hysteresis band or a once-per-ID rule is needed.
3. **Generic geometry.** The counting line and the entry/exit zones are fixed fractions of the image, not drawn on the real lanes of `cam_1`. The counts therefore do not match the official AI City movements.
4. **Placeholder homography.** The four calibration points are placeholders, so `x_road_m` / `y_road_m` are not real metres (values reach ±14 km). Do not use them for speed or distance.
5. **No ground-truth evaluation.** The health-report and evaluation cells are in the notebook but were not run, so there is no precision, recall, MOTA, IDF1 or count error yet.

## Next steps

1. Draw the line and zones on the real lanes of `cam_1` (or use the AI City ROI and movement definitions) and count each track ID at most once.
2. Reduce fragmentation: use a larger detector (YOLO11s/m), lower the tracker's activation threshold, increase the track buffer, or try BoT-SORT.
3. Count manually for 1–2 minutes of video and report count MAE and relative error per movement.
4. Calibrate the homography with real measured road points before reporting distances or speeds.

## Run

Open the notebook in Google Colab with a GPU runtime and run all cells. It downloads the AI City 2021 Track 1 archive and writes the annotated MP4 and the CSV files.

> The annotated video (`annotated_traffic_tracking.mp4`, ~200 MB) is over GitHub's 100 MB file limit, so it is not in the repository.
