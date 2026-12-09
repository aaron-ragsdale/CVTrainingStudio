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
