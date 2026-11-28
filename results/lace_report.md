# LACE-Net on DIPSER: results

Protocol: gTAO-Net v2 folds, nested early stopping. Shuffle control within |QWK| <= 0.10: **True**.

## 1. Grid (QWK mean ± s.d. over 3 seeds)

| Config | QWK | Acc | MAE | Recall low/med/high | Params | Ops/window | tau |
|---|---|---|---|---|---|---|---|
| all_raw_mlp_acc1_coral | +0.386 ± 0.037 | 0.691 | 0.313 | 0.80 / 0.59 / 0.00 | 707 | 710 | 4.5 s |
| all_raw_mlp_acc0_coral | +0.338 ± 0.030 | 0.662 | 0.344 | 0.83 / 0.51 / 0.00 | 706 | 706 |  |
| all_raw_linear_acc1_coral | +0.308 ± 0.038 | 0.502 | 0.561 | 0.75 / 0.27 / 0.50 | 45 | 48 | 9.2 s |
| all_raw_linear_acc0_coral | +0.296 ± 0.089 | 0.552 | 0.491 | 0.74 / 0.38 / 0.30 | 44 | 44 |  |
| all_raw_mlp_acc1_soft | +0.283 ± 0.043 | 0.643 | 0.362 | 0.65 / 0.64 / 0.00 | 707 | 710 | 10.4 s |
| all_raw_mlp_acc0_soft | +0.276 ± 0.038 | 0.628 | 0.377 | 0.65 / 0.61 / 0.00 | 706 | 706 |  |
| all_raw_linear_acc1_soft | +0.266 ± 0.013 | 0.540 | 0.492 | 0.71 / 0.38 / 0.20 | 45 | 48 | 12.4 s |
| all_raw_linear_acc0_soft | +0.250 ± 0.091 | 0.566 | 0.470 | 0.65 / 0.49 / 0.17 | 44 | 44 |  |
| all_personal_events_mlp_acc1_soft | +0.156 ± 0.028 | 0.576 | 0.426 | 0.58 / 0.57 / 0.00 | 771 | 774 | 20.7 s |
| all_personal_events_mlp_acc1_coral | +0.133 ± 0.054 | 0.557 | 0.447 | 0.77 / 0.36 / 0.00 | 771 | 774 | 18.4 s |
| all_personal_events_mlp_acc0_soft | +0.097 ± 0.056 | 0.545 | 0.458 | 0.55 / 0.55 / 0.03 | 770 | 770 |  |
| all_personal_events_mlp_acc0_coral | +0.079 ± 0.019 | 0.528 | 0.482 | 0.72 / 0.34 / 0.00 | 770 | 770 |  |
| all_personal_events_linear_acc1_coral | +0.054 ± 0.027 | 0.380 | 0.733 | 0.76 / 0.02 / 0.43 | 49 | 52 | 8.8 s |
| all_personal_events_linear_acc0_coral | +0.050 ± 0.006 | 0.411 | 0.675 | 0.78 / 0.05 / 0.53 | 48 | 48 |  |
| all_personal_events_linear_acc0_soft | +0.047 ± 0.030 | 0.443 | 0.609 | 0.60 / 0.29 / 0.37 | 48 | 48 |  |
| all_personal_events_linear_acc1_soft | +0.024 ± 0.015 | 0.468 | 0.573 | 0.58 / 0.36 / 0.23 | 49 | 52 | 20.6 s |
| cw_raw_linear_acc0_coral | +0.267 ± 0.115 | 0.476 | 0.591 | 0.66 / 0.34 / 0.48 | 44 | 44 |  |
| cw_raw_linear_acc1_soft | +0.251 ± 0.071 | 0.445 | 0.614 | 0.65 / 0.29 / 0.52 | 45 | 48 | 10.5 s |
| cw_raw_mlp_acc0_coral | +0.244 ± 0.005 | 0.510 | 0.518 | 0.85 / 0.25 / 0.29 | 706 | 706 |  |
| cw_raw_linear_acc1_coral | +0.242 ± 0.138 | 0.480 | 0.593 | 0.65 / 0.35 / 0.57 | 45 | 48 | 8.8 s |
| cw_raw_linear_acc0_soft | +0.212 ± 0.085 | 0.475 | 0.588 | 0.60 / 0.38 / 0.48 | 44 | 44 |  |
| cw_raw_mlp_acc1_coral | +0.210 ± 0.020 | 0.489 | 0.536 | 0.84 / 0.22 / 0.33 | 707 | 710 | 7.7 s |
| cw_personal_events_mlp_acc1_soft | +0.143 ± 0.038 | 0.567 | 0.435 | 0.59 / 0.56 / 0.00 | 771 | 774 | 13.8 s |
| cw_raw_mlp_acc1_soft | +0.122 ± 0.120 | 0.504 | 0.505 | 0.73 / 0.33 / 0.00 | 707 | 710 | 9.4 s |
| cw_raw_mlp_acc0_soft | +0.108 ± 0.086 | 0.487 | 0.522 | 0.72 / 0.31 / 0.00 | 706 | 706 |  |
| cw_personal_events_mlp_acc0_soft | +0.095 ± 0.024 | 0.532 | 0.475 | 0.67 / 0.43 / 0.00 | 770 | 770 |  |
| cw_personal_mlp_acc1_soft | +0.077 ± 0.068 | 0.522 | 0.482 | 0.67 / 0.41 / 0.00 | 707 | 710 | 12.7 s |
| cw_personal_events_mlp_acc0_coral | +0.048 ± 0.050 | 0.475 | 0.536 | 0.79 / 0.23 / 0.00 | 770 | 770 |  |
| cw_personal_mlp_acc0_coral | +0.041 ± 0.023 | 0.472 | 0.542 | 0.81 / 0.21 / 0.05 | 706 | 706 |  |
| cw_personal_linear_acc1_coral | +0.020 ± 0.049 | 0.319 | 0.785 | 0.66 / 0.06 / 0.52 | 45 | 48 | 8.9 s |
| cw_personal_mlp_acc1_coral | +0.010 ± 0.088 | 0.451 | 0.556 | 0.83 / 0.16 / 0.10 | 707 | 710 | 10.9 s |
| cw_personal_events_mlp_acc1_coral | +0.008 ± 0.009 | 0.461 | 0.546 | 0.78 / 0.22 / 0.00 | 771 | 774 | 10.7 s |
| cw_personal_events_linear_acc1_soft_shuffle | -0.005 ± 0.026 | 0.461 | 0.565 | 0.49 / 0.44 / 0.05 | 49 | 52 | 11.3 s |
| cw_personal_mlp_acc0_soft | -0.006 ± 0.063 | 0.476 | 0.528 | 0.62 / 0.36 / 0.00 | 706 | 706 |  |
| cw_personal_linear_acc0_coral | -0.007 ± 0.042 | 0.365 | 0.710 | 0.72 / 0.09 / 0.24 | 44 | 44 |  |
| cw_personal_events_linear_acc1_coral | -0.008 ± 0.054 | 0.306 | 0.811 | 0.64 / 0.05 / 0.62 | 49 | 52 | 9.2 s |
| cw_personal_events_linear_acc0_soft | -0.025 ± 0.108 | 0.374 | 0.727 | 0.60 / 0.20 / 0.05 | 48 | 48 |  |
| cw_personal_events_linear_acc1_soft | -0.039 ± 0.090 | 0.417 | 0.659 | 0.53 / 0.33 / 0.24 | 49 | 52 | 15.8 s |
| cw_personal_linear_acc0_soft | -0.040 ± 0.108 | 0.403 | 0.662 | 0.50 / 0.33 / 0.05 | 44 | 44 |  |
| cw_personal_linear_acc1_soft | -0.043 ± 0.041 | 0.365 | 0.727 | 0.54 / 0.23 / 0.33 | 45 | 48 | 8.7 s |
| cw_personal_events_linear_acc0_coral | -0.052 ± 0.122 | 0.346 | 0.751 | 0.63 / 0.13 / 0.33 | 48 | 48 |  |

