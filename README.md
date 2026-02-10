# AI Programming Foundations Project

This project implements a reproducible data workflow using the Wine Quality (red) dataset. It loads the data, cleans it with reusable functions, runs exploratory analysis, and creates visualizations. The workflow is intended as a foundation for future machine learning, deep learning, and AI work.

**Dataset:** [Wine Quality (UCI)](https://archive.ics.uci.edu/dataset/186/wine+quality) — red wine physicochemical properties and sensory quality scores (Vinho Verde, Portugal).

## How to Run the Project

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   To capture your exact environment for full reproducibility, you can run:
   ```bash
   pip freeze > requirements.txt
   ```
   and use that file instead.

2. **Open and run the notebook**
   - Start Jupyter: `jupyter notebook` (or use JupyterLab / VS Code with the Jupyter extension).
   - Open `data_workflow.ipynb` and run all cells from top to bottom.

The dataset file `winequality-red.csv` must be in the same directory as the notebook.

## Bias and Data Quality

Poor data cleaning can introduce bias in several ways: (1) **Outlier removal** may delete valid extreme cases (e.g., genuinely high-alcohol or unusual wines), shifting summaries toward the majority and underrepresenting rare but real subgroups. (2) **Dropping duplicates** without checking whether duplicates are measurement errors vs. repeated valid samples can change sample size and variance. (3) **Column normalization** is low-risk but inconsistent naming can cause bugs when code expects specific names. In this project we used conservative IQR-based outlier removal and documented cleaning steps so that future work can adjust or re-run with different choices.

## Future Integration

- **ML workflow:** This pipeline (ingest → clean → EDA → visualize) is the same structure used before training models. Next steps would be to add train/validation splits, feature selection, and a modeling step (e.g., regression or classification for quality).
- **Neural networks / deep learning:** The same dataset could feed a neural net; we would add scaling (e.g., StandardScaler), possibly encode quality as classes or keep it continuous, and separate data loading into a reusable module.
- **Agentic automation:** Parts of this workflow (loading, cleaning, plotting) could be wrapped as tools for an AI agent that explores data or generates reports, with this notebook serving as the reference implementation.
