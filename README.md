# Bubble Tiny Object Detection Review

本仓库整理了气泡检测与小目标检测相关的 **文献笔记、综述、表格与演示材料**，目标是为后续科研复现与改进提供系统的文献基础。

---

## 📂 仓库结构

- `notes/`  
  - `cnn_notes.md` — 经典 CNN 系检测方法笔记（R-CNN, YOLO, FPN, SSD, etc.）  
  - `swin_notes.md` — Swin Transformer 与其在小目标检测中的应用  
  - `transformer_notes.md` — Transformer 系检测方法（DETR, Deformable DETR, DINO, RF-DETR 等）  
- `ppt/` — 项目相关的汇报与展示材料  
- `literature_table.xlsx` — 系统化文献表格（含分类、发表单位、年份等元数据）  
- `README.md` — 本说明文档  

---

## 🔑 研究任务背景

**任务目标**  
输入气泡视频 → 输出五个关键量：  

- 生成坐标 / 时间  
- 脱离坐标 / 时间  
- 脱离大小（体积或面积）  

**技术路线**  
- **检测（Detection）**：识别气泡候选框及置信度  
- **跟踪（Tracking）**：为同一气泡分配 ID，保持轨迹连续  
- **事件判定**：定义生成与脱离时刻  
- **参数计算**：提取气泡位置、体积及生命周期统计  

---

## 📑 文献分类与简表

| 年份 | 文献 | 单位/作者 | 简要概述 | 权威程度 |
|------|------|-----------|-----------|-----------|
| 2023-2024 | W, Miwa S, Tsujimura R, et al. *Bubble feature extraction in subcooled flow boiling using AI-based object detection and tracking techniques* | SSRN | 提出基于 AI 检测+跟踪的气泡特征提取流程，涵盖生成与脱离事件 | 预印本 (SSRN) |
| 2025 | Wang H, Wu X, Zhu H, et al. *Small object detection in aerial images: A survey* | Artificial Intelligence Review | 系统综述小目标检测挑战（尺寸小、样本不平衡、尺度多样等）及方法分类 | 综述 / 高影响期刊 |
| 2024 | Camacho J, Alcaraz-Calero J M, García M T, et al. *Bubble Detection in Multiphase Flows Through Computer Vision and Deep Learning* | Mathematics | 提出 YOLOv9 框架下的气泡检测方案，用于多相流参数建模 | SCI 期刊 (MDPI) |
| 2023 | Liu Z, Yu Y, Zhou X, et al. *Bubble detection, segmentation, and shape reconstruction* | Chemical Engineering Journal | 高气含率场景下，提出基于 Mask R-CNN 的分割检测方案 | 顶级工程期刊 (Elsevier) |
| 2024 | Homan T A M, Deen N G. *Deep Learning Bubble Segmentation on a Shoestring* | Ind. & Eng. Chem. Res. | 提出轻量级 BubbleFinder，用于低成本分割气泡 | 化工期刊 (ACS) |
| 2024 | Feng Qihan, et al. *Deep learning-based small object detection: A survey* | Image and Vision Computing | 聚焦小目标检测综述，提出增强输入分辨率等方法 | 综述 / Elsevier |
| 2025 | Wang K, Li L, Zhang Y, et al. *SEMA-YOLO* | Remote Sensing | 提出轻量级小目标检测框架 SEMA-YOLO，提升遥感检测精度 | SCI 期刊 (MDPI) |
| 2020 | Zhu X, Su W, Lu L, et al. *Deformable DETR* | ArXiv → CVPR track | 提出可变形 DETR，改善收敛速度和小目标检测效果 | 顶会 CVPR / 开源 |
| 2022 | Zhang H, Fang C, Wang W, et al. *DINO* | ArXiv | 提出 DINO，改进 DETR 的去噪 anchor 机制 | 开源 / 顶会论文 |
| 2025 | Syaifudin A, Latif G, Alshamrani S S, et al. *RF-DETR vs YOLOv12* | ArXiv | 对比 CNN 与 Transformer 检测器在水果检测中的表现 | 预印本 / 开源 |
| 2021 | Zhang Y, Sun P, Jiang Y, et al. *ByteTrack* | ArXiv | 提出多目标跟踪方法，结合高低分框匹配，减少遮挡断轨 | ArXiv → CVPR 实用算法 |
| 2021 | Liu Z, Lin Y, Cao Y, et al. *Swin Transformer* | ArXiv → ICCV | 提出 Swin Transformer，适合高分辨率视觉任务 | 顶会 ICCV / 高被引 |
| 2024 | Li J, Lu C, Luo Q, et al. *Small object detection with Swin Transformer for tea buds* | PLOS ONE | 在 YOLOv8 中引入 Swin Transformer 提升小目标检测 | SCI 期刊 / 应用型 |

---

## ⚖️ 权威程度说明

- **顶会论文 (CVPR / ICCV / NeurIPS 等)** → 高权威，方法创新性强  
- **高影响期刊 (Elsevier / Springer / IEEE / ACS 等)** → 权威度高，工程与理论兼顾  
- **综述论文** → 方法分类与趋势总结，研究指引  
- **预印本 (ArXiv / SSRN)** → 前沿性强，但尚未经过正式审稿  
- **应用型论文 (MDPI / PLOS ONE 等)** → 工程实现为主，权威度次之  

---

## 🚀 下一步工作

- 整理 **分割方法**（Mask R-CNN, YOLOv8-Seg, Mask2Former, SAM2）与传统 CV 基线对比  
- 补充 **跟踪算法**（BoT-SORT / DeepSORT / ByteTrack）实验复现  
- 完成 **literature_table.xlsx** 的详细填充  
- 在 `notes/` 中逐篇扩展 **方法解析** 与 **改进思路**  
