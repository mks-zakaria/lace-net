# LACE-Net on DAiSEE and EngageNet against gTAO-Net

## daisee

Population 7919 clips, 101 students, 7919 with a face mesh, 0 whose 6 frames are identical. P2 shuffled-label control within |QWK| <= 0.10: **True**.

| Protocol | LACE | gTAO | LACE QWK | gTAO QWK | clips | folds LACE better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|---|
| P1 | raw_linear | unimodal_face | +0.064 ± 0.028 | +0.093 ± 0.009 | 1429 | per-seed Δ -0.073, -0.024, +0.009 | - | - |
| P1 | raw_linear | core_skip0_drop0_hybrid | +0.064 ± 0.028 | +0.092 ± 0.038 | 1429 | per-seed Δ -0.113, +0.006, +0.021 | - | - |
| P1 | raw_mlp | unimodal_face | +0.080 ± 0.007 | +0.093 ± 0.009 | 1429 | per-seed Δ -0.016, -0.012, -0.012 | - | - |
| P1 | raw_mlp | core_skip0_drop0_hybrid | +0.080 ± 0.007 | +0.092 ± 0.038 | 1429 | per-seed Δ -0.056, +0.018, -0.000 | - | - |
| P1_test | raw_mlp | unimodal_face | +0.099 ± 0.011 | +0.043 ± 0.013 | 1638 | per-seed Δ +0.055, +0.054, +0.061 | - | - |
| P1_test | raw_mlp | core_skip0_drop0_hybrid | +0.099 ± 0.011 | +0.044 ± 0.018 | 1638 | per-seed Δ +0.070, +0.054, +0.042 | - | - |
| P2 | raw_linear | unimodal_head_pose | +0.112 ± 0.012 | +0.050 ± 0.016 | 7919 | 14/15 | +0.066 | 0.0001 |
| P2 | raw_linear | core_skip0_drop1 | +0.112 ± 0.012 | +0.059 ± 0.012 | 7919 | 13/15 | +0.043 | 0.0006 |
| P2 | raw_mlp | unimodal_head_pose | +0.106 ± 0.017 | +0.050 ± 0.016 | 7919 | 14/15 | +0.072 | 0.0012 |
| P2 | raw_mlp | core_skip0_drop1 | +0.106 ± 0.017 | +0.059 ± 0.012 | 7919 | 14/15 | +0.043 | 0.0004 |

## engagenet

Population 31512 clips, 91 students, 30994 with a face mesh, 30994 whose 6 frames are identical. P2 shuffled-label control within |QWK| <= 0.10: **True**.

| Protocol | LACE | gTAO | LACE QWK | gTAO QWK | clips | folds LACE better | median fold Δ | Wilcoxon p |
|---|---|---|---|---|---|---|---|---|
| P2 | raw_linear | unimodal_facemesh | +0.339 ± 0.001 | +0.366 ± 0.041 | 31512 | 7/15 | -0.022 | 0.5614 |
| P2 | raw_linear | gate_skip1_drop0 | +0.339 ± 0.001 | +0.170 ± 0.028 | 31512 | 15/15 | +0.172 | <0.0001 |
| P2 | raw_mlp | unimodal_facemesh | +0.455 ± 0.022 | +0.366 ± 0.041 | 31512 | 12/15 | +0.101 | 0.0181 |
| P2 | raw_mlp | gate_skip1_drop0 | +0.455 ± 0.022 | +0.170 ± 0.028 | 31512 | 15/15 | +0.296 | <0.0001 |
