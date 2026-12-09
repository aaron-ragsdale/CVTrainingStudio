# CVTrainingStudio

A local-first OpenSportSense workspace for designing and evaluating computer vision pipelines.

## Run
Open `index.html` in a modern browser or serve the repository root through GitHub Pages (main branch, root folder). No build step or server is required.

## Current capabilities
- Define a target output and compare YOLO, TrackNet and LSTM input/output contracts.
- Configure temporal context, sampling, stride, resolution, features and training hyperparameters.
- Open local images/video, annotate normalized bounding boxes, ball centers and timestamped events; export JSON/CSV.
- Inspect a suggested pipeline and basic dataset readiness checks.
- Test a synthetic shot crossing rule with observation noise and missing samples; record expected vs actual outcomes.
- Export training configuration and a starter Ultralytics YOLO Python script (requires a separately prepared dataset.yaml).
- Record experiment manifests and manually measured metrics; import/export project JSON.

## Limitations
This is a browser prototype, not a full neural-network training platform. No automatic annotation, real model inference, TrackNet/LSTM trainers, dataset conversion, or automatic model evaluation are implemented yet. Simulation is a simplified 2D rule test, not evidence of real model accuracy. Media stays in memory; configuration and annotations use browser local storage. Retain original media and export projects regularly. Annotation filenames should be unique.

## Desktop roadmap
Move persistent media and datasets to a filesystem-backed store; add a Python/PyTorch training service with architecture-specific adapters, ONNX inference, automatic annotation, session-level dataset splits, real held-out video evaluation, and versioned model artifacts. Keep the browser UI and JSON contracts reusable.

## Video clipping
Open Video clipping, select a source, mark start/end, label and queue clips, then export individual MP4s and a JSON manifest. FFmpeg.wasm loads on demand from a pinned CDN. Accurate mode re-encodes; fast mode copies streams and may start at a keyframe. Resolution changes apply only to accurate mode. The browser prototype limits inputs to 500 MiB; available memory may impose a lower practical limit. Native FFmpeg is planned for desktop. Browser playback depends on source codec support.

## Visual pipelines and demo media (v0.3)
Pipeline includes draggable nodes, typed connections, cycle rejection, editable settings, freeze flags, three presets, and JSON import/export. It defines graphs only; actual model execution and tensor-shape validation are not implemented. The built-in sample library generates original synthetic basketball stills and six-second animated videos from repository source (`samples.js`). These are illustrations, not real athlete photographs or training benchmarks. Video generation uses canvas capture and MediaRecorder; browser codec support varies. Use the examples in Dataset & annotation and Video clipping.

## Game corrections and expanded library (v0.6)
The visual graph library includes MediaPipe Pose/Hands/Face/Holistic, alternative pose and detector architectures, temporal and classical classifiers, tracking, segmentation, depth and feature processing. These are design-only nodes, not working inference or training adapters. A shot feedback graph is included. The correction inbox in Dataset & annotation accepts local JSON packets, displays proposed boxes for review, and exports accepted examples with their images. Inbox contents are in memory; export before refreshing. Accepting an example does not retrain any model.

Game integration contract: `{ "schema": "cvstudio-corrections-v1", "items": [{ "id": "unique-id", "image": "data:image/jpeg;base64,...", "label": "ball", "source": "dribble-game", "model": "model-version", "box": { "x": 0.2, "y": 0.3, "w": 0.1, "h": 0.1 } }] }`. Coordinates are normalized top-left and width/height relative to the original uncropped frame. Capture only with user permission, avoid collecting bystander footage, retain original model version, and require human review. In-game capture/export and automated retraining are future integrations.
