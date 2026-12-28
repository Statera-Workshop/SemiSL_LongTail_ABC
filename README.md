# SemiSL_LongTail_ABC

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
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
| Data | Crop36-LT (imbalance 10), 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | balanced test top-1 (36 classes, long-tailed training) = **0.8374** (reference: chance / trivial baseline = 0.793) |
| Training loss, first 10 % → last 10 % | 3.46392 → 0.22502 |
| Compute | 0.042 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

ABC (Lee et al. 2021): auxiliary balanced classifier head on the shared features, trained on labelled crops and confident pseudo-labels with Bernoulli masks p_k = n_min / n_k (plus FixMatch on the main head); the balanced head is evaluated; Crop36-LT: 1044 labelled (max 71 / min 7 per class), 9529 unlabelled, 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model abc
python - <<'EOF'
import json; print(json.load(open("runs/semib_abc/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
