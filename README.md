# YOLOv8-eRFD-AP: Domain Generalization for UAV-Based Insulator Inspection Under Adverse Weather

**An enhanced YOLOv8-based object detection model for robust power line insulator anomaly detection and UAV inspection under challenging weather conditions, including rain, fog, and snow.**

<p align="center">
  <a href="https://doi.org/10.1109/ACCESS.2025.3593201">
    <img src="https://img.shields.io/badge/Paper-IEEE%20Access%202025-blue" alt="IEEE Access Paper">
  </a>
  <img src="https://img.shields.io/badge/Framework-YOLOv8-orange" alt="YOLOv8">
  <img src="https://img.shields.io/badge/Task-Object%20Detection-green" alt="Object Detection">
  <img src="https://img.shields.io/badge/Research-Domain%20Generalization-purple" alt="Domain Generalization">
  <img src="https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey" alt="UAV Inspection">
  <img src="https://img.shields.io/badge/License-AGPL--3.0-red" alt="License">
</p>

---

## 1. Overview

Automated power line inspection using Unmanned Aerial Vehicles (UAVs) and deep learning has become an important research direction for electrical infrastructure monitoring.

However, object detection models trained under favorable weather conditions often experience performance degradation when deployed in challenging environments, such as rain, fog, and snow. This domain shift remains a significant challenge for reliable UAV-based insulator inspection.

**YOLOv8-eRFD-AP** addresses this problem through an enhanced YOLOv8 architecture designed to improve domain generalization and insulator anomaly detection under adverse meteorological conditions.

The proposed model introduces an enhanced version of the Robust Feature Downsampling (RFD) mechanism, incorporating:

- **Robust Feature Downsampling (RFD):** Improved feature extraction and spatial information preservation.
- **Convolutional Block Attention Module (CBAM):** Enhanced feature discrimination through attention mechanisms.
- **Normalization Perturbation (NP):** Improved robustness and generalization across different weather domains.

The model is trained using clear-weather images and evaluated under different meteorological conditions to assess its ability to generalize to unseen or challenging environments.

## 2. Key Contributions

- An enhanced YOLOv8 architecture for robust insulator detection in UAV imagery.
- A domain generalization approach targeting adverse weather conditions.
- Integration of RFD, CBAM, and Normalization Perturbation to improve feature representation and robustness.
- Evaluation across clear, rainy, foggy, and snowy conditions.
- Comparison with recent object detection architectures, including YOLOv11, YOLOv12, and RT-DETR.
- Real-time inference performance suitable for UAV-based electrical infrastructure inspection.

## 3. Experimental Results

YOLOv8-eRFD-AP demonstrates improved detection performance under both favorable and adverse weather conditions.

### Detection performance

| Weather condition | mAP@0.5 | Improvement over previous best model |
|---|---:|---:|
| Clear weather | 92.0% | +2.7% |
| Rain | 85.2% | +10.3% |
| Snow | 73.1% | +13.3% |

The evaluation also considers foggy conditions.

### Computational efficiency

| Metric | Result |
|---|---:|
| Inference time | 12.5 ms/image |
| Inference speed | ~80 FPS |
| Hardware | NVIDIA Tesla T4 GPU |

The proposed model outperforms the compared YOLO-based detectors and RT-DETR in the reported experiments while maintaining real-time inference capability.

## 4. Model Architecture

The following figure illustrates the proposed YOLOv8-eRFD-AP architecture and its main components.

<p align="center">
  <img src="https://github.com/user-attachments/assets/904988cf-8333-4fb9-8e92-b4dc468cfa87" alt="YOLOv8-eRFD-AP enhanced YOLOv8 architecture for domain generalization and adverse weather insulator detection" width="90%">
</p>

## 5. Dataset: Insulator Detection Under Adverse Weather

The experiments use the **IDID_Weather dataset**, designed to evaluate insulator detection under different meteorological conditions.

The dataset includes images representing:

- Clear weather.
- Rain.
- Fog.
- Snow.

The training and evaluation protocol investigates the generalization capability of models trained under clear-weather conditions and tested across challenging weather environments.

**Dataset repository:**

