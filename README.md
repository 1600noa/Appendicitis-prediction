# Pediatric Appendicitis Detection

Detecting appendicitis in children from **ultrasound images** and **tabular clinical data**, comparing an image-based CNN (ResNet50) with a tabular neural-network model — and documenting what severe class imbalance does to both.

## Data

Public dataset: [Regensburg Pediatric Appendicitis](https://archive.ics.uci.edu/dataset/938/regensburg+pediatric+appendicitis), UCI Machine Learning Repository (DOI: 10.5281/zenodo.7669442) — pediatric patients with suspected appendicitis admitted to Children's Hospital St. Hedwig, Regensburg, Germany (2016–2021), with ultrasound images and tabular laboratory / physical-examination / ultrasound findings.

- Image classes: `APP` (appendix inflammation) vs. `APP NOT VIZ` (no visible inflammation)
- The image set is severely imbalanced: roughly 95% of images belong to one class

## Notebooks

Run in order:

1. `01_image_preprocessing.ipynb` — ultrasound image preprocessing: cropping, resizing, normalization
2. `02_excel_prediction_model.ipynb` — neural-network model on the tabular clinical data
3. `03_cnn_imbalanced_dataset.ipynb` — ResNet50 CNN trained on the imbalanced image set
4. `04_cnn_weighted_loss.ipynb` — ResNet50 CNN with weighted loss to counter the imbalance

## Results

| Model | Data | Result |
|---|---|---|
| Tabular neural network | Clinical/lab variables | **76.2% test accuracy** (F1 0.65) |
| ResNet50 CNN | Ultrasound images | 95.5% validation accuracy — but **0% accuracy on the no-appendicitis class** |
| ResNet50 CNN, weighted loss | Ultrasound images | Collapsed to the opposite class (~5% accuracy) |

### The key finding: accuracy lies under class imbalance

The image CNN's headline 95.5% accuracy was meaningless: the model predicted appendicitis for essentially every image, scoring 100% on the majority class and 0% on healthy cases. Adding weighted loss flipped the collapse rather than fixing it. In a clinical setting, a model that never clears a healthy child — or never flags a sick one — is useless regardless of its accuracy.

The tabular model, trained on balanced clinical variables, generalized honestly at 76.2%.

Lessons carried into later projects: always report per-class metrics, check the class distribution before training, and treat a suspiciously high accuracy as a warning sign, not a success.

## Repository structure

```text
├── README.md
├── requirements.txt
├── data/
│   ├── Acute_appendicitis_Study_dataset.csv
│   ├── Data description.xlsx
│   └── data_description.md
└── notebooks/
    ├── 01_image_preprocessing.ipynb
    ├── 02_excel_prediction_model.ipynb
    ├── 03_cnn_imbalanced_dataset.ipynb
    └── 04_cnn_weighted_loss.ipynb
```

## Setup

```bash
pip install -r requirements.txt
```

Python 3.8+ with TensorFlow. Run the notebooks in order, 01 → 04.

## Author

Noa Galanti
