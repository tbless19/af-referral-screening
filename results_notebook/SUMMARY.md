# Results summary

Operating threshold: highest threshold reaching >= 90% sensitivity on the PTB-XL validation fold, frozen for all test sets. CinC recordings scored as the mean of 10 s window probabilities.

## Cohort

### PTB-XL (lead I, adults)

| split | n | n_af | af_pct | age_mean | age_sd | female_pct | n_patients |
|---|---|---|---|---|---|---|---|
| train | 17261 | 1211 | 7.0 | 60.0 | 16.5 | 47.9 | 14904 |
| val | 2169 | 151 | 7.0 | 60.6 | 17.3 | 48.1 | 1932 |
| test | 2180 | 151 | 6.9 | 61.4 | 17.3 | 48.4 | 1891 |

### CinC 2017 (external)

| label | n | duration_mean_s | windows |
|---|---|---|---|
| A | 758 | 32.3 | 2440 |
| N | 5076 | 32.1 | 16264 |
| O | 2415 | 34.3 | 8274 |
| ~ | 279 | 24.4 | 675 |

## Discrimination and operating-point performance (95% bootstrap CI)

| Model | Dataset | n (AF) | AUROC | AUPRC | Sens % | Spec % | PPV % | F1 |
|---|---|---|---|---|---|---|---|---|
| RR-irregularity rule | PTB-XL test (internal) | 2180 (151) | 0.910 (0.879-0.933) | 0.352 (0.302-0.425) | 90.7 (85.4-95.0) | 87.6 (86.1-88.9) | 35.2 (30.5-39.8) | 0.507 |
| RR-irregularity rule | CinC 2017 AF vs Normal+Other (external) | 8249 (758) | 0.896 (0.886-0.906) | 0.348 (0.323-0.373) | 92.5 (90.7-94.3) | 79.0 (78.1-79.9) | 30.8 (28.9-32.7) | 0.462 |
| RR-irregularity rule | CinC 2017 AF vs Normal (external) | 5834 (758) | 0.949 (0.940-0.958) | 0.702 (0.665-0.742) | 92.5 (90.6-94.4) | 88.7 (87.9-89.5) | 55.0 (52.5-57.8) | 0.690 |
| Logistic regression | PTB-XL test (internal) | 2180 (151) | 0.980 (0.969-0.988) | 0.786 (0.709-0.860) | 88.1 (82.5-93.0) | 97.3 (96.6-98.0) | 71.1 (64.6-77.5) | 0.787 |
| Logistic regression | CinC 2017 AF vs Normal+Other (external) | 8249 (758) | 0.954 (0.946-0.961) | 0.723 (0.690-0.755) | 77.2 (74.3-80.1) | 95.5 (95.0-96.0) | 63.3 (60.1-66.4) | 0.696 |
| Logistic regression | CinC 2017 AF vs Normal (external) | 5834 (758) | 0.968 (0.962-0.974) | 0.862 (0.839-0.884) | 77.2 (74.5-80.0) | 97.4 (97.0-97.8) | 81.7 (78.8-84.4) | 0.794 |
| Gradient boosting | PTB-XL test (internal) | 2180 (151) | 0.984 (0.973-0.993) | 0.854 (0.789-0.912) | 89.4 (83.8-94.0) | 97.9 (97.3-98.5) | 75.8 (69.4-81.8) | 0.821 |
| Gradient boosting | CinC 2017 AF vs Normal+Other (external) | 8249 (758) | 0.963 (0.957-0.969) | 0.802 (0.774-0.830) | 77.2 (74.1-79.9) | 97.5 (97.1-97.8) | 75.6 (72.4-78.6) | 0.764 |
| Gradient boosting | CinC 2017 AF vs Normal (external) | 5834 (758) | 0.976 (0.972-0.981) | 0.909 (0.891-0.926) | 77.2 (74.4-80.0) | 99.1 (98.8-99.3) | 92.6 (90.3-94.5) | 0.842 |
| 1D CNN | PTB-XL test (internal) | 2180 (151) | 0.976 (0.958-0.990) | 0.834 (0.768-0.892) | 87.4 (81.5-92.3) | 98.0 (97.4-98.6) | 76.7 (70.4-82.8) | 0.817 |
| 1D CNN | CinC 2017 AF vs Normal+Other (external) | 8249 (758) | 0.935 (0.926-0.942) | 0.542 (0.507-0.581) | 80.1 (77.2-82.9) | 90.9 (90.2-91.5) | 47.0 (44.3-49.7) | 0.592 |
| 1D CNN | CinC 2017 AF vs Normal (external) | 5834 (758) | 0.955 (0.947-0.962) | 0.737 (0.704-0.774) | 80.1 (77.2-82.7) | 94.2 (93.5-94.9) | 67.4 (64.6-70.6) | 0.732 |
| GBM + CNN ensemble | PTB-XL test (internal) | 2180 (151) | 0.984 (0.969-0.995) | 0.915 (0.868-0.953) | 86.1 (79.6-91.3) | 99.1 (98.6-99.5) | 87.2 (81.8-92.3) | 0.867 |
| GBM + CNN ensemble | CinC 2017 AF vs Normal+Other (external) | 8249 (758) | 0.972 (0.966-0.977) | 0.836 (0.809-0.863) | 75.5 (72.5-78.4) | 98.8 (98.5-99.0) | 86.1 (83.7-88.5) | 0.805 |
| GBM + CNN ensemble | CinC 2017 AF vs Normal (external) | 5834 (758) | 0.983 (0.978-0.988) | 0.939 (0.926-0.952) | 75.5 (72.7-78.4) | 99.8 (99.7-99.9) | 98.3 (97.1-99.3) | 0.854 |

