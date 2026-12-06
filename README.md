# Skin cancer classifier shortcuts

Code and results for the paper *Is Machine Learning Studying Cancer? Shortcuts and Generalisation in Skin Cancer Classifiers* (Yash Bhoda, The Woodlands High School).

The study trains ResNet-50, EfficientNet-B0 and MobileNetV3-Small to tell malignant from benign lesions in HAM10000, tests them on the PAD-UFES-20 smartphone dataset, and uses background-only, shape-only and background-randomized images to measure how much the models rely on information outside the lesion.

## Contents

| File | What it is |
|---|---|
| `skin_cancer_shortcuts.ipynb` | Full pipeline: data download, lesion-level split, image variants, training (19 models), evaluation, Grad-CAM and follow-up analyses |
| `results/results_per_run.csv` | AUROC (95% bootstrap CI), sensitivity and specificity for every run, internal and external |
| `results/*.png` | Figures from the paper |
| `requirements.txt` | Python packages |

## Data

Both datasets are public and are not included here:

- HAM10000 with segmentation masks: Harvard Dataverse, doi:10.7910/DVN/DBW86T
- PAD-UFES-20: Mendeley Data, doi:10.17632/zr7vgbcyr2.1

## Running it

The notebook was run on Kaggle with one NVIDIA T4 GPU (it also runs on Google Colab). Add both datasets, then use Run All. A full run trains all 19 models and takes several hours. The lesion-level split uses seed 42, and models use seeds 0, 1 and 2, so the splits in the paper are reproduced exactly.

## License

Code is released under the MIT License. The datasets keep their own licenses.
