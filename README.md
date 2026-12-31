# YOLOv10 Capstone Project

## Project Title
Reproducing YOLOv10 on COCO and Evaluating Its Robustness to Image Degradation

## Benchmark Paper
YOLOv10: Real-Time End-to-End Object Detection  
Ao Wang et al., NeurIPS 2024.

Paper: https://proceedings.neurips.cc/paper_files/paper/2024/file/c34ddd05eb089991f06f3c5dc36836e0-Paper-Conference.pdf

Official implementation: https://github.com/THU-MIG/yolov10

## Project Objectives
1. Reproduce the YOLOv10-N detection result on COCO.
2. Evaluate the effect of image degradation on detection performance.
3. Compare clean and degraded image results using COCO AP.

## Tools
- Python
- PyTorch
- Google Colab
- YOLOv10
- MS COCO 2017

## YOLOv10-N on COCO: reproduction and robustness to image degradation
 
Reproduces one result from Wang et al., *YOLOv10: Real-Time End-to-End Object Detection* (NeurIPS 2024), and tests the pretrained YOLOv10-N on degraded versions of COCO val2017 (5,000 images, 640 px). No retraining.
 
## Results
 
| Condition | AP | AP50 | AP75 | AP small | AP medium | AP large | AP drop (points) |
|---|---|---|---|---|---|---|---|
| Clean | 38.52 | 53.82 | 41.79 | 19.00 | 42.33 | 54.72 | 0.00 |
| Gaussian blur (radius 2) | 29.57 | 42.35 | 31.79 | 10.39 | 32.07 | 48.38 | 8.95 |
| Gaussian noise (std 25) | 26.08 | 38.16 | 27.92 | 11.07 | 28.31 | 37.62 | 12.44 |
| Reduced brightness (factor 0.6) | 38.31 | 53.41 | 41.58 | 18.57 | 42.03 | 54.08 | 0.21 |
 
The paper reports 38.5% AP on clean images.
 
## How to run
 
1. `01_yolov10n_coco_robustness.ipynb` (T4 GPU): downloads data and weights, creates the degraded images and runs detection.
2. `02_results.ipynb` (CPU is enough): builds the table and figures from the metrics and predictions saved on Google Drive.
 
In our run, notebook 1 stopped during the last evaluation stage, so the final table and figures were produced with notebook 2. Predictions files are not included in this repository because of their size.
 
## Limitations
 
- One strength per degradation and one noise seed.
- Synthetic degradations may differ from real camera blur, sensor noise or low light.
- Only YOLOv10-N was tested, and latency was not reproduced.
 
