
# Dataset Management

## Purpose
This folder contains dataset documentation and preparation instructions for road damage detection.

## Dataset Requirements
- Road images containing potholes.
- Road images containing cracks.
- Correctly annotated bounding boxes.
- Training, validation, and testing splits.

## Dataset Preparation Tasks
- Inspect the RDD2022 dataset.
- Check annotation quality.
- Map crack categories into one Crack class.
- Keep Pothole as a separate class.
- Verify YOLO annotation format.
- Prevent duplicate images across dataset splits.

## Final Classes
1. Pothole
2. Crack

## Important
Large dataset files should be stored in shared Google Drive or another suitable storage location, not directly in GitHub.
