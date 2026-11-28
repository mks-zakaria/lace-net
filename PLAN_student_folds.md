# LACE-Net on DIPSER with student-grouped folds: rule written before the run

Written 2026-11-27, after the Kaggle notebook `lace-net-dipser-grid-v2-student-folds`
(version 1) was pushed and before any of its output was seen.

**Why.** The v1 grid reuses the gTAO-Net v2 folds, which group student-sessions. The slice
holds two sessions of each of the 20 students, so in the "all windows" population the other
session of the same student is in the training fold for 18 to 19 students of 20 (checked on
the stored predictions: 148 to 296 of 2,944 scored windows are student-disjoint, from 1 or 2
students per seed). The who/when decomposition of the stored predictions of the headline
model (`all_raw_mlp_acc1_coral`) gives between-student r 0.71, within-student r 0.24 and
within-session r 0.16. Two cues (face position x and y) and one (face scale) describe where
the student sits.

**Run.** Same code, cues, seeds, nested early stopping and configurations; the only change is
that both sessions of a student go to the same outer fold (`kaggle/train_person/`).

**Rule.**
1. The DIPSER claim of the draft ("LACE-Net matches gTAO-Net's face-mesh model") is kept only
   if `all_raw_mlp_acc1_coral` reaches a mean QWK of at least 0.20 over the three seeds under
   student-grouped folds and the permuted-label control stays within |QWK| <= 0.10.
2. If it does not, the article reports both protocols side by side and states that the
   session-grouped DIPSER scores depend on having seen the student.
3. Whatever the outcome, the comparison with gTAO-Net on DIPSER stays descriptive: gTAO-Net
   was not re-run with student-grouped folds on the same windows, and the slice has 20
   students of one class group. The full-release finding of the gTAO-Net study (scores fall
   again on a held-out class) is cited as a limit that this run cannot remove.

The personal-baseline, accumulator, event-cue, soft-target and scorer contrasts are recomputed
from the new run with the same paired tests; they are secondary.
