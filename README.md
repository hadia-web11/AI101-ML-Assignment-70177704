# AI-101 Machine Learning Assignment: Three Data Modalities

- **Student Name:** Hadia Imran
- **Roll Number:** 70177704
- **Section:** BSRAI, Section A
- **Course:** AI-101 Introduction to Artificial Intelligence, The University of Lahore
- **Instructor:** Dr. Muhammad Awais

## Tasks

| Pool | Task | Status | Notebook | Report |
|---|---|---|---|---|
| A (Numerical) | A2 Concrete Compressive Strength | Done | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177704_A2_Report.pdf](A2_Concrete_Strength/report/70177704_A2_Report.pdf) |
| B (Numerical + Text) | B3 Clothing Review Star Ratings | Done | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177704_B3_Report.pdf](B3_Clothing_Reviews/report/70177704_B3_Report.pdf) |
| C (Sequence-to-Sequence) | C3 Image Captioning | Not done yet | - | - |

No bonus tasks were attempted.

## Folder Structure

```text
AI101-ML-Assignment-70177704/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- .gitignore
|-- A2_Concrete_Strength/
|   |-- A2_notebook.ipynb
|   |-- data/README.md
|   |-- figures/
|   `-- report/
|       |-- 70177704_A2_Report.pdf
|       `-- source/
`-- B3_Clothing_Reviews/
    |-- B3_notebook.ipynb
    |-- data/README.md
    |-- figures/
    `-- report/
        |-- 70177704_B3_Report.pdf
        `-- source/
```

## How to Run

1. Install Python 3.11.
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   ```
3. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Open a notebook in Jupyter or VS Code (choose the `.venv` kernel) and click **Run All**.

**Data**

- **A2:** loaded in the notebook with `ucimlrepo` (`fetch_ucirepo(id=165)`). No data file is needed.
- **B3:** download the CSV from Kaggle (nicapotato/womens-ecommerce-clothing-reviews) and put it in `B3_Clothing_Reviews/data/`. See `B3_Clothing_Reviews/data/README.md`.

Datasets are not committed to this repository.