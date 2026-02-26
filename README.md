# Lab 5 - Min-Max Normalization & Outlier Detection

**Group:** Group 3  
**Members:** Ali Cihan Ozdemir (9091405)  

**Note:** Group member Roshan did not attend the laboratory session and provided zero contribution to this project.

## Description
This repository contains the completion of Lab 5, focusing on data preprocessing techniques essential for machine learning. The project is divided into three critical parts:
1. **Tuberculosis Data Cleaning:** Handling structural metadata, extracting demographics, and differentiating between structural missingness (Nulls) and true negative measurements (Zeros).
2. **Retail String Manipulation:** Utilizing Regular Expressions (RegEx) and Pandas melting to clean extremely high-dimensional, string-prefixed data into machine-learning-ready time-series format.
3. **Boston Housing Outliers & Normalization:** Implementing both Univariate (Z-Score) and Multivariate (Isolation Forest) outlier detection methods. After anomaly removal, we apply Min-Max normalization and perform Principal Component Analysis (PCA) to extract the most critical features.

## Setup Instructions
To run this project flawlessly, please follow these exact terminal commands:

1. **Create a virtual environment:**
```bash
python -m venv venv
```

2. **Activate the virtual environment:**
- On Mac/Linux:
```bash
source venv/bin/activate
```
- On Windows:
```bash
venv\Scripts\activate
```

3. **Install the required dependencies:**
```bash
pip install -r requirements.txt
```


4. **Run the Jupyter Notebook:**
```bash
jupyter notebook MinMax_Normalization_Workshop.ipynb
```

## Project File Hierarchy
```text
MinMaxNormalizationWorkshop/
├── data/
│   └── housing_data.csv
├── MinMax_Normalization_Workshop.ipynb
├── MinMax_Normalization_Workshop.pdf
├── requirements.txt
└── README.md
```
