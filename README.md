# AI-Drug-Activity-Prediction
A machine learning project for molecular bioactivity prediction using ChEMBL data, RDKit, and Python.

## 1. Project Overview
This project aims to develop machine learning models to predict the biological activity of small molecular based on their chemical structures.

The workflow includes bioactivity data collection, data preprocessing, molecular representation, feature extraction, model training, and performance evaluation.

## 2. Project Objectives

-Retrieve molecular bioactivity data from ChEMBL.
-Clean and standardize bioactivity measurements.
-Extract molecular descriptors and fingerprints using RDKit.
-Build machine learning models for bioactivity prediction.
-Evaluation model preformance using approprate metrics.

## 3. Date Source
-Datebase:ChEMBL
-Website: https://www.ebi.ac.uk/chembl/
-Initial target: EGFR(example target; verify target metadata during data collection)
-Initial activity type: IC50
-Initial unit: nM

## 4.Method and Tools
| Category | Tools |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| Cheminformatics | RDKit |
| Machine learning | Scikit-learn, XGBoost |
| Deeping Learning | Pytorch |
| Visualization | Matplotlib, Seaborn |

## 5.Workflow

ChEMBL Data Collection
         ↓
Bioactivity Data Cleaning
         ↓
SMILES Validation
         ↓
Molecular Feature Extraction
         ↓
Model Training
         ↓
Model Evaluation

## 6.Repository Struture
```text
AI-Drug-Activity-Prediction/
├── data/
├── notebooks/
├── src/
├── models/
├── results/
├── README.md
├── requirements.txt
└── .gitignore
```

## 7.Project Status
- [x] Repository initialization
- [ ] ChEMBL data collection
- [ ] Data preprocessing
- [ ] Molecular feature extraction
- [ ] Machine learning model development
- [ ] Model evaluation

## 8.Reproducibility

Installation instructions and execution examples will be added as the project develops.

## 9. Limitations

Predicted bioactivity values are computational estimates and should not be interpreted as experimental evidence. Model preformance and applicability will depend on data quality, assay consistency, and the chemical space represented in the training dataset.

## 10.References

- ChEMBL Database: https://www.ebi.ac.uk/chembl/
- RDKit: https://www.rdkit.org/