## Referral burden at screening prevalence (per 1,000 people screened)

| Model | dataset | prevalence | ppv | referrals_per_1000 | false_referrals_per_1000 | missed_af_per_1000 | false_referrals_per_true_af |
|---|---|---|---|---|---|---|---|
| RR-irregularity rule | PTB-XL test (internal) | 0.010 | 0.069 | 132.030 | 122.957 | 0.927 | 13.552 |
| RR-irregularity rule | PTB-XL test (internal) | 0.030 | 0.184 | 147.692 | 120.473 | 2.781 | 4.426 |
| RR-irregularity rule | PTB-XL test (internal) | 0.050 | 0.278 | 163.353 | 117.989 | 4.636 | 2.601 |
| RR-irregularity rule | CinC 2017 AF vs Normal+Other (external) | 0.010 | 0.043 | 217.266 | 208.018 | 0.752 | 22.493 |
| RR-irregularity rule | CinC 2017 AF vs Normal+Other (external) | 0.030 | 0.120 | 231.559 | 203.815 | 2.256 | 7.346 |
| RR-irregularity rule | CinC 2017 AF vs Normal+Other (external) | 0.050 | 0.188 | 245.853 | 199.613 | 3.760 | 4.317 |
| Logistic regression | PTB-XL test (internal) | 0.010 | 0.251 | 35.156 | 26.348 | 1.192 | 2.991 |
| Logistic regression | PTB-XL test (internal) | 0.030 | 0.506 | 52.240 | 25.816 | 3.576 | 0.977 |
| Logistic regression | PTB-XL test (internal) | 0.050 | 0.635 | 69.323 | 25.283 | 5.960 | 0.574 |
| Logistic regression | CinC 2017 AF vs Normal+Other (external) | 0.010 | 0.147 | 52.519 | 44.802 | 2.282 | 5.805 |
| Logistic regression | CinC 2017 AF vs Normal+Other (external) | 0.030 | 0.345 | 67.050 | 43.897 | 6.847 | 1.896 |
| Logistic regression | CinC 2017 AF vs Normal+Other (external) | 0.050 | 0.473 | 81.580 | 42.992 | 11.412 | 1.114 |
| Gradient boosting | PTB-XL test (internal) | 0.010 | 0.299 | 29.921 | 20.981 | 1.060 | 2.347 |
| Gradient boosting | PTB-XL test (internal) | 0.030 | 0.566 | 47.378 | 20.557 | 3.179 | 0.766 |
| Gradient boosting | PTB-XL test (internal) | 0.050 | 0.689 | 64.835 | 20.133 | 5.298 | 0.450 |
| Gradient boosting | CinC 2017 AF vs Normal+Other (external) | 0.010 | 0.236 | 32.696 | 24.978 | 2.282 | 3.236 |
| Gradient boosting | CinC 2017 AF vs Normal+Other (external) | 0.030 | 0.486 | 47.626 | 24.473 | 6.847 | 1.057 |
| Gradient boosting | CinC 2017 AF vs Normal+Other (external) | 0.050 | 0.617 | 62.557 | 23.969 | 11.412 | 0.621 |
| 1D CNN | PTB-XL test (internal) | 0.010 | 0.309 | 28.259 | 19.517 | 1.258 | 2.233 |
| 1D CNN | PTB-XL test (internal) | 0.030 | 0.578 | 45.348 | 19.123 | 3.775 | 0.729 |
| 1D CNN | PTB-XL test (internal) | 0.050 | 0.700 | 62.437 | 18.728 | 6.291 | 0.428 |
| 1D CNN | CinC 2017 AF vs Normal+Other (external) | 0.010 | 0.081 | 98.404 | 90.396 | 1.992 | 11.288 |
| 1D CNN | CinC 2017 AF vs Normal+Other (external) | 0.030 | 0.213 | 112.594 | 88.570 | 5.976 | 3.687 |
| 1D CNN | CinC 2017 AF vs Normal+Other (external) | 0.050 | 0.316 | 126.784 | 86.744 | 9.960 | 2.166 |
| GBM + CNN ensemble | PTB-XL test (internal) | 0.010 | 0.482 | 17.880 | 9.271 | 1.391 | 1.077 |
| GBM + CNN ensemble | PTB-XL test (internal) | 0.030 | 0.740 | 34.911 | 9.083 | 4.172 | 0.352 |
| GBM + CNN ensemble | PTB-XL test (internal) | 0.050 | 0.829 | 51.942 | 8.896 | 6.954 | 0.207 |
| GBM + CNN ensemble | CinC 2017 AF vs Normal+Other (external) | 0.010 | 0.383 | 19.705 | 12.159 | 2.454 | 1.611 |
| GBM + CNN ensemble | CinC 2017 AF vs Normal+Other (external) | 0.030 | 0.655 | 34.551 | 11.913 | 7.361 | 0.526 |
| GBM + CNN ensemble | CinC 2017 AF vs Normal+Other (external) | 0.050 | 0.764 | 49.398 | 11.667 | 12.269 | 0.309 |

## Subgroups (PTB-XL test)