[IDID_Weather – Weather-Affected Power Line Insulator Dataset](https://github.com/phd-benel/weather_powerline_insulator)

This dataset can support further research on:

- Weather-robust object detection.
- Domain generalization and domain adaptation.
- Insulator defect and anomaly detection.
- UAV-based power line inspection.
- Computer vision under adverse environmental conditions.

## 6. Experimental Configuration and Reproducibility

Experimental configurations and training runs are available through the ClearML MLOps platform.

**[View ClearML Experiments and Compare Results](https://app.clear.ml/projects/3e329ae202b44751b59e719885763bef/compare-experiments;ids=01c45d6172d94914861e5b7e22109b91,fa243612b16542a283cc981d8e51959f,937da49598ce4913b11a404ee7db48a4,4d7d8915247e4cbfa80ee5c8df7eb946,1abdcb6b50734da9be7263a4a4865b57,6ae6d3368dc048b49faf4237da6689e4,e3d71319f244482b97073575797c34e2,a94b5129ffa944128e4c6dbde4ac7b95,e732ec649d6941038357fb428011356a,a5cdd1782be14d02a75d8e86c09526b9/scalars/graph)**

### Google Colab

You can access the provided notebook to run the implementation and reproduce the experiments:

**[Open YOLOv8-eRFD-AP Google Colab Notebook](https://colab.research.google.com/drive/1G1WKXi3xQO2uzXxrXsWym00fVp2FBit4?usp=sharing)**

## 7. Qualitative Results and Visualization

The following visualizations illustrate the detection behavior of YOLOv8-eRFD-AP under different environmental conditions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/38d24f20-ac46-4ae3-b163-c5941a5d71e9" alt="YOLOv8-eRFD-AP insulator detection visualization under challenging weather conditions" width="85%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/053c01b5-4411-4ad7-baa1-e1cc1f1ea527" alt="YOLOv8-eRFD-AP qualitative object detection results for UAV power line inspection" width="85%">
</p>

## 8. Publication and Citation

If you use YOLOv8-eRFD-AP in your research, please cite the following IEEE Access publication:

Benelmostafa, B.-E., Aitelhaj, R., & Medromi, H. (2025). YOLOv8-eRFD-AP: A Novel Domain Generalization Model for UAV-Based Insulator Inspection Under Adverse Weather Conditions. *IEEE Access*, **13**, 135336–135358.

**DOI:** https://doi.org/10.1109/ACCESS.2025.3593201

### BibTeX

```bibtex
@ARTICLE{11097281,
  author  = {Benelmostafa, Badr-Eddine and Aitelhaj, Rita and Medromi, Hicham},
  journal = {IEEE Access},
  title   = {{YOLOv8-eRFD-AP}: A Novel Domain Generalization Model for {UAV}-Based Insulator Inspection Under Adverse Weather Conditions},
  year    = {2025},
  volume  = {13},
  pages   = {135336--135358},
  doi     = {10.1109/ACCESS.2025.3593201}
}
```

## 9. Acknowledgments

We acknowledge the **Ultralytics YOLO community** for providing the YOLOv8 framework and development resources that supported this research.

We also thank the researchers and contributors who made publicly available insulator datasets possible, enabling further research into automated power line inspection and robust computer vision.

## 10. License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

## 11. Contact

For questions, technical discussions, or research collaboration, please open an issue in this repository.

---

## 项目简介

### YOLOv8-eRFD-AP：面向复杂天气环境的无人机输电线路绝缘子智能检测与缺陷识别

**YOLOv8-eRFD-AP** 是一种基于改进 YOLOv8 的深度学习目标检测模型，主要用于无人机（UAV）输电线路巡检、电力绝缘子检测及复杂天气条件下的缺陷识别。

针对传统目标检测模型在雨天、雾天和雪天等复杂气象环境下检测性能下降、跨域泛化能力不足的问题，本研究提出一种增强型 YOLOv8 模型，通过结合鲁棒特征下采样（RFD）、卷积块注意力模块（CBAM）和归一化扰动（Normalization Perturbation, NP），提高模型的特征提取能力、检测精度及环境适应性。

该研究重点关注**领域泛化（Domain Generalization）**，通过在晴朗天气图像上训练，并在不同复杂天气条件下进行测试，评估模型在真实无人机电力巡检场景中的泛化性能。

### 主要研究方向

- 人工智能与深度学习（Artificial Intelligence & Deep Learning）
- 计算机视觉与目标检测（Computer Vision & Object Detection）
- YOLOv8 改进算法与目标检测模型优化（Improved YOLOv8）
- 无人机输电线路巡检（无人机电力巡检）
- 电力绝缘子检测与缺陷识别（Insulator Detection & Defect Recognition）
- 复杂天气目标检测（Adverse Weather Object Detection）
- 领域泛化与跨域检测（Domain Generalization & Cross-Domain Detection）
- 雨、雾、雪等恶劣气象条件下的鲁棒视觉识别

### 论文与项目资源

- **IEEE Access 论文：** https://doi.org/10.1109/ACCESS.2025.3593201
- **IDID_Weather 数据集：** https://github.com/phd-benel/weather_powerline_insulator
- **Google Colab：** [在线实验与模型复现](https://colab.research.google.com/drive/1G1WKXi3xQO2uzXxrXsWym00fVp2FBit4?usp=sharing)

欢迎从事人工智能、计算机视觉、无人机技术、电力系统及智能电网研究的科研人员使用本项目开展相关研究。
