# Physics-Informed Cross-Modal Synergy: Difference-Guided Dehazing and Hierarchical Reconstruction for Visibility Restoration

**Author:** Ju Cheng

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-Under%20Construction-orange.svg)

> 🚧 **Under Construction:** This repository is the official open-source project page for **"Physics-Informed Cross-Modal Synergy: Difference-Guided Dehazing and Hierarchical Reconstruction for Visibility Restoration"**. The source code, configuration files, and the **HVN-IHaze** dataset are currently being organized and will be released soon.

---

## 📖 Abstract

Benefiting from the complementary advantages of Visible (VIS) and Near-Infrared/Infrared (NIR/IR) modalities, cross-modal dehazing has garnered significant attention for visibility restoration. However, existing methods frequently encounter difficulties in complex environments—such as dense or non-uniform haze—often failing to strike an optimal balance between detail restoration and color naturalness. To address these challenges, we propose an effective cross-modal dehazing framework centered on **Image Differencing–Guided Dehazing (IDGD)** and **Hierarchical Frequency-Embedded Reconstruction (HFER)**. Specifically, we first employ a sharpness correction strategy to rectify the effective resolution disparities between different modalities. By combining this pre-processed data with image differencing and a novel **Haze Thickness Prior (HTP)**—derived from pure haze statistics and detailed physical analysis of atmospheric optics—the IDGD module accurately estimates the haze thickness for robust preliminary dehazing. Subsequently, the HFER module reconstructs the scene by extracting multi-scale frequency features for fine detail enhancement, while concurrently employing a **Differencing-Based Color Correction (DBCC)** strategy to hierarchically restore natural color representations in the HSI space. Systematic experiments on our constructed **High-Resolution Visible and Near-Infrared Inhomogeneous Haze (HVN-IHaze)** dataset and two public NIR-VIS and IR-VIS datasets demonstrate that the proposed method significantly outperforms state-of-the-art algorithms. Notably, results fully validate the effectiveness and stability of the IDGD module as a seamlessly integrable pre-processing stage for cross-modal fusion dehazing.

**Keywords:** Cross-modal image dehazing · Visible-infrared imaging · Image differencing · Hierarchical reconstruction · Image restoration

---

## ✨ Key Components

- **Sharpness Correction Strategy:** Rectifies effective resolution disparities across Visible (VIS) and Near-Infrared/Infrared (NIR/IR) modalities prior to cross-modal interaction.
- **Image Differencing–Guided Dehazing (IDGD):** Integrates cross-modal image differencing with a physics-informed **Haze Thickness Prior (HTP)** derived from pure haze statistics and atmospheric optics for accurate haze thickness estimation and plug-and-play preliminary dehazing.
- **Hierarchical Frequency-Embedded Reconstruction (HFER):** Extracts multi-scale frequency features for fine structural detail enhancement alongside **Differencing-Based Color Correction (DBCC)** in the HSI color space for natural color restoration.
- **HVN-IHaze Dataset:** A High-Resolution Visible and Near-Infrared Inhomogeneous Haze benchmark constructed for evaluating visibility restoration under complex, non-uniform haze conditions.

---

## 📋 Release Roadmap (To-Do)

- [x] Initialize GitHub repository
- [ ] Release **IDGD** pre-processing module & standalone demo
- [ ] Release full **IDGD + HFER** source code and inference/evaluation scripts
- [ ] Release pre-trained weights / configurations for NIR-VIS and IR-VIS benchmarks
- [ ] Release the **HVN-IHaze** dataset and download instructions
- [ ] Add paper link and final BibTeX citation

---

## 📝 Citation

If you find this work helpful for your research, please consider citing our paper (BibTeX will be updated upon official publication):

```bibtex
@article{cheng2026physics,
  title   = {Physics-Informed Cross-Modal Synergy: Difference-Guided Dehazing and Hierarchical Reconstruction for Visibility Restoration},
  author  = {Cheng, Ju},
  year    = {2026},
  note    = {Code and dataset to be released}
}
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
