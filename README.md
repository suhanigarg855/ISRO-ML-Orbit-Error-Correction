# Machine Learning-Based Correction of Orbital Prediction Errors Using Historical TLE Data

**Research Internship — Space Applications Centre (ISRO)**  
**Duration:** Jan 2025 – Jun 2025  
**Domain:** Orbit Determination • Satellite Navigation • Machine Learning

---

## 📄 Project Report

The complete technical report describing the methodology, dataset preparation, model design, and evaluation is available here:

👉 [**Download Project Report (PDF)**](./Suhani_ISRO_Report.pdf)

---

## 🔎 Project Overview

This project presents a **hybrid SGP4 + Machine Learning framework** for improving long-term orbital prediction accuracy using historical TLE (Two-Line Element) data.

A **feedforward autoencoder** is first used to compress 31-day SGP4 residual waveforms into a low-dimensional latent representation. A **Random Forest regressor** then predicts the future latent vector, which is decoded back into a predicted error waveform and applied as a correction to the SGP4 baseline.

The pipeline enables time-dependent error learning on top of a physics-based model, bridging analytical propagation with ML-based residual compensation.

---

## 🏗️ High-Level Framework

| Hybrid Pipeline |
|-----------------|
| ![](./Figures/pipeline_diagram.png) |

The full step-by-step execution logic (without revealing code) is available in  
📄 `./Supplementary/pseudocode_pipeline.md`

---

## 📊 Key Results

| Autoencoder Reconstruction | Hybrid vs SGP4 |
|---------------------------|----------------|
| ![](./Figures/reconstructed_waveform.png) | ![](./Figures/sgp4_vs_hybrid.png) |

These illustrate:
- The autoencoder accurately preserves waveform structure
- The hybrid model reduces prediction error across multiple evaluation intervals

Additional dataset format details are in  
📄 `./Supplementary/data_schema.md`

---

## 🔧 Methods Used

| Stage | Technique |
|------|-----------|
| Orbit Propagation | SGP4 (python-sgp4) |
| Feature Compression | Autoencoder (Dense) |
| Temporal Forecasting | Random Forest Regression |
| Evaluation | Blockwise + Absolute Error Analysis |

---

## ✅ Why Code Is Not Included

This internship was conducted at the **Space Applications Centre, ISRO**, where the raw orbital data and implementation scripts fall under restricted internal use.

However, all methodology, architecture, and result evidence have been fully documented for academic and professional verification.

If needed, a sanitized demonstration using open-access TLE data can be provided privately.

---

## 📬 Contact / Verification

**Author:** Suhani  
**LinkedIn:** [linkedin.com/in/suhani-garg-1441a6228](https://www.linkedin.com/in/suhani-garg-1441a6228/) 
**Email:** [suhanigarg855@gmail.com](mailto:suhanigarg855@gmail.com)


Mentored at ISRO by **Ms. Leena Kohli Kapoor** and **Ms. Amod Aggarwal**.

---

## 📘 Citation Reference

Liu, H. et al. (2021). *Improved Orbital Propagator Integrated with SGP4 and Machine Learning.*  
IEEE Transactions on Aerospace and Electronic Systems.
[https://digitalcommons.usu.edu/cgi/viewcontent.cgi?article=5067&context=smallsat](https://digitalcommons.usu.edu/cgi/viewcontent.cgi?article=5067&context=smallsat)

---

## License

This repository contains documentation and evaluation figures only.  
No proprietary data or source code is included.

