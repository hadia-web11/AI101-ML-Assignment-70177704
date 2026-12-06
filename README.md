# AI-101 Machine Learning Assignment

| Field | Details |
|---|---|
| Name | Hadia Imran |
| Roll No. | 70177704 |
| Section | BSRAI, Section A |

## Tasks

## Graded Tasks (one per pool)

| Pool | Task | Notebook | Report |
|------|------|----------|--------|
| A | A2: Concrete Compressive Strength | [Notebook](A2_Concrete_Strength/A2_notebook.ipynb) | [PDF](A2_Concrete_Strength/report/70177704_A2_Report.pdf) |
| B | B3: Clothing Review Star Ratings | [Notebook](B3_Clothing_Reviews/B3_notebook.ipynb) | [PDF](B3_Clothing_Reviews/report/70177704_B3_Report.pdf) |
| C | C3: Image Captioning, CNN encoder + LSTM decoder (Flickr8k)  | [Notebook](C3_Image_Captioning/C3_notebook.ipynb) | [PDF](C3_Image_Captioning/report/70177704_C3_Report.pdf) |

## Bonus Tasks

| Pool | Task | Notebook | Report |
|------|------|----------|--------|
| A | A1: Breast Cancer Diagnosis | [Notebook](A1_Breast_Cancer/A1_notebook.ipynb) | [PDF](A1_Breast_Cancer/report/70177704_A1_Report.pdf) |
| A | A3: Dry Bean Variety Recognition | [Notebook](A3_Dry_Bean/A3_notebook.ipynb) | [PDF](A3_Dry_Bean/report/70177704_A3_Report.pdf) |
| B | B1: Fake Job Postings | [Notebook](B1_Fake_Job_Postings/B1_notebook.ipynb) | [PDF](B1_Fake_Job_Postings/report/70177704_B1_Report.pdf) |
| B | B2: Wine Reviews | [Notebook](B2_Wine_Reviews/B2_notebook.ipynb) | [PDF](B2_Wine_Reviews/report/70177704_B2_Report.pdf) |
| C | C1: English-to-Urdu Translation | [Notebook](C1_English_Urdu_Translation/C1_notebook.ipynb) | [PDF](C1_English_Urdu_Translation/report/70177704_C1_Report.pdf) |
| C | C2: Abstractive Summarisation (XSum) | [Notebook](C2_Abstractive_Summarisation/C2_notebook.ipynb) | [PDF](C2_Abstractive_Summarisation/report/70177704_C2_Report.pdf) |


## How to run (Windows, Python 3.11)

1. `python -m venv .venv`
2. `.venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. B1, B2, B3, C1, C2 and C3: download or load the datasets as described in the `data/README.md` file inside each task folder. A1 loads its data from scikit-learn, and A2 and A3 load their data as described in their notebooks. Datasets are not committed to this repository.
5. `jupyter lab`, open a notebook and choose **Run > Restart Kernel and Run All Cells**.

C3 was run on a Kaggle Notebook with a Tesla T4 GPU (feature extraction about 3 minutes, training about 1 minute per model). It also runs on CPU, but much more slowly.

The random seed is 42 in all tasks. AI use is described in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