## 2. LACE-Net against gTAO-Net (identical windows and folds)

| LACE config | gTAO config | LACE QWK | gTAO QWK | folds LACE better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|
| cw_personal_events_linear_acc1_soft | unimodal_facemesh_cw_soft | -0.039 ± 0.090 | +0.256 ± 0.068 | 3/15 | -0.196 | 0.0554 |
| cw_personal_events_linear_acc1_soft | gate_skip1_drop0_soft | -0.039 ± 0.090 | +0.124 ± 0.071 | 3/15 | -0.110 | 0.1070 |
| cw_raw_linear_acc0_coral | unimodal_facemesh_cw_soft | +0.267 ± 0.115 | +0.256 ± 0.068 | 7/15 | -0.010 | 0.5995 |
| cw_raw_linear_acc0_coral | gate_skip1_drop0_soft | +0.267 ± 0.115 | +0.124 ± 0.071 | 11/15 | +0.134 | 0.1354 |
| all_raw_mlp_acc1_coral | unimodal_facemesh_cw_soft | +0.420 ± 0.051 | +0.256 ± 0.068 | 11/15 | +0.213 | 0.0637 |
| all_raw_mlp_acc1_coral | gate_skip1_drop0_soft | +0.420 ± 0.051 | +0.124 ± 0.071 | 12/15 | +0.309 | 0.0067 |

