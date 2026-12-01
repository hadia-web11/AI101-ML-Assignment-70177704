# AI-101 Machine Learning Assignment — Three Data Modalities

- **Student Name:** Hadia Imran
- **Roll Number:** 70177704
- **Section:** BSRAI Section A
- **Course:** AI-101 Introduction to Artificial Intelligence (The University of Lahore)

## Tasks Overview

| Pool | Task ID | Task Title | Status | Notebook | Report PDF |
|---|---|---|---|---|---|
| Pool A (Numerical) | A2 | Concrete Compressive Strength | Completed | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177704_A2_Report.pdf](A2_Concrete_Strength/report/70177704_A2_Report.pdf) |
| Pool B (Numerical + Text) | B3 | Clothing Review Star Ratings | In progress | — | — |
| Pool C (Sequence-to-Sequence) | C3 | Image Captioning | In progress | — | — |

## Folder Structure

```text
AI101-ML-Assignment-70177704/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── A2_Concrete_Strength/
    ├── A2_notebook.ipynb
    ├── data/
    │   └── README.md
    ├── figures/
    │   ├── eda_histograms.png
    │   ├── eda_correlations.png
    │   ├── eda_scatter_age_wc.png
    │   ├── predicted_vs_actual.png
    │   ├── residuals_plot.png
    │   └── permutation_importance.png
    └── report/
        ├── 70177704_A2_Report.pdf
        └── source/
            └── 70177704_A2_Report.docx
```

## How to Run

1. Make sure **Python 3.11** is installed.
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) in Jupyter or VS Code (selecting the `.venv` kernel) and click **Run All**.
5. **Dataset:** The Concrete Compressive Strength dataset is loaded directly in Python using `ucimlrepo` (`fetch_ucirepo(id=165)`). No dataset files are committed to this repository (see [A2_Concrete_Strength/data/README.md](A2_Concrete_Strength/data/README.md)).
