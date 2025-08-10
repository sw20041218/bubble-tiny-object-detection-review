# Bubble Tiny Object Detection Review

> 文献调研仓库（小目标检测 / Tiny object detection）——聚焦化学反应**气泡**在视频中的检测、分割与跟踪，用于统计：
- `bubble_generated_coordinate`（气泡生成时坐标）
- `bubble_generated_time`（气泡出现时间）
- `bubble_separation_coordinate`（气泡脱离时坐标）
- `bubble_separation_time`（气泡脱离时间）
- `bubble_separation_size`（气泡脱离体积/体积代理）

更新时间：2025-08-10

---

## 🔭 调研目的（Objectives）
- 梳理 **tiny/small object** 检测的发展脉络（CNN / Swin / Transformer / ReID / 多目标跟踪）
- 对比各路线的 **核心思想、优势/局限、适配小目标的技巧**
- 评估哪些方法最适合 **化学反应气泡（视频）** 的检测与事件统计
- 给出一个 **最小可行方案（MVP）** 与后续实验建议

## 🗂 方法分类（Method Taxonomy）
- **CNN 系**：FPN/PAFPN/PANet、多尺度特征融合、YOLO(-tiny) 系、Head/Label Assignment 改进、超分辨/切片推理
- **Swin Transformer**：移位窗口注意力、层级化金字塔特征，常作为强Backbone
- **Transformer 检测器**：DETR、Deformable-DETR、DINO、Mask DINO（检测+实例分割统一）
- **ReID/Tracking**：OC-SORT / ByteTrack / BoT-SORT（基于运动模型+弱外观），用于跨帧ID保持

## 📚 已阅读论文列表（持续更新）
> 建议在 `papers/` 目录放PDF；在 `notes/` 里记录阅读笔记；在 `literature_table.xlsx` 里维护对照表  
> 下方示例格式：**[标题（年份）]（链接/DOI）** — *关键词*；一句话贡献；与气泡的相关性

- 示例：**Deformable DETR (2020)** (https://arxiv.org/abs/2010.04159) — *multi-scale deformable attention*；更友好小目标；适合作为检测/分割基线
- 示例：**DINO (2022)** (https://arxiv.org/abs/2203.03605) — *denoising anchor / query design*；DETR系SOTA之一
- 示例：**Mask DINO (2023)** (https://arxiv.org/abs/2303.05499) — *统一检测+实例分割*；适合输出掩膜以估算体积
- 示例：**ByteTrack (2022)** (https://arxiv.org/abs/2110.06864) — *低分数框参与匹配*；小目标/遮挡下不断轨

> 🔗 把你实际看的论文逐条添加到这里；Excel表格会保存更完整字段。

## 🧪 关键结论（Key Takeaways）
- **实例分割优先**：对于气泡体积估计，Mask DINO 等实例分割器更合适（直接得到像素掩膜→面积/半径→体积/体积代理）。
- **高分辨 + 切片推理**：小目标对分辨率极度敏感，训练/推理都应尽量高分辨并结合 tiling。
- **跟踪以运动为主，外观为辅**：气泡外观相似，OC-SORT/ByteTrack 等基于运动的多目标跟踪更稳；外观(ReID)仅作弱特征。
- **事件规则清晰**：用“与壁面连通性变化 + 上浮轨迹”判定生成/脱离时刻与坐标；体积用面积→等效半径推算。

## 🗺️ 目录结构
```
bubble-tiny-object-detection-review/
├── README.md
├── ppt/
│   └── bubble_detection_review.pptx
├── papers/
│   ├── CNN/
│   ├── Swin/
│   ├── Transformer/
│   └── ReID/
├── notes/
│   ├── cnn_notes.md
│   ├── swin_notes.md
│   └── transformer_notes.md
└── literature_table.xlsx
```

## 📝 使用建议
1. **新增论文**：PDF 放入 `papers/<类别>/`；在 `literature_table.xlsx` 新增一行；在本 README 的“已阅读论文列表”追加条目  
2. **做笔记**：在 `notes/` 对应类别的 `.md` 记录摘要/方法/亮点/与气泡相关性  
3. **汇报**：编辑 `ppt/bubble_detection_review.pptx`，把示意图、对比结论、数据表格放进去  
4. **版本管理**：频繁 commit，保证每次阅读都有可追踪记录

---

## 📌 下一步（建议）
- 精读 10–15 篇代表作，补全 Excel 表、PPT图示  
- 选定 1 个分割器（Mask DINO 或强实例分割SOTA） + 1 个跟踪器（OC-SORT/ByteTrack）作为MVP路线  
- 设计“生成/脱离”事件判定脚本与评估指标（时间/坐标/体积误差）

> 如果需要，我会继续补充：数据集清单、常见增强策略、评测指标说明（mAP/mAR、IDF1/HOTA）等模板。
