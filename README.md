# Development of an AI-Driven Optical Sensor for Detection of Microplastics

> **Status:** Technical Manuscript (Unpublished — Smart India Hackathon 2025 Prelims Winner, 500+ Teams)  
> **Team / Affiliation:** Diamond Qutrits · JECRC University, Jaipur  
> **Live Portfolio Mirror:** [mananbidawatka.xyz/papers/microplastic-optical-sensor-manuscript.pdf](https://mananbidawatka.xyz/papers/microplastic-optical-sensor-manuscript.pdf)

[![Download Technical Manuscript PDF](https://img.shields.io/badge/Read_Manuscript-PDF_(7_Pages)-000000?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./Microplastic_Optical_Sensor_Manuscript.pdf)
[![GitHub Blob](https://img.shields.io/badge/GitHub-View_PDF-181717?style=for-the-badge&logo=github)](https://github.com/mananbd07/microplastic-detection-research/blob/main/Microplastic_Optical_Sensor_Manuscript.pdf)

---

## Direct Access
- **[View / Download `Microplastic_Optical_Sensor_Manuscript.pdf`](./Microplastic_Optical_Sensor_Manuscript.pdf)**
- **Source & Implementation Repositories:** [`mananbd07/Microplastic-System`](https://github.com/mananbd07/Microplastic-System) · [`mananbd07/microplastic-detection-demo`](https://github.com/mananbd07/microplastic-detection-demo)

---

## Problem Statement
Conventional laboratory microplastic identification techniques—such as Fourier Transform Infrared (FTIR) and Raman spectroscopy—provide high chemical specificity but are costly, immobile, require skilled operation, and demand lengthy sample preparation. Consequently, continuous, real-time, field-level monitoring across rivers, lakes, wastewater outlets, and drinking water sources remains severely constrained, especially in resource-limited regions.

---

## Dual-Stage Architecture & Methodology

This work presents a portable, low-cost AI-driven optical and multi-spectral sensing architecture spanning two complementary hardware-software pipelines:

### 1. Multi-Spectral Edge-to-Cloud Pipeline (`SIH2` — Spectral Sensing)
- **Optical Hardware:** **AS7265x** 18-channel Visible + Near-Infrared (VIS-NIR, 410–940 nm) triad spectrometer integrated with an **ESP32 / Raspberry Pi** gateway, **MPU6050** IMU stability sensor, and **GPS** geotagging for autonomous floating surface scanning.
- **Spectral Classifier (`SpectroNet`):** A 5-layer **PyTorch** MLP (`18 -> 256 -> 512 -> 512 -> 128 -> 6` with `ReLU`, `BatchNorm1d`, and `Dropout(0.3)`) with `StandardScaler` preprocessing, trained to classify 6 aquatic targets (`Clean Water`, `Chlorophyll`, `PE`, `PP`, `PET`, `PS`) over an 18-band spectral vector and stream real-time predictions via Flask + SocketIO.

### 2. Microscopy & Hybrid Quantum-Classical Pipeline (`SIH1` — Optical Imaging)
- **Optical Capture & Fluidics:** Controlled illumination and USB microscope capture paired with Arduino/relay pump actuation into a quartz cuvette.
- **Computer Vision Preprocessing (`OpenCV`):** `fastNlMeansDenoising`, CLAHE contrast enhancement, adaptive thresholding, morphological filtering, and contour bounding-box extraction for particle segmentation (`64×64` candidate crops).
- **Hybrid Quantum-Classical Classifier (H-QNN):** ImageNet-pretrained **`EfficientNetV2B0`** feature extractor (top 20 layers fine-tuned, compressed to 4 `float64` features) coupled with a **4-qubit, 3-layer PennyLane Variational Quantum Circuit** (`AngleEmbedding` + `StronglyEntanglingLayers`, `PauliZ(0)` expectation) in TensorFlow/Keras.

---

## Empirical Validation & Limitations
- **AS7265x 27-Chemical Spectral Study:** Empirical 18-channel baseline verification was conducted across **27 chemical and reference solutions** (6 spatial positions each, compared against literature absorption bands including `CuSO4` red/NIR absorption, `KMnO4` ~525–530 nm peak, `K2Cr2O7` ~435 nm blue dip, and colorless salt flat baselines), surfacing practical constraints around detector saturation, turbidity scattering (starch, sodium alginate), and UV-band limits (<400 nm).
- **Evaluation Transparency:** The manuscript is an unpublished technical report describing the portable sensor design and qualitative proof-of-concept observations; standardized real-world F1/AUC benchmarks across diverse environmental turbidity regimes remain ongoing future work.