| Model | subgroup | level | n | n_pos | Sens % | Spec % |
|---|---|---|---|---|---|---|
| RR-irregularity rule | Age | 65-74 | 495 | 33 | 93.9 (83.0-100.0) | 88.7 (85.9-91.4) |
| RR-irregularity rule | Age | <65 | 1136 | 28 | 89.3 (76.1-100.0) | 92.6 (91.1-94.2) |
| RR-irregularity rule | Age | >=75 | 549 | 90 | 90.0 (83.6-95.6) | 74.3 (70.0-78.2) |
| RR-irregularity rule | Sex | Female | 1056 | 70 | 95.7 (90.8-100.0) | 86.1 (83.8-88.2) |
| RR-irregularity rule | Sex | Male | 1124 | 81 | 86.4 (79.3-93.8) | 89.0 (87.0-90.7) |
| Logistic regression | Age | 65-74 | 495 | 33 | 90.9 (80.0-100.0) | 98.9 (97.9-99.8) |
| Logistic regression | Age | <65 | 1136 | 28 | 82.1 (67.1-95.8) | 98.6 (97.9-99.3) |
| Logistic regression | Age | >=75 | 549 | 90 | 88.9 (81.4-94.3) | 92.6 (90.1-95.1) |
| Logistic regression | Sex | Female | 1056 | 70 | 92.9 (85.9-98.6) | 96.9 (95.8-97.9) |
| Logistic regression | Sex | Male | 1124 | 81 | 84.0 (75.9-92.3) | 97.8 (96.8-98.6) |
| Gradient boosting | Age | 65-74 | 495 | 33 | 87.9 (74.6-97.4) | 99.4 (98.5-100.0) |
| Gradient boosting | Age | <65 | 1136 | 28 | 89.3 (78.0-100.0) | 99.3 (98.7-99.7) |
| Gradient boosting | Age | >=75 | 549 | 90 | 90.0 (83.3-95.0) | 93.0 (90.5-95.2) |
| Gradient boosting | Sex | Female | 1056 | 70 | 92.9 (85.9-98.4) | 98.0 (97.1-98.8) |
| Gradient boosting | Sex | Male | 1124 | 81 | 86.4 (78.9-93.2) | 97.8 (97.0-98.6) |
| 1D CNN | Age | 65-74 | 495 | 33 | 84.8 (70.5-96.1) | 98.7 (97.6-99.6) |
| 1D CNN | Age | <65 | 1136 | 28 | 85.7 (70.3-96.7) | 99.6 (99.3-100.0) |
| 1D CNN | Age | >=75 | 549 | 90 | 88.9 (82.4-95.1) | 93.5 (91.3-95.6) |
| 1D CNN | Sex | Female | 1056 | 70 | 87.1 (79.4-94.2) | 98.2 (97.3-99.0) |
| 1D CNN | Sex | Male | 1124 | 81 | 87.7 (80.0-94.2) | 97.9 (96.9-98.7) |
| GBM + CNN ensemble | Age | 65-74 | 495 | 33 | 84.8 (69.7-95.9) | 99.8 (99.1-100.0) |
| GBM + CNN ensemble | Age | <65 | 1136 | 28 | 89.3 (78.0-100.0) | 99.9 (99.6-100.0) |
| GBM + CNN ensemble | Age | >=75 | 549 | 90 | 85.6 (78.1-91.8) | 96.3 (94.5-97.9) |
| GBM + CNN ensemble | Sex | Female | 1056 | 70 | 88.6 (80.3-95.7) | 99.4 (98.9-99.8) |
| GBM + CNN ensemble | Sex | Male | 1124 | 81 | 84.0 (76.1-90.9) | 98.8 (98.1-99.3) |

## External sensitivity drop (CinC 2017 AF vs Normal+Other)

### Scoring rules at the frozen threshold (all external recordings)

