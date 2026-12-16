# Segmentation Model Weights

This release provides one trained checkpoint per model evaluated in this study. Matching model implementations and configurations are required for inference and are not included.

| Weight file | Training seed | Inference seed | OA (%) | mIoU (%) |
|---|---:|---:|---:|---:|
| SAEG.pth | 42 | 42 | 95.649414 | 89.663012 |
| PointNet2.pth | 43 | 43 | 90.615234 | 78.986753 |
| DGCNN.t7 | 42 | 42 | 89.121094 | 77.271293 |
| PointMLP.pth | 42 | 42 | 84.453125 | 67.854520 |
| PTV2.pth | 42* | 42 | 90.566406 | 78.126855 |
| PTV3.pth | 42 | 42 | 91.196289 | 80.541251 |

*PTV2 uses configuration seed 42 and derives main-process training seed 168.

## Testing

- Obtain the [Pheno4D dataset](https://www.ipb.uni-bonn.de/data/pheno4d/) and prepare the test data according to the corresponding preprocessing procedures and model configuration files. Evaluation labels are defined as leaf = 0 and stem = 1.
- The test set contains five point clouds acquired at different time points, each sampled to 4096 points.
- Load the matching checkpoint, enable evaluation mode, and use the inference seed above without test-time augmentation. SAEG-Net uses at least three predictions per point.
- Pool the confusion matrices over all 20,480 test points, counting each point once. For overlapping fragments, average logits for PTV2 and softmax probabilities for SAEG-Net and PTV3.

Tested with PyTorch 1.10.1+cu113 for SAEG-Net, PointNet++, DGCNN, PointMLP, and PTV2, and PyTorch 2.1.2+cu118 for PTV3.

These are verified single-run results and may differ from the five-run means in the manuscript.

Contact: Fortune Li, fortuneshore141719@gmail.com
