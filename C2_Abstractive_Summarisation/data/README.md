# Data access (Task C2: XSum)

The dataset is not committed to GitHub. It is downloaded automatically by the notebook:

```python
from datasets import load_dataset
ds = load_dataset("EdinburghNLP/xsum")      # needs Internet On (Kaggle) or Colab
```

* Source: https://huggingface.co/datasets/EdinburghNLP/xsum (226,711 BBC articles, official splits 204,045 / 11,332 / 11,334)
* The notebook samples 20,000 train / 1,000 validation / 1,000 test articles with seed 42.
* Citation: S. Narayan, S. B. Cohen and M. Lapata, "Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization," EMNLP 2018.
* Licence: not verified by me. Check the dataset card before reusing the data.

The notebook also downloads `t5-small` from the Hugging Face Hub. Model files and the SentencePiece text files are not committed (see `.gitignore`).