| Model | Rule | AUROC | Sens % | Spec % | PPV % | f1 |
|---|---|---|---|---|---|---|
| RR-irregularity rule | Mean of windows | 0.896 (0.886-0.906) | 92.5 (90.7-94.3) | 79.0 (78.1-79.9) | 30.8 (28.9-32.7) | 0.462 |
| RR-irregularity rule | Mean of top 2 windows | 0.859 (0.848-0.870) | 94.7 (93.0-96.3) | 65.8 (64.8-66.9) | 21.9 (20.4-23.3) | 0.356 |
| RR-irregularity rule | Most suspicious window | 0.790 (0.778-0.802) | 97.0 (95.6-98.1) | 52.8 (51.7-53.8) | 17.2 (16.0-18.4) | 0.292 |
| RR-irregularity rule | >= 50% of windows flagged | 0.901 (0.891-0.911) | 92.2 (90.1-94.1) | 77.6 (76.6-78.6) | 29.4 (27.6-31.3) | 0.446 |
| Logistic regression | Mean of windows | 0.954 (0.946-0.961) | 77.2 (74.3-80.1) | 95.5 (95.0-96.0) | 63.3 (60.1-66.4) | 0.696 |
| Logistic regression | Mean of top 2 windows | 0.945 (0.937-0.953) | 86.1 (83.5-88.4) | 89.4 (88.7-90.1) | 45.1 (42.4-47.5) | 0.592 |
| Logistic regression | Most suspicious window | 0.908 (0.899-0.917) | 90.6 (88.6-92.7) | 75.8 (74.8-76.7) | 27.5 (25.7-29.3) | 0.422 |
| Logistic regression | >= 50% of windows flagged | 0.910 (0.898-0.923) | 82.5 (79.8-85.0) | 91.5 (90.9-92.1) | 49.6 (46.7-52.2) | 0.619 |
| Gradient boosting | Mean of windows | 0.963 (0.957-0.969) | 77.2 (74.1-79.9) | 97.5 (97.1-97.8) | 75.6 (72.4-78.6) | 0.764 |
| Gradient boosting | Mean of top 2 windows | 0.961 (0.955-0.968) | 85.4 (82.7-87.7) | 93.3 (92.7-93.8) | 56.3 (53.4-58.8) | 0.678 |
| Gradient boosting | Most suspicious window | 0.956 (0.950-0.963) | 90.9 (88.8-93.0) | 82.1 (81.2-82.9) | 33.9 (32.0-36.2) | 0.494 |
| Gradient boosting | >= 50% of windows flagged | 0.926 (0.913-0.938) | 82.2 (79.4-84.7) | 94.5 (94.0-95.0) | 60.3 (57.2-63.2) | 0.696 |
| 1D CNN | Mean of windows | 0.935 (0.926-0.942) | 80.1 (77.2-82.9) | 90.9 (90.2-91.5) | 47.0 (44.3-49.7) | 0.592 |
| 1D CNN | Mean of top 2 windows | 0.931 (0.923-0.939) | 87.9 (85.4-90.3) | 86.8 (86.0-87.6) | 40.3 (37.9-42.7) | 0.552 |
| 1D CNN | Most suspicious window | 0.923 (0.914-0.930) | 91.0 (88.8-93.1) | 82.3 (81.4-83.1) | 34.2 (32.2-36.2) | 0.497 |
| 1D CNN | >= 50% of windows flagged | 0.903 (0.891-0.915) | 86.1 (83.8-88.5) | 88.6 (87.9-89.3) | 43.4 (40.9-45.9) | 0.577 |
| GBM + CNN ensemble | Mean of windows | 0.972 (0.966-0.977) | 75.5 (72.5-78.4) | 98.8 (98.5-99.0) | 86.1 (83.7-88.5) | 0.805 |
| GBM + CNN ensemble | Mean of top 2 windows | 0.972 (0.965-0.977) | 82.8 (80.2-85.4) | 97.0 (96.6-97.4) | 73.7 (70.7-76.6) | 0.780 |
| GBM + CNN ensemble | Most suspicious window | 0.967 (0.961-0.973) | 87.9 (85.4-90.2) | 93.3 (92.7-93.8) | 57.0 (54.1-59.9) | 0.691 |
| GBM + CNN ensemble | >= 50% of windows flagged | 0.926 (0.914-0.938) | 79.4 (76.5-82.2) | 97.7 (97.4-98.0) | 77.8 (74.9-80.5) | 0.786 |

### Threshold re-set on a 20% CinC tuning slice, evaluated on the other 80% (6600 recordings, 607 AF)

