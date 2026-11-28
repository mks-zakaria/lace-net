# LACE-Net

**Readable Behavioural Cues as a Baseline for Attention and Engagement Recognition: A Paired
Comparison With a Multimodal Network on DIPSER, DAiSEE and EngageNet**

> **Educational use.** Copyright (c) 2026 Zakaria Makhkhas, Amal Rifai and Abdelalim Sadiq.
> This work may be used for educational and research purposes with citation; see
> [NOTICE.md](./NOTICE.md).
>
> **This repository holds the results only.** The code and the manuscript are not
> distributed here; they are available from the corresponding author on reasonable request.

The article is in preparation for journal submission and is not yet peer reviewed.

LACE-Net computes 14 behavioural cues per frame from a face mesh (eye opening, gaze, head
orientation, mouth, brows, position and motion), summarises each cue with Tchebichef moments
of order 0 to 2 (level, trend, curvature: 42 features), scores them with a linear layer or a
16-unit network (44 to 707 parameters) and predicts an ordinal level with a CORAL head. It is
compared, on the same samples, folds and seeds, with
[gTAO-Net](https://github.com/mks-zakaria/gtao-net), a multimodal network of about one
million parameters per stream.

## Results

QWK is the quadratic weighted kappa (mean ± s.d. over 3 seeds).

| Setting | LACE-Net | gTAO-Net | Paired test |
|---|---|---|---|
| DIPSER slice, folds group student-sessions (707 parameters) | 0.386 ± 0.037 | face mesh, equal data: not significantly different | 9 of 15 folds, p = 0.21 |
| DIPSER slice, folds group students | 0.376 ± 0.009 | not re-run under this protocol | |
| DAiSEE, subject-grouped folds | 0.112 | 0.059 | p < 0.001 |
| EngageNet (frame-level redistribution) | 0.455 | 0.366 | p = 0.018 |

What these numbers do and do not show:

- On DIPSER the agreement with the labels lies mostly between students (correlation 0.67)
  and is small within a session (0.12). The model mainly separates students, not moments.
- The DIPSER evidence is one class group (20 students, two sessions). The model has not been
  evaluated on the full 57-student release or on a held-out class.
- On DAiSEE all values, LACE-Net included, are far below published video models.
- Two components inspired by human judgement did not help: a personal baseline lowered QWK
  in all matched pairs under both protocols, and an evidence accumulator had no consistent
  effect.
- The session-grouped folds leave 18 or 19 of the 20 students in training. The
  student-grouped run was added to test this; its decision rule was written before the
  output ([`PLAN_student_folds.md`](./PLAN_student_folds.md)).

## Contents

| Path | Content |
|---|---|
| `results/grid_v2/` | DIPSER grid with folds that group student-sessions: per-seed metrics, out-of-fold predictions, log |
| `results/grid_v2_student/` | the same grid with folds that group students |
| `results/grid_v1/` | earlier grid, kept for comparison |
| `results/clips_v1/` | DAiSEE and EngageNet runs |
| `results/gtao_fm_all/` | the face-mesh model of gTAO-Net trained on the same windows (equal data) |
| `results/*_report.json`, `results/*_report.md`, `results/analysis_kaggle/` | paired comparisons with gTAO-Net |
| `tables/`, `figures/` | the tables and figures of the article as generated from the results |
| `PLAN_student_folds.md` | the decision rule written before the student-grouped run |
| `SHA256SUMS` | checksums of every file in `results/`, `tables/` and `figures/` |

Result files identify samples by the pseudonymous keys of the datasets. No recording, image
or feature file is included.

## Datasets

[DIPSER](https://arxiv.org/abs/2502.20209) is distributed by its authors on request;
[DAiSEE](https://arxiv.org/abs/1609.01885) and
[EngageNet](https://dl.acm.org/doi/10.1145/3577190.3614164) are available from their
authors.

## Terms

The results may be used for educational and research purposes with citation; see
[NOTICE.md](./NOTICE.md) and [`CITATION.cff`](./CITATION.cff).
