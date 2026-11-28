# Why Underwater Segmentation Fails

### Benchmark Contamination, Missing Annotations, and a Teacher-Assisted Masking Method (TAM-Net)

B.Sc. thesis, Department of Computer Science and Engineering, **Brac University** (September 2026)

![Task](https://img.shields.io/badge/task-semantic%20segmentation-blue)
![Domain](https://img.shields.io/badge/domain-underwater%20imagery-0077b6)
![PyTorch](https://img.shields.io/badge/PyTorch-2.11-ee4c2c)
![Python](https://img.shields.io/badge/Python-3.12-3776ab)

---

## Overview

Semantic segmentation of underwater images supports marine debris monitoring and the inspection of submerged infrastructure. But progress is hard to measure when the benchmark itself is unreliable.

This project started as a standard benchmark on a four-class underwater dataset. It then turned into an audit of that benchmark, followed by a controlled study of what actually improves segmentation on this data.

**Classes:** Aquatic Animal · Artifacts and Metals · Human Activity · Marine Trash and Plastic

## Key Findings

| Finding | Result |
|---|---|
| **Benchmark contamination** | 143 of 347 original test images (**41.2%**) had a near-duplicate in the training split |
| **Effect on scores** | Re-scoring on uncontaminated data dropped mIoU by **3.6 to 4.5 points** across models |
| **Original "best" model** | The YOLO–U-Net hybrid fell from 74.12% to **68.80%** mIoU under the matched protocol |
| **Missing annotations** | A blind human review with random decoys estimated ~**770 unlabelled objects** in the training split and confirmed **158** in the test split |
| **Biggest reliable gain** | Replacing ResNet backbones with **SegFormer-B2** (+0.08 to +0.11 mIoU) |
| **CLIP guidance (CoGS)** | +0.071 mIoU on a weak backbone, but only +0.004 on SegFormer-B2 (within seed noise) |
| **Best model (TAM-Net)** | **0.7468** mIoU over two seeds vs 0.7361 for the tuned baseline |
| **Pooled TAM-Net gain** | +0.0126 mIoU (95% CI +0.0025 to +0.0225) over two backbones |
| **Retracted ideas** | PADS-Net (physics-based restoration), AquaScale (scale-aware design) and MAAS (missing-annotation-aware training) did not beat matched controls |

> **Caveat:** On SegFormer-B2 alone, the TAM-Net margin (+0.0108, CI −0.0013 to +0.0247) does not exclude zero. The pooling across backbones was chosen after seeing the results. The background masking by itself adds only +0.0077 mIoU (CI −0.0032 to +0.0192).

## TAM-Net

TAM-Net (Teacher-Assisted Masking Network) combines three components:

1. **Stride-2 detail path**: a small extra branch (~82K parameters, 0.33% of the model) that keeps fine detail for small objects.
2. **Flip and zoom-in augmentation**: applied on the fly during training.
3. **Teacher-guided background masking**: an exponential-moving-average (EMA) teacher marks background pixels it confidently predicts as foreground. These are likely missing labels, so they are masked out of the loss.

The teacher and masking are used **only during training**. Only the detail path remains at inference.

## Contributions

- A corrected and audited benchmark with leakage-free splits
- A reproducible evaluation protocol with bootstrap confidence intervals and multi-seed replication
- A decoy-calibrated label audit to estimate missing annotations
- TAM-Net, the best-performing design in the comparison, with negative results reported honestly

## Dataset

- **6,382 images**, **19,114 annotation rows**, four classes
- Collected from public underwater datasets and the web, then annotated by the authors
- Two independently rebuilt splits (**Split A**, 954 test images; **Split B**, 958 test images) using near-duplicate clustering, with mirrored/rotated copies checked
- External validation on public **SUIM** and **TrashCan** images with no overlap with the training data

> ⚠️ **The images are not redistributed** in this repository because of data rights. Only scripts, splits, per-image counts and stored results are shared. See [Data Setup](#data-setup).

## Recommended Configuration

| Setting | Value |
|---|---|
| Model | TAM-Net on SegFormer-B2 (ImageNet-pretrained encoder) |
| Learning rate | 6 × 10⁻⁵ |
| Schedule | 60 epochs, OneCycle, batch size 8 |
| Optimiser | AdamW (weight decay 10⁻⁴) |
| Loss | Focal cross-entropy + focal Tversky |
| Input | 512 × 512, mixed precision |
| EMA teacher | momentum 0.999, masking from epoch 16 |
| Augmentation | Flip + zoom-in |
| Checkpoint | Best validation |
| Inference | Flip test-time augmentation (TTA) |

## Environment

Tested with:

- Python 3.12.3
- PyTorch 2.11.0+cu128, torchvision 0.26.0
- segmentation-models-pytorch 0.5.0
- timm 1.0.29
- OpenCLIP
- NumPy 2.5.2, OpenCV 5.0.0, SciPy 1.18.1
- NVIDIA RTX 4070 Ti SUPER / RTX 4080 SUPER (16 GB); Kaggle T4 for two runs

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install torch torchvision segmentation-models-pytorch timm open_clip_torch \
            numpy opencv-python scipy
```

The initial benchmark used Ultralytics 8.4.57 with PyTorch 2.5.1+cu121 for the YOLO models.

## Data Setup

1. Obtain the dataset (Roboflow export) and place it at the path expected by the scripts.
2. Download SUIM and TrashCan separately for the external validation.

## Reproducing the Results

Run the steps in the order of their numeric prefixes:

1. Split construction (near-duplicate detection and clustering)
2. Cache and mask materialisation
3. Training
4. Evaluation
5. Reports

The figures and tables are generated from stored result files by scripts in the `reproducibility/` folder:

| Script | Purpose |
|---|---|
| `m1_numbers.py`, `dl_pooled.py`, `verify_m2.py` | Write the intermediate JSON files |
| `make_tables.py` | Regenerate every result table |
| `make_paper_figures.py`, `make_source_figure.py` | Regenerate the figures |
| `verify_pads.py` | Re-derive PADS-Net range-map statistics from the stored checkpoint |

> Absolute paths in the scripts refer to the authors' machines and will need adjusting.

## Compute

About **162 GPU-hours** in total for the controlled study (62 trained networks), with a reproduction gate confirming the stored TAM-Net checkpoint re-evaluates to within one millionth of the earlier score.

## Evaluation Protocol

- Dataset-global IoU / mIoU with identical epochs, optimiser and schedule across models
- 95% paired percentile bootstrap over test images (1,000 to 2,000 resamples)
- Exact permutation tests on seed means
- Flip-TTA always reported
- Recommendation for future work: **at least four seeds per arm**, since two-vs-two comparisons cannot reach p < 0.33 at the seed level

## Limitations

- Scores are limited by label quality: a label ceiling, not just a model ceiling
- Most comparisons use only two seeds
- Pipeline B's SegFormer runs used an untuned learning rate
- The retrained initial hybrid was limited to 10 epochs by Kaggle's session limit
- Some quantities from working documents (model latency, small-object oracle experiment) could not be re-verified

## Authors

| Name | Student ID |
|---|---|
| Aditi Roy Adri | 23101314 |
| Shiva Prasad Sarkar | 23101302 |
| Tauhidul Islam Pranto | 23101293 |
| Shafi Ahmed Adib | 23101307 |
| Habibul Bashar | 23101234 |

**Supervisor:** Md. Tanzim Reza, Senior Lecturer, Dept. of CSE, Brac University
**Co-Supervisor:** Dr. Md. Golam Rabiul Alam, Professor, Dept. of CSE, Brac University

## Citation

```bibtex
@thesis{adri2026underwater,
  title  = {Why Underwater Segmentation Fails: Benchmark Contamination, Missing
            Annotations, and a Teacher-Assisted Masking Method (TAM-Net)},
  author = {Adri, Aditi Roy and Sarkar, Shiva Prasad and Pranto, Tauhidul Islam
            and Adib, Shafi Ahmed and Bashar, Habibul},
  school = {Brac University},
  year   = {2026},
  type   = {B.Sc. Thesis}
}
```

## Acknowledgements

Built on open-source tools including PyTorch, segmentation-models-pytorch, Ultralytics, OpenCLIP and Roboflow, and on the public SUIM and TrashCan datasets.

## License

Add your preferred license here (e.g. MIT for code). Dataset images remain under their original sources' terms.