| Model | Rule | threshold_from | threshold | Sens % | Spec % | PPV % | False referrals /1000 at 1% |
|---|---|---|---|---|---|---|---|
| RR-irregularity rule | Mean of windows | PTB-XL val (frozen) | 0.462 | 92.3 (90.1-94.2) | 78.9 (78.0-80.0) | 30.7 (28.8-32.8) | 208.600 |
| RR-irregularity rule | Mean of windows | CinC tuning slice | 0.495 | 89.6 (87.3-91.8) | 81.1 (80.1-82.1) | 32.5 (30.4-34.7) | 187.000 |
| RR-irregularity rule | Mean of top 2 windows | PTB-XL val (frozen) | 0.462 | 94.6 (92.7-96.2) | 65.6 (64.4-66.8) | 21.8 (20.3-23.4) | 340.300 |
| RR-irregularity rule | Mean of top 2 windows | CinC tuning slice | 0.601 | 87.3 (84.7-89.7) | 77.9 (76.9-78.9) | 28.6 (26.6-30.7) | 218.500 |
| RR-irregularity rule | Most suspicious window | PTB-XL val (frozen) | 0.462 | 96.7 (95.3-98.1) | 52.6 (51.4-53.8) | 17.1 (15.9-18.4) | 469.600 |
| RR-irregularity rule | Most suspicious window | CinC tuning slice | 0.651 | 88.0 (85.2-90.5) | 62.8 (61.5-64.0) | 19.3 (17.9-20.8) | 368.700 |
| RR-irregularity rule | >= 50% of windows flagged | PTB-XL val (frozen) | 0.500 | 91.9 (89.7-94.0) | 77.4 (76.4-78.5) | 29.2 (27.4-31.2) | 223.300 |
| RR-irregularity rule | >= 50% of windows flagged | CinC tuning slice | 0.667 | 91.3 (89.1-93.4) | 80.1 (79.0-81.1) | 31.7 (29.7-33.9) | 197.200 |
| Logistic regression | Mean of windows | PTB-XL val (frozen) | 0.820 | 77.1 (73.6-80.3) | 95.4 (94.9-95.9) | 63.1 (59.5-66.3) | 45.300 |
| Logistic regression | Mean of windows | CinC tuning slice | 0.597 | 89.6 (87.1-92.0) | 88.7 (87.8-89.5) | 44.6 (41.7-47.2) | 111.800 |
| Logistic regression | Mean of top 2 windows | PTB-XL val (frozen) | 0.820 | 85.8 (83.2-88.4) | 89.4 (88.6-90.2) | 45.0 (42.1-47.8) | 105.100 |
| Logistic regression | Mean of top 2 windows | CinC tuning slice | 0.758 | 89.0 (86.4-91.3) | 87.4 (86.5-88.2) | 41.6 (38.9-44.4) | 125.100 |
| Logistic regression | Most suspicious window | PTB-XL val (frozen) | 0.820 | 90.6 (88.3-92.8) | 75.9 (74.9-77.0) | 27.6 (25.7-29.6) | 238.700 |
| Logistic regression | Most suspicious window | CinC tuning slice | 0.859 | 88.8 (86.3-91.3) | 78.2 (77.2-79.3) | 29.2 (27.2-31.3) | 215.700 |
| Logistic regression | >= 50% of windows flagged | PTB-XL val (frozen) | 0.500 | 82.2 (79.3-85.1) | 91.4 (90.7-92.1) | 49.3 (46.2-52.2) | 84.700 |
| Logistic regression | >= 50% of windows flagged | CinC tuning slice | 0.333 | 89.5 (86.9-91.8) | 78.2 (77.3-79.3) | 29.4 (27.4-31.5) | 215.400 |
| Gradient boosting | Mean of windows | PTB-XL val (frozen) | 0.675 | 77.3 (73.7-80.5) | 97.4 (97.0-97.8) | 75.2 (71.5-78.3) | 25.600 |
| Gradient boosting | Mean of windows | CinC tuning slice | 0.320 | 91.9 (89.6-93.9) | 87.8 (87.0-88.6) | 43.4 (40.6-46.0) | 120.400 |
| Gradient boosting | Mean of top 2 windows | PTB-XL val (frozen) | 0.675 | 85.7 (82.9-88.2) | 93.3 (92.6-93.9) | 56.3 (53.1-59.3) | 66.700 |
| Gradient boosting | Mean of top 2 windows | CinC tuning slice | 0.464 | 91.4 (89.0-93.5) | 87.5 (86.7-88.3) | 42.6 (40.0-45.1) | 123.700 |
| Gradient boosting | Most suspicious window | PTB-XL val (frozen) | 0.675 | 91.4 (89.2-93.7) | 82.2 (81.3-83.1) | 34.3 (32.0-36.5) | 175.900 |
| Gradient boosting | Most suspicious window | CinC tuning slice | 0.563 | 92.9 (90.9-94.8) | 79.5 (78.6-80.5) | 31.5 (29.4-33.6) | 202.500 |
| Gradient boosting | >= 50% of windows flagged | PTB-XL val (frozen) | 0.500 | 82.7 (79.6-85.6) | 94.5 (93.9-95.1) | 60.3 (56.9-63.3) | 54.500 |
| Gradient boosting | >= 50% of windows flagged | CinC tuning slice | 0.000 | 100.0 (100.0-100.0) | 0.0 (0.0-0.0) | 9.2 (8.5-9.9) | 990.000 |
| 1D CNN | Mean of windows | PTB-XL val (frozen) | 0.890 | 80.1 (76.8-83.2) | 90.7 (90.0-91.4) | 46.6 (43.4-49.6) | 91.800 |
| 1D CNN | Mean of windows | CinC tuning slice | 0.745 | 91.3 (89.0-93.6) | 83.9 (83.0-84.7) | 36.5 (33.9-38.8) | 159.200 |
| 1D CNN | Mean of top 2 windows | PTB-XL val (frozen) | 0.890 | 87.8 (85.1-90.5) | 86.8 (86.0-87.6) | 40.3 (37.6-42.9) | 130.700 |
| 1D CNN | Mean of top 2 windows | CinC tuning slice | 0.844 | 90.4 (88.1-92.7) | 83.9 (83.0-84.7) | 36.3 (33.9-38.7) | 158.900 |
| 1D CNN | Most suspicious window | PTB-XL val (frozen) | 0.890 | 91.4 (89.2-93.8) | 82.1 (81.1-83.0) | 34.2 (31.8-36.4) | 176.800 |
| 1D CNN | Most suspicious window | CinC tuning slice | 0.881 | 91.8 (89.6-93.9) | 81.4 (80.4-82.3) | 33.3 (31.1-35.5) | 184.000 |
| 1D CNN | >= 50% of windows flagged | PTB-XL val (frozen) | 0.500 | 86.3 (83.5-89.0) | 88.5 (87.7-89.2) | 43.2 (40.4-46.0) | 113.700 |
| 1D CNN | >= 50% of windows flagged | CinC tuning slice | 0.000 | 100.0 (100.0-100.0) | 0.0 (0.0-0.0) | 9.2 (8.5-9.9) | 990.000 |
| GBM + CNN ensemble | Mean of windows | PTB-XL val (frozen) | 0.801 | 75.3 (71.7-78.7) | 98.7 (98.4-99.0) | 85.6 (82.4-88.5) | 12.700 |
| GBM + CNN ensemble | Mean of windows | CinC tuning slice | 0.578 | 90.6 (88.2-92.8) | 92.8 (92.1-93.4) | 56.0 (52.6-59.0) | 71.500 |
| GBM + CNN ensemble | Mean of top 2 windows | PTB-XL val (frozen) | 0.801 | 83.4 (80.6-86.4) | 97.0 (96.5-97.4) | 73.7 (70.3-76.7) | 29.900 |
| GBM + CNN ensemble | Mean of top 2 windows | CinC tuning slice | 0.635 | 91.9 (89.7-94.0) | 91.5 (90.9-92.2) | 52.4 (49.3-55.5) | 83.800 |
| GBM + CNN ensemble | Most suspicious window | PTB-XL val (frozen) | 0.801 | 88.8 (86.1-91.1) | 93.3 (92.7-94.0) | 57.3 (54.2-60.4) | 66.400 |
| GBM + CNN ensemble | Most suspicious window | CinC tuning slice | 0.717 | 91.8 (89.6-93.9) | 89.9 (89.2-90.7) | 48.0 (45.2-50.9) | 99.600 |
| GBM + CNN ensemble | >= 50% of windows flagged | PTB-XL val (frozen) | 0.500 | 79.6 (76.3-82.8) | 97.7 (97.3-98.1) | 77.7 (74.1-80.7) | 23.000 |
| GBM + CNN ensemble | >= 50% of windows flagged | CinC tuning slice | 0.000 | 100.0 (100.0-100.0) | 0.0 (0.0-0.0) | 9.2 (8.5-9.9) | 990.000 |

