# Capstone Research Proposal

## Title
**Reproducing YOLOv10 on COCO and Evaluating Its Robustness to Image Degradation**

## 1. Benchmark paper
Ao Wang, Hui Chen, Lihao Liu, Kai Chen, Zijia Lin, Jungong Han, and Guiguang Ding. “YOLOv10: Real-Time End-to-End Object Detection.” *Advances in Neural Information Processing Systems (NeurIPS 2024), Main Conference Track*, 2024. NeurIPS is a CORE A* conference.  
Paper: https://proceedings.neurips.cc/paper_files/paper/2024/file/c34ddd05eb089991f06f3c5dc36836e0-Paper-Conference.pdf  
Official implementation and pretrained weights: https://github.com/THU-MIG/yolov10  
Dataset: MS COCO 2017 (official dataset: https://cocodataset.org/#download)

## 2. Result to reproduce
Reproduce the **YOLOv10-N** result in **Table 1** on the COCO validation set: **APval = 38.5%** at image size 640. The primary metric will be COCO Average Precision (AP, averaged over IoU thresholds 0.50:0.95). Inference latency will be recorded only as a supplementary measurement because it depends strongly on hardware, precision, and deployment settings.

## 3. Research question and extension
**Research question:** How much does controlled image degradation (Gaussian blur, added Gaussian noise, and reduced brightness) change the COCO validation AP of a pretrained YOLOv10-N detector compared with the original, unmodified validation images?

The same pretrained detector, image set, annotations, and evaluation protocol will be used for clean and degraded conditions. Degradation strengths and random seeds will be documented so the experiment is repeatable.

## 4. Data and compute
Use the public COCO 2017 validation images and annotations, and the official YOLOv10-N pretrained checkpoint. Implementation will be in Python using the official YOLOv10 repository and its validation pipeline. The planned environment is Google Colab with a GPU; batch size will be adjusted to available memory. No model retraining is required for the main reproduction or the proposed robustness extension.

## 5. Plan and fallback
- **By 4 December:** Set up the repository and Colab environment; run inference/validation with YOLOv10-N; save configuration, logs, and clean-image baseline metrics; begin degradation experiments.
- **By 18 December:** Complete the controlled degradation experiments; compare clean and degraded AP; prepare plots, result tables, code, and the 4–6 page IEEE-format report.
- **Fallback:** If full COCO validation is too slow or the environment is constrained, use a fixed, documented subset of COCO validation images for the extension and clearly label it as a subset experiment. The paper's full-validation AP will be reported as the reference target, not falsely claimed as reproduced. If the full validation run cannot be completed, report the measured subset result honestly and explain the limitation.

**Scope note:** This is a reproduction of one selected result, not a reproduction of the entire YOLOv10 paper. The reported paper AP is a target for comparison; our measured value will be reported separately.
