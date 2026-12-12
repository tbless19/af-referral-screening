# Single-Lead ECG Atrial Fibrillation Screening for Referral Decisions Using Wearable-Grade Recordings

**SAT 5141: Clinical Decision Support & AI Modeling** · Prince Tawiah · Group 5

| Deliverable | Location |
|---|---|
| Repository | <https://github.com/tbless19/af-referral-screening> |
| Code (one notebook, runs end to end) | [`AF_Screening_Full.ipynb`](AF_Screening_Full.ipynb) |
| Results tables (all numbers below) | [`results_notebook/SUMMARY.md`](results_notebook/SUMMARY.md) and CSV files in [`results_notebook/`](results_notebook/) |
| Figures | [`results_notebook/figures/`](results_notebook/figures/) |
| Presentation slides | [`presentation/AF_Screening_Final.pptx`](presentation/AF_Screening_Final.pptx) and [`PDF`](presentation/AF_Screening_Final.pdf) |
| Watch the presentation video | [`here`](https://docs.google.com/videos/d/1farcUPRUoRiJdGT1iuTxrYyUY-TfyKAz83TUIw2vNnU/play) |
| Datasets | Public on PhysioNet; downloaded by the notebook (see [Data](#3-data)) |

| Datasets | Public on PhysioNet; downloaded by the notebook (see [Data](#data)) |

---

## 1. Overview

Atrial fibrillation (AF) is the most common sustained arrhythmia and a major cause of preventable stroke. It is often silent, so single-lead ECGs from watches and handheld devices are attractive for screening. The problem is the referral burden: in a mostly healthy population, even a small false-positive rate produces many unnecessary cardiology referrals.

**Clinical question.** *Should an adult be referred for a 12-lead ECG or patch monitor based on one single-lead ECG?*

The project builds and compares five decision-support models on PTB-XL lead I (a wearable proxy). It then tests them, without retraining, on real handheld-device recordings from the PhysioNet/CinC 2017 Challenge. Performance is reported in screening terms: sensitivity-first thresholds, PPV and referrals per 1,000 people at realistic AF prevalence (1–10%), subgroup fairness, calibration and decision-curve net benefit.

## 2. Key results

### 2.1 Performance at the threshold frozen on PTB-XL validation

The threshold for each model is the highest cut-off reaching ≥ 90% sensitivity on the PTB-XL validation fold. It is then frozen for every test set. 95% bootstrap CIs (1,000 resamples) are in `SUMMARY.md`.

| Model | Test set | AUROC | AUPRC | Sens % | Spec % | PPV % | F1 |
|---|---|---|---|---|---|---|---|
| RR-irregularity rule (baseline) | Internal | 0.910 | 0.352 | 90.7 | 87.6 | 35.2 | 0.507 |
| | External | 0.896 | 0.348 | 92.5 | 79.0 | 30.8 | 0.462 |
| Logistic regression | Internal | 0.980 | 0.786 | 88.1 | 97.3 | 71.1 | 0.787 |
| | External | 0.954 | 0.723 | 77.2 | 95.5 | 63.3 | 0.696 |
| Gradient boosting | Internal | **0.984** | 0.854 | 89.4 | 97.9 | 75.8 | 0.821 |
| | External | 0.963 | 0.802 | 77.2 | 97.5 | 75.6 | 0.764 |
| 1D residual CNN | Internal | 0.976 | 0.834 | 87.4 | 98.0 | 76.7 | 0.817 |
| | External | 0.935 | 0.542 | 80.1 | 90.9 | 47.0 | 0.592 |
| **GBM + CNN ensemble** | Internal | **0.984** | **0.915** | 86.1 | **99.1** | **87.2** | **0.867** |
| | External | **0.972** | **0.836** | 75.5 | **98.8** | **86.1** | **0.805** |

*Internal = PTB-XL fold 10 (2,180 adults, 151 AF, 6.9%). External = CinC 2017 AF vs Normal + Other rhythm, noisy recordings excluded (8,249 recordings, 758 AF, 9.2%).*

### 2.2 Resolving the external sensitivity drop

At the frozen threshold, the learned models refer only 75–80% of AF recordings from the handheld device, against the 90% target. The fix was tested in three steps in notebook section 5.9:

1. **Alternative scoring rules** (mean, top-2 mean, most suspicious window, share of AF windows). Scoring by the most suspicious window restores ~90% sensitivity, but specificity falls to 82% for gradient boosting.
2. **Threshold recalibration on a small local sample.** The threshold is re-set on a stratified 20% slice of CinC and evaluated only on the other 80%, repeated over 100 random splits.
3. **Review of missed AF** by recording length, heart rate, signal quality and R-peak detection.

**Finding.** The drop is a shift in the operating threshold between devices, not a loss of discrimination. External AUROC stays high (0.93–0.97), and a locally calibrated threshold restores about 90% sensitivity for every model. The GBM + CNN ensemble keeps the most specificity at that point:

| Model (mean of windows, CinC-calibrated threshold) | Sens % | Spec % | False referrals per 1,000 screened at 1% prevalence | PPV at 1% / 3% prevalence |
|---|---|---|---|---|
| RR-irregularity rule | 89.8 | 81.1 | 187 | 4.6% / 12.8% |
| Logistic regression | 89.6 | 88.4 | 114 | 7.3% / 19.3% |
| Gradient boosting | 89.4 | 90.4 | 95 | 8.6% / 22.4% |
| 1D CNN | 89.4 | 85.2 | 147 | 5.7% / 15.7% |
| **GBM + CNN ensemble** | **89.7** | **93.1** | **69** | **11.5% / 28.6%** |

*Median of 100 random 20/80 splits; the 95% ranges are in `cinc_recalibration_repeated_splits.csv` (ensemble: sensitivity 82.7–94.0%, specificity 90.2–96.5%).*

**How much local data is needed.** The same experiment was repeated with smaller calibration samples (`cinc_calibration_sample_size.csv`). Median sensitivity stays near 90% at every size, but small samples make the threshold unreliable:

| Calibration sample (ensemble) | AF recordings in sample | Held-out sensitivity, median (95% range) | Held-out specificity, median |
|---|---|---|---|
| 2.5% of CinC (206 recordings) | 19 | 91.9 (74.9–99.0) | 91.6 |
| 5% (412) | 38 | 90.9 (79.8–98.0) | 92.4 |
| 10% (824) | 76 | 90.2 (83.2–95.8) | 93.0 |
| 20% (1,649) | 151 | 89.7 (82.7–94.0) | 93.1 |
| 30% (2,474) | 227 | 90.1 (84.4–94.2) | 93.0 |

About 150 labelled AF recordings from the target device keep sensitivity within roughly 83–94%. Beyond that the range barely narrows.

**What still gets missed.** AF with a slow ventricular rate is the main miss: at the frozen threshold, ensemble sensitivity is 62% below 80 bpm against 93% at ≥ 110 bpm (gradient boosting: 66% vs 92%). AF recordings missed by gradient boosting also have higher P-wave consistency (median 0.52 vs 0.28 in referred AF), so the "absent P wave" feature is less reliable on handheld recordings.

**Operating points of the ensemble.**

| Operating point | Sens % | Spec % | Referrals per 1,000 at 1% prevalence | PPV at 1% |
|---|---|---|---|---|
| Ensemble, frozen PTB-XL threshold (high specificity) | 75.5 | 98.8 | 20 | 38.3% |
| Ensemble, CinC-calibrated threshold (screening target) | 89.7 | 93.1 | 78 | 11.5% |

The CinC-calibrated threshold meets the 90% sensitivity target with about 3.9 times as many referrals as the frozen threshold (78 vs 20 per 1,000 screened).

### 2.3 Other findings

* **Referral burden.** At 1% prevalence and the frozen threshold, the RR rule makes 208 false referrals per 1,000 screened (22 per true AF). The ensemble makes 12 (1.6 per true AF).
* **False referrals by rhythm (ensemble).** 0.2% of normal, 3.4% of other-rhythm and 25% of noisy recordings are referred. Noisy recordings have the highest false-referral rate; other rhythms give the largest number of false referrals (82 vs 69 recordings).
* **Fairness (PTB-XL test).** For every model, sensitivity CIs overlap across age bands (<65, 65–74, ≥75) and between women and men, so no group is clearly under-referred. Specificity is significantly lower at ≥75 years (ensemble 96.3% [94.5–97.9] vs 99.9% under 65; gradient boosting 93.0% vs 99.3%). Older adults therefore receive more false referrals; other irregular rhythms are more common at that age.
* **Interpretability.** The most important gradient-boosting feature is P-wave consistency, followed by RR range and RR Shannon entropy. These are the two ECG signs of AF that clinicians use.
* **Calibration and decision curve.** The ensemble has the lowest calibrated Brier score (0.014 internal, 0.030 external). All learned models give positive net benefit over "refer everyone" and "refer no one" at 1–50% threshold probabilities (`decision_curve_internal.png`).

### 2.4 Comparison with published benchmarks

| Benchmark | Reported | This project |
|---|---|---|
| Tateno & Glass (2001), RR detector, MIT-BIH AF | Sens ≈ 94%, spec ≈ 97% | RR rule 90.7% / 87.6% (10 s windows, many irregular non-AF rhythms) |
| Hannun et al. (2019), deep CNN, single-lead ambulatory ECG | AUROC ≈ 0.97, F1 0.837 | Ensemble AUROC 0.984, F1 0.867 (internal) |
| Strodthoff et al. (2021), PTB-XL rhythm benchmark, 12 leads | Macro AUROC ≈ 0.957 | 0.984 on lead I, AF only (an easier binary task) |
| Clifford et al. (2017), CinC 2017 Challenge | Top entries ≈ 0.83 mean F1, trained on CinC | Ensemble AF F1 0.805 with no CinC training |
| Smartwatch alert studies: Perez et al. (2019), Apple Heart Study; Lubitz et al. (2022), Fitbit Heart Study | PPV 0.84 (Apple), 0.98 (Fitbit) | Per-recording PPV 12–38% at 1% prevalence, 29–66% at 3% |

---

## 3. Data

| Dataset | Role | Size used | Link |
|---|---|---|---|
| **PTB-XL** v1.0.3 (Wagner et al., 2020) | Development: folds 1–8 train, 9 validation, 10 internal test (patient-level) | 21,610 adult 10 s ECGs, lead I, 7.0% AF | https://physionet.org/content/ptb-xl/1.0.3/ |
| **PhysioNet/CinC 2017** (Clifford et al., 2017) | External test only (handheld AliveCor device) | 8,528 recordings, 9–61 s, single lead; labels from `REFERENCE-v3.csv` | https://physionet.org/content/challenge-2017/1.0.0/ |

CinC 2017 labels come from `REFERENCE-v3.csv`, the dataset's final label file (758 AF, 5,076 normal, 2,415 other rhythm, 279 noisy), which the notebook downloads alongside the recordings.

The datasets (~3.3 GB unpacked) are not stored in this repository. Section 2.1 of the notebook downloads and unpacks them into `data/` automatically. A data audit (section 2.3) checks the download against the documented counts and confirms that no patient appears in more than one split. All 12 checks pass (`results_notebook/data_audit.json`).

**Cohort.** All 21,799 PTB-XL records → 21,666 aged ≥ 18 → 21,610 after excluding flutter without AF. Train 17,261 (1,211 AF), validation 2,169 (151 AF), test 2,180 (151 AF).

## 4. Methods

* **Pre-processing (both datasets):** 0.5–40 Hz zero-phase band-pass, resampling to 300 Hz, robust z-score (median / MAD), 10 s windows. A CinC recording's score is the mean of its window probabilities.
* **Features (23)**, built around the two ECG signs of AF:
  * *Irregular rhythm:* heart rate, SDNN, RMSSD, pNN50/pNN20, RR coefficient of variation, RR range, Poincaré SD1/SD2, turning-point ratio, Shannon entropy.
  * *Absent P waves:* P-wave consistency, P/QRS energy ratio, 4–9 Hz fibrillatory power, spectral entropy, QRS amplitude variability.
* **Models:**
  1. **RR-irregularity rule** (baseline, no learning): score = 1 − exp(−5 · RMSSD / mean RR).
  2. **Logistic regression:** L2 penalty, C tuned on validation.
  3. **Gradient boosting:** scikit-learn HistGradientBoosting, learning rate, depth and L2 tuned on validation.
  4. **1D residual CNN** on the raw waveform: stem convolution, 4 residual blocks (32→128 channels), ~0.49 M parameters. Trained with weighted BCE, AdamW and early stopping on validation AUPRC; augmented with polarity flip, gain, noise and time shift.
  5. **GBM + CNN ensemble:** unweighted mean of the two probabilities, with no fitted parameters. It was added after the external drop was observed and is labelled post-hoc throughout.
* **Class imbalance (~7% AF):** class weights, not resampling.
* **Operating threshold:** the highest cut-off with ≥ 90% sensitivity on validation, frozen for all test sets. Sensitivity comes first because a missed AF risks stroke, while a false referral costs one confirmatory test.
* **Evaluation:** AUROC, AUPRC, sensitivity, specificity, PPV, NPV, F1, Platt-calibrated Brier score, all with 1,000-resample bootstrap CIs; PPV and referrals per 1,000 at 1–10% prevalence; age and sex subgroups; decision-curve net benefit; permutation importance.

## 5. Repository structure

```
AF_Screening_Full.ipynb        Complete pipeline: download, audit, features, models, evaluation (commented)
requirements.txt               Python packages and versions used for the reported run
results_notebook/
  SUMMARY.md                   All headline tables (generated by the last notebook cell)
  metrics.csv                  Metrics with 95% CIs, every model x test set
  ppv_referral_burden.csv      PPV and referrals per 1,000 at 1-10% prevalence
  subgroups_ptbxl_test.csv     Age and sex subgroup metrics
  cinc_aggregation_rules.csv   Sensitivity-drop step 1: scoring rules
  cinc_recalibration*.csv      Sensitivity-drop step 2: CinC-calibrated thresholds (single and 100 splits)
  cinc_missed_af_*.csv         Sensitivity-drop step 3: who is missed
  predictions_*.csv            Per-recording predictions of every model
  figures/                     All figures (ROC/PR, PPV vs prevalence, subgroups, calibration, decision curve, ...)
  models/                      Trained gradient boosting / logistic regression (joblib) and CNN weights
presentation/                  Slides (.pptx, .pdf) and recording
data/                          Created by the notebook; not in git
```

## 6. How to reproduce

```bash
git clone https://github.com/tbless19/af-referral-screening.git
cd af-referral-screening
python -m venv .venv && .venv\Scripts\activate        # Windows (source .venv/bin/activate on macOS/Linux)
pip install -r requirements.txt                          # reported run: CUDA 11.8 build of torch
jupyter notebook AF_Screening_Full.ipynb                 # then Run All
```

* The first run downloads ~3 GB of data and extracts features, which takes about 25 minutes or longer depending on the machine. Later runs use the cache in `data/cache/` and take about 5 minutes.
* The CNN trains only when a CUDA GPU is available. With `REUSE_CNN = True` the saved weights in `results_notebook/models/cnn.pt` are reused, which reproduces the reported numbers. Without a GPU, the CNN and the ensemble are skipped and the other models still run.
* `QUICK = True` in section 1 runs a few-minute test of the code on a subsample; its numbers are not valid results.
* Seeds are fixed (`SEED = 42`). Reported run: Python 3.11.4, scikit-learn 1.5.2, PyTorch 2.6.0 (CUDA 11.8).

## 7. Limitations

* PTB-XL lead I is a proxy for a wearable. It is recorded on a 12-lead cart, with resting patients and clean signals.
* CinC 2017 is labelled per recording, not per patient, and has no age or sex, so external fairness cannot be checked.
* Results are per recording. Real screening programmes repeat recordings over days, which raises PPV (Fitbit Heart Study, Lubitz et al., 2022).
* The ensemble and the CinC-calibrated threshold were chosen after the external drop was seen. The recalibration is evaluated on held-out CinC recordings only; no other device and no prospective cohort were tested.
* Slow AF (< 80 bpm) is under-detected on handheld recordings (ensemble sensitivity 62% at the frozen threshold).

## 8. References

* Clifford, G. D., et al. (2017). AF classification from a short single lead ECG recording: The PhysioNet/Computing in Cardiology Challenge 2017. *Computing in Cardiology, 44*. https://doi.org/10.22489/CinC.2017.065-469
* Elhaddad, M., & Hamam, S. (2024). AI-driven clinical decision support systems: An ongoing pursuit of potential. *Cureus, 16*(4), e57728. https://doi.org/10.7759/cureus.57728
* Hannun, A. Y., et al. (2019). Cardiologist-level arrhythmia detection and classification in ambulatory electrocardiograms using a deep neural network. *Nature Medicine, 25*(1), 65–69. https://doi.org/10.1038/s41591-018-0268-3
* Lubitz, S. A., et al. (2022). Detection of atrial fibrillation in a large population using wearable devices: The Fitbit Heart Study. *Circulation, 146*(19), 1415–1424. https://doi.org/10.1161/CIRCULATIONAHA.122.060291
* Perez, M. V., et al. (2019). Large-scale assessment of a smartwatch to identify atrial fibrillation. *New England Journal of Medicine, 381*(20), 1909–1917. https://doi.org/10.1056/NEJMoa1901183
* Strodthoff, N., Wagner, P., Schaeffter, T., & Samek, W. (2021). Deep learning for ECG analysis: Benchmarks and insights from PTB-XL. *IEEE Journal of Biomedical and Health Informatics, 25*(5), 1519–1528. https://doi.org/10.1109/JBHI.2020.3022989
* Tateno, K., & Glass, L. (2001). Automatic detection of atrial fibrillation using the coefficient of variation and density histograms of RR and ΔRR intervals. *Medical & Biological Engineering & Computing, 39*(6), 664–671. https://doi.org/10.1007/BF02345439
* Vickers, A. J., & Elkin, E. B. (2006). Decision curve analysis: A novel method for evaluating prediction models. *Medical Decision Making, 26*(6), 565–574. https://doi.org/10.1177/0272989X06295361
* Wagner, P., et al. (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data, 7*, 154. https://doi.org/10.1038/s41597-020-0495-6