Across 100 random tuning/held-out splits (median, 2.5-97.5th percentile):

| Model | Rule | sensitivity | specificity | ppv |
|---|---|---|---|---|
| 1D CNN | Most suspicious window | 89.9 (84.3-94.3) | 83.4 (78.3-87.3) | 35.4 (30.6-40.1) |
| 1D CNN | Mean of windows | 89.4 (83.2-94.3) | 85.2 (81.8-88.7) | 37.9 (34.4-42.7) |
| 1D CNN | >= 50% of windows flagged | 90.4 (85.0-100.0) | 82.9 (0.0-88.8) | 34.9 (9.2-43.5) |
| 1D CNN | Mean of top 2 windows | 89.8 (84.7-94.4) | 84.5 (80.1-88.3) | 37.0 (32.5-42.4) |
| GBM + CNN ensemble | Most suspicious window | 89.2 (83.8-94.6) | 91.7 (86.7-95.5) | 52.3 (41.9-65.2) |
| GBM + CNN ensemble | Mean of windows | 89.7 (82.7-94.0) | 93.1 (90.2-96.5) | 56.8 (49.4-70.4) |
| GBM + CNN ensemble | >= 50% of windows flagged | 100.0 (85.8-100.0) | 0.0 (0.0-94.0) | 9.2 (9.2-59.0) |
| GBM + CNN ensemble | Mean of top 2 windows | 89.5 (83.0-94.1) | 93.5 (89.3-96.3) | 58.3 (47.2-69.4) |
| Gradient boosting | Most suspicious window | 89.5 (83.3-94.4) | 85.1 (77.8-93.0) | 37.8 (30.1-54.8) |
| Gradient boosting | Mean of windows | 89.4 (83.4-94.3) | 90.4 (82.8-94.1) | 48.5 (35.7-58.9) |
| Gradient boosting | >= 50% of windows flagged | 90.0 (88.9-100.0) | 83.5 (0.0-84.1) | 35.5 (9.2-36.4) |
| Gradient boosting | Mean of top 2 windows | 89.3 (82.6-94.6) | 89.8 (80.3-93.9) | 47.1 (32.8-58.0) |
| Logistic regression | Most suspicious window | 89.6 (83.2-94.6) | 77.2 (71.6-84.7) | 28.5 (25.2-35.4) |
| Logistic regression | Mean of windows | 89.6 (83.9-94.6) | 88.4 (82.0-92.8) | 44.0 (34.7-54.2) |
| Logistic regression | >= 50% of windows flagged | 90.0 (88.5-100.0) | 77.7 (0.0-78.5) | 28.9 (9.2-29.6) |
| Logistic regression | Mean of top 2 windows | 89.5 (83.2-94.7) | 87.0 (79.9-90.6) | 40.9 (32.3-47.3) |
| RR-irregularity rule | Most suspicious window | 89.6 (83.8-93.5) | 61.7 (59.9-65.1) | 19.2 (18.9-19.6) |
| RR-irregularity rule | Mean of windows | 89.8 (84.0-93.5) | 81.1 (78.6-84.4) | 32.5 (30.7-35.3) |
| RR-irregularity rule | >= 50% of windows flagged | 91.6 (90.7-97.5) | 80.0 (56.0-80.4) | 31.7 (18.3-32.1) |
| RR-irregularity rule | Mean of top 2 windows | 90.0 (84.0-94.0) | 76.5 (71.6-79.1) | 28.1 (25.1-28.9) |

How small can the local calibration sample be? Mean of windows; median (2.5-97.5th percentile) over 100 splits per sample size:

