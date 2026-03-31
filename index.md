# LoD2-Former

**LoD2-Former** is a multi-modal Transformer architecture for end-to-end 3D roof wireframe reconstruction from airborne LiDAR point clouds **and** aerial imagery.

Accurate 3D roof reconstruction is fundamental to urban analytics, digital twins, and Earth system modeling. However, relying solely on point clouds often leads to inaccuracies due to sparse or incomplete data. LoD2-Former addresses this by fusing geometric cues from height maps with rich visual information from aerial RGB images using a dual-backbone with bidirectional cross-modal attention.

---

## Dataset Overview

This repository provides two prepared multi-modal datasets used to evaluate LoD2-Former, supporting research in geometry-aware learning and urban reconstruction.

### Current Release

#### v1.0.0.0 — Multi-Modal Collections

* **Resolution:** 256 × 256 (Aligned Height Maps & RGB Imagery)
* **Sources:** Roof-Intuitive (Synthetic) and Tallinn Subset (Real-world airborne LiDAR)
* **Preprocessing:** Backgrounds cleaned using Depth Anything v2 + Segment Anything v2 (SAM v2)

**Content:**
High-resolution tiled aerial imagery featuring individual building rooftops, annotated according to Level of Detail 2 (LoD2) standards using precise polygon labels stored in NumPy (.npy) format. The dataset also includes corresponding 3D point cloud data in .xyz format, aligned modalities. Both background-free and original-background versions are provided in separate folders.
* **Roof-Intuitive :** 3,469 samples with near-complete point sampling (~10,000 points per building).
* **Tallinn Subset :** 2,840 samples representing city-scale sparse airborne LiDAR with real-world noise and gaps.


**Dataset:** [https://github.com/08Youssef08/LoD2-Former](https://github.com/08Youssef08/LoD2-Former)  
**Paper (ISPRS Congress 2026):** Link will be provided upon publication

---

## Community & Collaboration

LoD2-Former is not only a research project but also a collaborative platform.

Use GitHub Discussions to:
* Ask questions
* Share research insights
* Discuss methods and results

Use Issues to report data inconsistencies or annotation errors. We encourage community contributions to improve dataset coverage and model robustness.

---

## Contributors

**v1.0.0.0 — The Team**

* Youssef Abdelhedi, Daniel Panangian, Chaikal Amrullah, Houda Chaabouni-Chouayakh, Ksenia Bittner  
    [German Aerospace Center (DLR), Digital Research Center of Sfax, Higher School of Communication of Tunis]

---

## License

This dataset and code are released under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**. 

---

## Citation

Will be provided upon publication
