# Binary-Classification-with-Neural-Networks-on-the-Census-Income-Dataset

## Overview

This project uses the **Census Income Dataset** to predict whether an individual earns **more than $50,000 annually**.  
The model is built in **PyTorch** and handles both categorical and continuous features using embeddings and batch normalization.  

## Workflow Includes:

1. Data preparation (categorical encoding, normalization, train/test split)  
2. Model design (TabularModel with embeddings + hidden layer)  
3. Training (CrossEntropyLoss + Adam optimizer)  
4. Evaluation (loss & accuracy on test set)  
5. Bonus: Function to predict income for new input data  

---

## Project Structure

```
census_income_project/
│
├── notebooks/
│ └── census_income_workshop.ipynb 
├── requirements.txt 
└── README.md 
```

## Dataset 

We use the **Adult Census Income dataset** (UCI ML Repository).  
- Official site: [UCI Adult Dataset](https://archive.ics.uci.edu/ml/datasets/adult)  
- Kaggle mirror (CSV-ready): [Adult Census Income on Kaggle](https://www.kaggle.com/datasets/uciml/adult-census-income)  

The dataset contains both **categorical features** (e.g., workclass, education, marital-status) and **continuous features** (e.g., age, hours-per-week, capital-gain).  
The label column is **income**:  
- `<=50K` → 0  
- `>50K` → 1
---