# ACM Task: Data Analysis and Machine Learning Notebooks

This repository collects 15 numbered Jupyter notebooks covering introductory Python data handling, exploratory analysis, statistics, and machine learning exercises. The notebooks progress from file and text processing to regression, classification, clustering, neural networks, and class-imbalance handling.

## Topics covered

- Word-frequency processing and basic Python file I/O
- Data loading, cleaning, missing-value handling, and visualization
- Statistical analysis with SciPy
- Linear and logistic regression
- Decision trees, random forests, gradient boosting, and support vector machines
- K-means clustering
- Neural-network classification with PyTorch
- Class balancing with SMOTE

Each notebook is a separate exercise and may expect a dataset file in its working directory. Dataset filenames are referenced in the relevant notebook; provide those files locally before running the cells. The repository does not include a shared dataset bundle or dependency lockfile.

## Setup

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn imbalanced-learn torch
jupyter lab
```

Open the notebook you want to explore and run its cells in order. Some notebooks use different datasets and library versions, so install any additional package noted in a notebook if needed.