Windows scored by both models, per seed: 1566/1566, 1566/1566, 1566/1566.

Model size (learned parameters): gTAO-Net face-mesh single stream 1,118,083; gTAO-Net gated fusion with link 2,068,679.

## 3. Design-axis contrasts (population cw)

| Axis | pairs | pairs better | median per-seed Δ | Wilcoxon p |
|---|---|---|---|---|
| accumulator (on vs off) | 12 | 6 | +0.009 | 0.5401 |
| personal baseline (vs raw cues) | 8 | 0 | -0.236 | <0.0001 |
| event cues (on vs off) | 8 | 5 | +0.027 | 0.4732 |
| soft target (vs CORAL) | 12 | 5 | +0.017 | 0.9938 |
| MLP scorer (vs linear) | 12 | 7 | +0.047 | 0.2325 |

## 4. Training on all windows, scored on gTAO's 1,566 complete windows

| Model trained on all windows | QWK on complete windows | Same model trained on complete windows | Δ |
|---|---|---|---|
| all_raw_linear_acc1_coral | +0.305 ± 0.051 | +0.242 | +0.063 |
| all_raw_linear_acc1_soft | +0.244 ± 0.017 | +0.251 | -0.007 |
| all_raw_linear_acc0_coral | +0.264 ± 0.090 | +0.267 | -0.003 |
| all_raw_linear_acc0_soft | +0.198 ± 0.116 | +0.212 | -0.014 |
| all_raw_mlp_acc1_coral | +0.420 ± 0.051 | +0.210 | +0.210 |
| all_raw_mlp_acc1_soft | +0.306 ± 0.016 | +0.122 | +0.183 |
| all_raw_mlp_acc0_coral | +0.354 ± 0.032 | +0.244 | +0.110 |
| all_raw_mlp_acc0_soft | +0.299 ± 0.032 | +0.108 | +0.191 |
| all_personal_events_linear_acc1_coral | +0.038 ± 0.025 | -0.008 | +0.046 |
| all_personal_events_linear_acc1_soft | +0.024 ± 0.044 | -0.039 | +0.062 |
| all_personal_events_linear_acc0_coral | +0.052 ± 0.004 | -0.052 | +0.104 |
| all_personal_events_linear_acc0_soft | +0.064 ± 0.060 | -0.025 | +0.090 |
| all_personal_events_mlp_acc1_coral | +0.091 ± 0.065 | +0.008 | +0.083 |
| all_personal_events_mlp_acc1_soft | +0.162 ± 0.065 | +0.143 | +0.019 |
| all_personal_events_mlp_acc0_coral | +0.026 ± 0.009 | +0.048 | -0.022 |
| all_personal_events_mlp_acc0_soft | +0.114 ± 0.029 | +0.095 | +0.019 |

- raw: all-window training better in 5/8 pairs, median per-seed Δ +0.099, Wilcoxon p = 0.0087.
- personal_events: all-window training better in 7/8 pairs, median per-seed Δ +0.054, Wilcoxon p = 0.0105.
