# Pseudocode: End-to-End Hybrid SGP4–ML Pipeline

This document summarizes the complete execution sequence of the hybrid SGP4 + Machine Learning model in pseudocode form.  
It captures the logic of implementation without revealing confidential code or proprietary datasets.

---

## Step 1 — Load and Filter TLEs

load raw_tle_data
for each day:
extract all TLEs recorded on that day
compute |ndot| for each entry
select TLE with |ndot| <= threshold
if none available:
borrow a non-anomalous TLE from the next day
store filtered_tle_data

---

## Step 2 — Orbit Propagation via SGP4

for each filtered TLE:
propagate orbit using SGP4 for the next 31 days
sampling interval = 10 minutes
store predicted state vectors (x, y, z)

---

## Step 3 — Error Computation

for each timestamp in propagation:
obtain ground truth/reference position
compute component-wise error = predicted - reference
organize into daily waveform segments

---

## Step 4 — Reshaping & Scaling

reshape each (31-day waveform) into single row
(31 days × 1440 samples/day = 44640 values)
apply per-sample min-max scaling
save as reshaped_distance_error.csv

---

## Step 5 — Autoencoder Training

input_dim = 44640
latent_dim = 512

encoder: compress waveform → latent vector
decoder: reconstruct waveform from latent vector

train autoencoder until reconstruction loss converges

---

## Step 6 — Latent Vector Prediction (Random Forest)

encode all reshaped samples → latent_vectors

choose prediction strategy:
(a) lag-based: last 30 latent vectors → next latent
(b) block-based: past 4 vectors → next block

train Random Forest regressor on latent sequences
predict next latent vector

---

## Step 7 — Decoding & Orbit Correction

decode predicted latent → predicted error waveform
invert scaling → original magnitude
corrected_position = sgp4_prediction - predicted_error
export corrected trajectory

---

This pseudocode replicates the full pipeline behavior and validates the methodology,
without exposing restricted implementation details or dataset contents.


