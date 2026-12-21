# ANOM_StudentTeacher_RD4AD

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.anomaly_ood` |
| Learning paradigm (method) | weakly_supervised (teacher features as targets, registry 2) |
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
| Data | Crop36: Fashion classes normal, letters anomalous |
| Verdict | **pass** - converged, AUROC above 0.6 |
| Metric | AUROC = **0.7275** (reference: chance / trivial baseline = 0.5) |
| Training loss, first 10 % → last 10 % | 0.65942 → 0.14207 |
| Compute | 0.024 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

RD4AD (Deng & Li 2022): frozen teacher encoder, trainable one-class bottleneck (multi-scale fusion to 512 x 4 x 4) and reverse decoder to layer3/2/1 shapes, loss = 1 - cosine per position; score = max of the summed (1 - cos) maps; normal train 7433, test 6699 (4848 anomalies); steps 3000; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ind_anom.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ind_anom.py --model rd4ad
python - <<'EOF'
import json; print(json.load(open("runs/ua_rd4ad/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
