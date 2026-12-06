# AI-101 Machine Learning Assignment

| Field | Details |
|---|---|
| Name | Hadia Imran |
| Roll No. | 70177704 |
| Section | BSRAI, Section A |

## Tasks

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A | A1 Breast Cancer Diagnosis (bonus) | A1_Breast_Cancer/A1_notebook.ipynb | A1_Breast_Cancer/report/70177704_A1_Report.pdf
      A2: Concrete Compressive Strength (tabular regression) | [Notebook](A2_Concrete_Strength/A2_notebook.ipynb) | [PDF](A2_Concrete_Strength/report/70177704_A2_Report.pdf) |
      A3 | Dry Bean Variety Recognition | notebook `A3_Dry_Bean/A3_notebook.ipynb` | report `A3_Dry_Bean/report/70177704_A3_Report.pdf`
| B | B1 Fake Job Postings (bonus) | B1_Fake_Job_Postings/B1_notebook.ipynb | B1_Fake_Job_Postings/report/70177704_B1_Report.pdf
      B2 Wine Reviews (bonus) | B2_Wine_Reviews/B2_notebook.ipynb | B2_Wine_Reviews/report/70177704_B2_Report.pdf
      B3: Clothing Review Star Ratings (text classification) | [Notebook](B3_Clothing_Reviews/B3_notebook.ipynb) | [PDF](B3_Clothing_Reviews/report/70177704_B3_Report.pdf) |

| C | C1 English-to-Urdu Translation | `C1_English_Urdu_Translation/C1_notebook.ipynb` | `C1_English_Urdu_Translation/report/70177704_C1_Report.pdf` |

     C3: Image Captioning, CNN encoder + LSTM decoder (Flickr8k) | [Notebook](C3_Image_Captioning/C3_notebook.ipynb) | [PDF](C3_Image_Captioning/report/70177704_C3_Report.pdf) |

## How to run (Windows, Python 3.11)

1. `python -m venv .venv`
2. `.venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. B1, B3 and C3: download the datasets as described in `B1_Fake_Job_Postings/data/README.md`, `B3_Clothing_Reviews/data/README.md` and `C3_Image_Captioning/data/README.md`. Datasets are not committed to this repository.
5. `jupyter lab`, open a notebook and choose **Run > Restart Kernel and Run All Cells**.

C3 was run on a Kaggle Notebook with a Tesla T4 GPU (feature extraction about 3 minutes, training about 1 minute per model). It also runs on CPU, but much more slowly.

The random seed is 42 in all tasks. AI use is described in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
