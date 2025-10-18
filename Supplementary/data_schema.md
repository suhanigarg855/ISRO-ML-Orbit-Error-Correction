# Data Schema (Non-Confidential Summary)

This document provides the structure of the datasets used in the hybrid SGP4–ML error correction workflow.  
Actual data is not shared due to confidentiality restrictions, but this schema describes the format required to reproduce the pipeline.

---

## 1. `reshaped_distance_error.csv` (Model Input for Autoencoder)

**Purpose:**  
Per-day reshaped error waveforms used as training input to the autoencoder.

**Structure:**
| Column Name | Description |
|-------------|-------------|
| `date` | Reference date of the error segment (YYYY-MM-DD) |
| `e0_000` ... `e0_1439` | Error samples for axis X (Day 0 → 1440 10-minute samples) |
| `e1_000` ... `e1_1439` | Error samples for axis Y (Day 1 → 1440 samples) |
| `e2_000` ... `e2_1439` | Error samples for axis Z (Day 2 → 1440 samples) |
| ... | ... |
| `e30_000` ... `e30_1439` | Day 30 (total: 31 × 1440 = 44640 waveform values per row) |

**Notes:**
- Each row = 1 full 31-day error window.
- Per-sample min-max scaling applied independently.
- Ground truth waveform for Day 31 is used as prediction target after decoding.

---

## 2. `tle_data_filtered.csv` (One TLE Per Day After Filtering)

**Purpose:**  
Filtered input TLEs used for propagation and aligned ground truth.

**Columns:**
| Column | Description |
|--------|-------------|
| `date` | Date of the selected TLE |
| `time` | Timestamp extracted from TLE |
| `line1` | First TLE line |
| `line2` | Second TLE line |
| `tle_tag` | Identifier (e.g., `tle_0`) |
| `line1_first` | First TLE originally recorded that day (before filtering) |
| `line2_first` | Second TLE originally recorded that day |
| `flag` | 0 = first TLE used, 1 = alternate from same day, 2 = borrowed from next day |

**Filtering Criteria:**
- TLEs with |ndot| > 0.00024387 considered anomalous.
- If none valid on a given day → next-day fallback is applied.

---

## 3. Predicted / Decoded Output Format

After Random Forest prediction of latent vector:
| Column | Description |
|--------|-------------|
| `decoded_000` ... `decoded_1439` | Predicted error waveform for next day (unscaled) |
| Final corrected position | `SGP4_prediction - decoded_error` |

---

This schema allows reproduction of the pipeline **structure** without disclosing real orbit data or code.