| Model | Tuning sample | Sens % | Spec % |
|---|---|---|---|
| 1D CNN | 2.5% (206 recordings, 19 AF) | 92.1 (77.0-98.9) | 82.8 (50.1-91.7) |
| 1D CNN | 5.0% (412 recordings, 38 AF) | 91.1 (79.3-97.6) | 83.6 (69.1-90.9) |
| 1D CNN | 10.0% (824 recordings, 76 AF) | 89.4 (82.5-95.2) | 85.0 (79.4-89.3) |
| 1D CNN | 20.0% (1649 recordings, 151 AF) | 89.4 (83.2-94.3) | 85.2 (81.8-88.7) |
| 1D CNN | 30.0% (2474 recordings, 227 AF) | 90.1 (84.3-93.8) | 84.8 (82.1-87.3) |
| GBM + CNN ensemble | 2.5% (206 recordings, 19 AF) | 91.9 (74.9-99.0) | 91.6 (57.5-98.8) |
| GBM + CNN ensemble | 5.0% (412 recordings, 38 AF) | 90.9 (79.8-98.0) | 92.4 (76.8-98.0) |
| GBM + CNN ensemble | 10.0% (824 recordings, 76 AF) | 90.2 (83.2-95.8) | 93.0 (84.9-96.7) |
| GBM + CNN ensemble | 20.0% (1649 recordings, 151 AF) | 89.7 (82.7-94.0) | 93.1 (90.2-96.5) |
| GBM + CNN ensemble | 30.0% (2474 recordings, 227 AF) | 90.1 (84.4-94.2) | 93.0 (90.3-95.5) |
| Gradient boosting | 2.5% (206 recordings, 19 AF) | 91.6 (75.8-98.7) | 87.5 (60.7-97.6) |
| Gradient boosting | 5.0% (412 recordings, 38 AF) | 90.3 (79.4-97.0) | 89.4 (71.7-96.9) |
| Gradient boosting | 10.0% (824 recordings, 76 AF) | 89.7 (81.8-96.5) | 89.9 (74.5-95.8) |
| Gradient boosting | 20.0% (1649 recordings, 151 AF) | 89.4 (83.4-94.3) | 90.4 (82.8-94.1) |
| Gradient boosting | 30.0% (2474 recordings, 227 AF) | 90.2 (84.3-94.6) | 89.4 (82.9-93.2) |
| Logistic regression | 2.5% (206 recordings, 19 AF) | 91.3 (72.8-99.1) | 86.8 (51.9-96.3) |
| Logistic regression | 5.0% (412 recordings, 38 AF) | 90.6 (80.8-97.8) | 87.5 (63.5-94.1) |
| Logistic regression | 10.0% (824 recordings, 76 AF) | 90.4 (82.7-96.3) | 87.7 (73.2-93.1) |
| Logistic regression | 20.0% (1649 recordings, 151 AF) | 89.6 (83.9-94.6) | 88.4 (82.0-92.8) |
| Logistic regression | 30.0% (2474 recordings, 227 AF) | 90.0 (84.5-94.5) | 88.1 (83.2-92.4) |
| RR-irregularity rule | 2.5% (206 recordings, 19 AF) | 91.5 (72.1-98.7) | 79.9 (49.4-89.5) |
| RR-irregularity rule | 5.0% (412 recordings, 38 AF) | 90.4 (78.9-97.4) | 80.8 (61.3-86.7) |
| RR-irregularity rule | 10.0% (824 recordings, 76 AF) | 89.8 (82.0-95.0) | 81.1 (73.7-85.3) |
| RR-irregularity rule | 20.0% (1649 recordings, 151 AF) | 89.8 (84.0-93.5) | 81.1 (78.6-84.4) |
| RR-irregularity rule | 30.0% (2474 recordings, 227 AF) | 90.5 (85.5-93.6) | 80.6 (78.8-83.0) |

### Missed AF recordings (frozen threshold, mean of windows)

