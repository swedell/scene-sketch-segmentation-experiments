## CREDITS.md 
This repository is an adapted experimental fork of the official implementation of:

**Open Vocabulary Semantic Scene Sketch Understanding (CVPR 2024)**
Ahmed Bourouis, Judith E. Fan, Yulia Gryaditskaya  
Project page: https://ahmedbourouis.github.io/Scene_Sketch_Segmentation/  
Official code: https://github.com/AhmedBourouis/Scene-Sketch-Segmentation

## What is upstream
The following directories are largely upstream code (with small edits for experimentation and cleanup):
- `models/` (CLIP/VPT-based architecture and helpers)
- `vpt/` (configuration system and utilities)

## What I implemented / modified
- Training experiment logic for:
  - image-only
  - stroke-only
  - image + stroke fusion
- Vector-stroke Transformer encoder (`stroke_transformer.py`)
- Dataset and batching changes for paired raster sketches + stroke sequences (`dataset.py`, `utils.py`)
- Repo hygiene for public release: removed demos, checkpoints, datasets, and logs

## Notes
This repo is intended for research/learning and reproducibility of experiments.
Please follow the licences and terms of all upstream code and datasets.
