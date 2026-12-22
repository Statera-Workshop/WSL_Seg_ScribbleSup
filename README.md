# WSL_Seg_ScribbleSup

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-STEP 96 x 320 with image-level / scribble labels derived from the ground truth |
| Verdict | **pass** - converged, mIoU above the most-frequent-class reference |
| Metric | val mIoU (19 classes) = **0.22** (reference: chance / trivial baseline = 0.0182) |
| Training loss, first 10 % → last 10 % | 1.4173 → 0.71956 |
| Compute | 0.016 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

ScribbleSup (Lin et al. 2016) reduced: scribbles propagated to k-means colour-position regions (32 per frame, standing in for superpixels) + partial cross entropy; 2 rounds (round 2 adds the network's confident (> 0.7) predictions of the frame's scribbled classes); scribble pixels 0.0119 of all; 5027 train / 2981 val frames, 3000 steps (first stage); seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_seg.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_seg.py --model scribblesup
python - <<'EOF'
import json; print(json.load(open("runs/wsl_scribblesup/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