| Model | factor | level | n_af | referred | Sens % |
|---|---|---|---|---|---|
| RR-irregularity rule | Recording length | <30 s | 110 | 101 | 91.8 (85.2-95.6) |
| RR-irregularity rule | Recording length | 30 s | 505 | 461 | 91.3 (88.5-93.4) |
| RR-irregularity rule | Recording length | >30 s | 143 | 139 | 97.2 (93.0-98.9) |
| RR-irregularity rule | Mean heart rate | <80 bpm | 320 | 290 | 90.6 (86.9-93.4) |
| RR-irregularity rule | Mean heart rate | 80-109 bpm | 271 | 262 | 96.7 (93.8-98.2) |
| RR-irregularity rule | Mean heart rate | >=110 bpm | 160 | 149 | 93.1 (88.1-96.1) |
| RR-irregularity rule | Signal quality (kurtosis tertile) | lowest (noisier) | 253 | 240 | 94.9 (91.4-97.0) |
| RR-irregularity rule | Signal quality (kurtosis tertile) | middle | 252 | 234 | 92.9 (89.0-95.4) |
| RR-irregularity rule | Signal quality (kurtosis tertile) | highest (cleaner) | 253 | 227 | 89.7 (85.4-92.9) |
| RR-irregularity rule | R-peak detection | all windows OK | 698 | 665 | 95.3 (93.4-96.6) |
| RR-irregularity rule | R-peak detection | failed in >= 1 window | 60 | 36 | 60.0 (47.4-71.4) |
| Logistic regression | Recording length | <30 s | 110 | 95 | 86.4 (78.7-91.6) |
| Logistic regression | Recording length | 30 s | 505 | 386 | 76.4 (72.5-79.9) |
| Logistic regression | Recording length | >30 s | 143 | 104 | 72.7 (64.9-79.4) |
| Logistic regression | Mean heart rate | <80 bpm | 320 | 207 | 64.7 (59.3-69.7) |
| Logistic regression | Mean heart rate | 80-109 bpm | 271 | 233 | 86.0 (81.3-89.6) |
| Logistic regression | Mean heart rate | >=110 bpm | 160 | 144 | 90.0 (84.4-93.8) |
| Logistic regression | Signal quality (kurtosis tertile) | lowest (noisier) | 253 | 211 | 83.4 (78.3-87.5) |
| Logistic regression | Signal quality (kurtosis tertile) | middle | 252 | 198 | 78.6 (73.1-83.2) |
| Logistic regression | Signal quality (kurtosis tertile) | highest (cleaner) | 253 | 176 | 69.6 (63.6-74.9) |
| Logistic regression | R-peak detection | all windows OK | 698 | 550 | 78.8 (75.6-81.7) |
| Logistic regression | R-peak detection | failed in >= 1 window | 60 | 35 | 58.3 (45.7-69.9) |
| Gradient boosting | Recording length | <30 s | 110 | 93 | 84.5 (76.6-90.1) |
| Gradient boosting | Recording length | 30 s | 505 | 379 | 75.0 (71.1-78.6) |
| Gradient boosting | Recording length | >30 s | 143 | 113 | 79.0 (71.6-84.9) |
| Gradient boosting | Mean heart rate | <80 bpm | 320 | 210 | 65.6 (60.3-70.6) |
| Gradient boosting | Mean heart rate | 80-109 bpm | 271 | 224 | 82.7 (77.7-86.7) |
| Gradient boosting | Mean heart rate | >=110 bpm | 160 | 147 | 91.9 (86.6-95.2) |
| Gradient boosting | Signal quality (kurtosis tertile) | lowest (noisier) | 253 | 203 | 80.2 (74.9-84.7) |
| Gradient boosting | Signal quality (kurtosis tertile) | middle | 252 | 205 | 81.3 (76.1-85.7) |
| Gradient boosting | Signal quality (kurtosis tertile) | highest (cleaner) | 253 | 177 | 70.0 (64.0-75.3) |
| Gradient boosting | R-peak detection | all windows OK | 698 | 542 | 77.7 (74.4-80.6) |
| Gradient boosting | R-peak detection | failed in >= 1 window | 60 | 43 | 71.7 (59.2-81.5) |
| 1D CNN | Recording length | <30 s | 110 | 91 | 82.7 (74.6-88.7) |
| 1D CNN | Recording length | 30 s | 505 | 410 | 81.2 (77.5-84.4) |
| 1D CNN | Recording length | >30 s | 143 | 106 | 74.1 (66.4-80.6) |
| 1D CNN | Mean heart rate | <80 bpm | 320 | 226 | 70.6 (65.4-75.3) |
| 1D CNN | Mean heart rate | 80-109 bpm | 271 | 227 | 83.8 (78.9-87.7) |
| 1D CNN | Mean heart rate | >=110 bpm | 160 | 148 | 92.5 (87.3-95.7) |
| 1D CNN | Signal quality (kurtosis tertile) | lowest (noisier) | 253 | 202 | 79.8 (74.5-84.3) |
| 1D CNN | Signal quality (kurtosis tertile) | middle | 252 | 209 | 82.9 (77.8-87.1) |
| 1D CNN | Signal quality (kurtosis tertile) | highest (cleaner) | 253 | 196 | 77.5 (71.9-82.2) |
| 1D CNN | R-peak detection | all windows OK | 698 | 571 | 81.8 (78.8-84.5) |
| 1D CNN | R-peak detection | failed in >= 1 window | 60 | 36 | 60.0 (47.4-71.4) |
| GBM + CNN ensemble | Recording length | <30 s | 110 | 91 | 82.7 (74.6-88.7) |
| GBM + CNN ensemble | Recording length | 30 s | 505 | 371 | 73.5 (69.4-77.1) |
| GBM + CNN ensemble | Recording length | >30 s | 143 | 110 | 76.9 (69.4-83.1) |
| GBM + CNN ensemble | Mean heart rate | <80 bpm | 320 | 198 | 61.9 (56.4-67.0) |
| GBM + CNN ensemble | Mean heart rate | 80-109 bpm | 271 | 221 | 81.5 (76.5-85.7) |
| GBM + CNN ensemble | Mean heart rate | >=110 bpm | 160 | 149 | 93.1 (88.1-96.1) |
| GBM + CNN ensemble | Signal quality (kurtosis tertile) | lowest (noisier) | 253 | 199 | 78.7 (73.2-83.3) |
| GBM + CNN ensemble | Signal quality (kurtosis tertile) | middle | 252 | 201 | 79.8 (74.4-84.3) |
| GBM + CNN ensemble | Signal quality (kurtosis tertile) | highest (cleaner) | 253 | 172 | 68.0 (62.0-73.4) |
| GBM + CNN ensemble | R-peak detection | all windows OK | 698 | 534 | 76.5 (73.2-79.5) |
| GBM + CNN ensemble | R-peak detection | failed in >= 1 window | 60 | 38 | 63.3 (50.7-74.4) |

Gradient boosting, missed vs referred AF recordings (recording means of window features):

| feature | missed AF (median) | referred AF (median) |
|---|---|---|
| Mean heart rate | 72.602 | 88.975 |
| Beats in window | 11.667 | 14.333 |
| RR RMSSD / mean RR | 0.256 | 0.299 |
| RR coefficient of variation | 0.180 | 0.216 |
| P-wave consistency | 0.524 | 0.280 |
| Power in 4-9 Hz (f-wave band) | 0.309 | 0.311 |
| Signal kurtosis | 9.580 | 7.418 |

60.1% of missed AF recordings have at least one window above the threshold.

## Top features (gradient boosting, permutation importance)

| feature | importance_mean | importance_std |
|---|---|---|
| p_wave_consistency | 0.2114 | 0.0184 |
| rr_range_norm | 0.0582 | 0.0204 |
| rr_shannon_entropy | 0.0370 | 0.0195 |
| rr_madsd_norm | 0.0294 | 0.0163 |
| hr_mean | 0.0178 | 0.0012 |
| rr_cv | 0.0155 | 0.0157 |
| rr_rmssd_norm | 0.0072 | 0.0134 |
| rr_mean | 0.0049 | 0.0005 |
| n_beats | 0.0043 | 0.0004 |
| qrs_amp_cv | 0.0037 | 0.0062 |

## Tuning

```
{
  "logreg": {
    "C": 0.1,
    "val_ap": 0.807
  },
  "gbm": {
    "learning_rate": 0.03,
    "max_depth": null,
    "l2_regularization": 0.0,
    "val_ap": 0.8921
  },
  "cnn": {
    "epochs_run": 25,
    "best_val_ap": 0.7965
  },
  "ens": {
    "members": "gbm + cnn",
    "weights": "0.5 / 0.5"
  }
}
{
  "rr_rule": 0.4619,
  "logreg": 0.82,
  "gbm": 0.6753,
  "cnn": 0.8901,
  "ens": 0.8013
}
```
