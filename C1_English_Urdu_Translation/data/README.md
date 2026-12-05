# Data for C1 (English-to-Urdu translation)
The data are not committed to GitHub.

The notebook downloads OPUS-100 automatically (internet must be ON in Kaggle/Colab):

```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")   # 753,913 train / 2,000 validation / 2,000 test
```

Source: https://huggingface.co/datasets/Helsinki-NLP/opus-100 (licence listed as "unknown" on the Hugging Face page; the OPUS source texts carry their own licences; used for coursework only).
Pretrained model for Model 2: https://huggingface.co/Helsinki-NLP/opus-mt-en-ur (downloaded automatically by `transformers`).
Reference: B. Zhang, P. Williams, I. Titov, R. Sennrich, ACL 2020.
