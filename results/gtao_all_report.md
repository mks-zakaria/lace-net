# LACE-Net against gTAO-Net trained on all windows

## 1. Reproduction check (complete windows)

| Model A | Model B | QWK A | QWK B | windows | folds A better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|
| rerun unimodal_facemesh_cw_soft | published unimodal_facemesh_cw_soft | +0.256 ± 0.068 | +0.256 ± 0.068 | 1566 | 0/15 | +0.000 | n/a |

## 2. gTAO-Net: all-window training vs complete-window training (scored on the 1,566 complete windows)

| Model A | Model B | QWK A | QWK B | windows | folds A better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|
| gTAO facemesh_all | gTAO facemesh_cw | +0.310 ± 0.020 | +0.092 ± 0.072 | 1566 | 10/15 | +0.108 | 0.0353 |
| gTAO facemesh_all_soft | gTAO facemesh_cw_soft | +0.260 ± 0.039 | +0.256 ± 0.068 | 1566 | 6/15 | -0.032 | 0.8040 |

## 3a. Equal data: LACE-Net vs gTAO-Net, both trained on all windows, scored on the 1,566 complete windows

| Model A | Model B | QWK A | QWK B | windows | folds A better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|
| LACE all_raw_mlp_acc1_coral | gTAO unimodal_facemesh_all | +0.420 ± 0.051 | +0.310 ± 0.020 | 1566 | 9/15 | +0.140 | 0.2078 |
| LACE all_raw_mlp_acc1_coral | gTAO unimodal_facemesh_all_soft | +0.420 ± 0.051 | +0.260 ± 0.039 | 1566 | 10/15 | +0.266 | 0.0833 |
| LACE all_raw_linear_acc1_coral | gTAO unimodal_facemesh_all | +0.305 ± 0.051 | +0.310 ± 0.020 | 1566 | 8/15 | +0.042 | 0.3894 |
| LACE all_raw_linear_acc1_coral | gTAO unimodal_facemesh_all_soft | +0.305 ± 0.051 | +0.260 ± 0.039 | 1566 | 10/15 | +0.164 | 0.2078 |

## 3b. Equal data: same models, scored on every window both scored

| Model A | Model B | QWK A | QWK B | windows | folds A better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|
| LACE all_raw_mlp_acc1_coral | gTAO unimodal_facemesh_all | +0.386 ± 0.037 | +0.303 ± 0.006 | 2944 | 10/15 | +0.024 | 0.1070 |
| LACE all_raw_mlp_acc1_coral | gTAO unimodal_facemesh_all_soft | +0.386 ± 0.037 | +0.155 ± 0.025 | 2944 | 11/15 | +0.284 | 0.0054 |
| LACE all_raw_linear_acc1_coral | gTAO unimodal_facemesh_all | +0.308 ± 0.038 | +0.303 ± 0.006 | 2944 | 8/15 | +0.048 | 0.5614 |
| LACE all_raw_linear_acc1_coral | gTAO unimodal_facemesh_all_soft | +0.308 ± 0.038 | +0.155 ± 0.025 | 2944 | 11/15 | +0.173 | 0.0181 |
