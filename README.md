# GroundingDINO + SAM – Grounded Segmentation on Spirent-Style Images (Colab Notebook)

This repository contains a Google Colab notebook that demonstrates a **grounded, open-vocabulary segmentation pipeline**
combining **GroundingDINO** (text-conditioned detection) with **SAM (Segment Anything Model)** (mask generation).

The notebook was used for MSc-level experimental work on material/object understanding in urban imagery (Spirent-style data).
It runs **inference only** (no training).

## What it does
1. Loads a pretrained **GroundingDINO** model
2. Accepts **text prompts** (e.g., “glass window”, “concrete wall”, “road”, “car”)
3. Produces **bounding boxes + confidence scores** for prompt-matched regions
4. Passes boxes to **SAM** to generate **pixel-level masks**
5. Visualizes results by overlaying boxes, labels, and masks
6. Optionally saves outputs (visualizations and/or masks)

## Important terminology
- This notebook produces **pixel-level masks**, but it is **not classical supervised semantic segmentation**.
- Correct description: **open-vocabulary / grounded instance segmentation** (prompt-based masks via detection + SAM).

## How to run
1. Open the notebook in **Google Colab**
2. Select **Runtime → Change runtime type → GPU**
3. Run the cells from top to bottom
4. Provide:
   - paths to input images
   - GroundingDINO and SAM checkpoints (as configured in the notebook)
   - a list of text prompts/classes

## Outputs
Depending on configuration, the notebook can produce:
- Visualized images with **box + mask overlays**
- Individual mask files per detected prompt/object
- Confidence scores for detections (from GroundingDINO)

## Data
This repository does **not** include proprietary or restricted datasets.
If you run the notebook on private datasets, keep data external (e.g., Google Drive) and do not commit it to the repository.

## Models
- **GroundingDINO** – text-conditioned, open-vocabulary object detection
- **SAM (Segment Anything Model)** – prompt-based segmentation mask generation

Pretrained checkpoints are required and are **not** included in this repository.

## Author
Marte Johanne Puck  
MSc Advanced Mechanical Engineering

## Notes
This notebook reflects exploratory MSc-level work focused on qualitative evaluation and workflow prototyping.
Paths and environment setup are optimized for Colab and may require minor changes for local execution.
