# Scene Sketch Segmentation (Adapted Experiments)

This repository is an **adapted experimental fork** of the official CVPR 2024 project
**“Open Vocabulary Semantic Scene Sketch Understanding”** by Ahmed Bourouis et al.
It focuses on **training-time experiments** around raster sketches, vector strokes, and feature fusion.

Upstream project:
- Project page: https://ahmedbourouis.github.io/Scene_Sketch_Segmentation/
- Official code: https://github.com/AhmedBourouis/Scene-Sketch-Segmentation

## What this repo is
A research/learning codebase to run and compare:
1) **Image-only** (raster sketch) baseline
2) **Stroke-only** (vector stroke) encoder baseline
3) **Image + stroke fusion** (training-time fusion via token/feature concatenation)
The focus is on experimentation and understanding model behaviour rather than production deployment.

## What I changed
- Added/modified training experiment logic to support image-only, stroke-only, and fusion runs
- Added/modified a Transformer-based encoder for vector stroke sequences
- Updated dataset loading / batching for paired raster + stroke inputs


## What I did NOT change
The core CLIP/VPT-based architecture and vision–language segmentation approach comes from the upstream project.
See `CREDITS.md` for details.

## Dataset
This repo does **not** include any dataset files.
The upstream project uses FSCOCO-based scene sketch data and related splits/annotations (see upstream links above).
You must download datasets from their original sources and follow their licences/terms.

## Setup
Create an environment and install dependencies:

```bash
pip install -r requirements.txt
```

## Training (example)
```bash
python train.py --config-file vpt/configs/base-prompt.yaml
```
## Repo structure
- `models/`  CLIP/VPT-based model code (from upstream, with minor adaptations)
- `vpt/`     configs + utilities (from upstream/adapted)
- `train.py` training experiments (main entry point)
- `stroke_transformer.py` stroke encoder (experiment component)
- `dataset.py` and `utils.py` data + helpers

## Notes
This repository focuses on model architecture and training experiments.
UI demos, datasets, and trained checkpoints are intentionally excluded.

## What I Learned

Through this project, I gained hands-on experience with:
- Understanding and modifying large research codebases built on CLIP and Vision Transformers
- Working with self-attention and cross-attention mechanisms in vision–language models
- Designing and running controlled experiments to compare different input modalities
- Handling both raster image data and variable-length vector stroke sequences
- Cleaning and documenting research code for reproducibility and public sharing

This project helped me bridge the gap between reading research papers and working with real-world implementation details.