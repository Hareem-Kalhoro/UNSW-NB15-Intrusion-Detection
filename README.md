# Network Intrusion Detection Using UNSW-NB15

## Project Overview
This project reproduces and extends the research paper **"IGRF-RFE: A Hybrid Feature Selection Method for MLP-Based Network Intrusion Detection on UNSW-NB15 Dataset."**

It focuses on network intrusion detection, feature selection, class imbalance, and classifier performance.

## Objectives
- Reproduce the original paper's experiments.
- Compare class imbalance techniques: Normal duplication, class weighting, and SMOTE-NC.
- Compare MLP, Random Forest, and XGBoost classifiers.

## Dataset
UNSW-NB15 dataset: https://unsw-my.sharepoint.com/personal/z5025758_ad_unsw_edu_au/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fz5025758%5Fad%5Funsw%5Fedu%5Fau%2FDocuments%2FUNSW%2DNB15%20dataset%2FCSV%20Files%2FTraining%20and%20Testing%20Sets&viewid=f8d1dec5%2Dcd5f%2D42ae%2D8b06%2D2fece580c74a&ga=1 

## Repository Structure
- `notebooks/` – Project implementation and experiments.
- `results/figures/` – Confusion matrices and performance plots.
- `results/tables/` – Experimental results in CSV format.

## How to Run
1. Download the UNSW-NB15 dataset.
2. Open `notebooks/CY5002_project.ipynb` in Google Colab or Jupyter Notebook.
3. Configure the dataset paths.
4. Install the required dependencies and run the notebook.
