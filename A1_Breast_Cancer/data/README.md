# A1 data

No data file is stored in this repository.

The notebook loads the Breast Cancer Wisconsin (Diagnostic) dataset directly from scikit-learn:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

The original source is the UCI Machine Learning Repository (id 17):
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

Note: in scikit-learn the target is 0 = malignant and 1 = benign. The notebook flips it so that malignant = 1 is the positive class.
