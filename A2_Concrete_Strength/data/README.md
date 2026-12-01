# Dataset: Concrete Compressive Strength (Task A2)

- **Source:** UCI Machine Learning Repository (Dataset ID: `165`)
- **Link:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Samples:** 1,030
- **Features:** 8 numeric input features (7 mix ingredients in kg/m³ + Age in days)
- **Target:** Concrete compressive strength (MPa)

## How to Load the Dataset

Make sure `ucimlrepo` is installed (see `requirements.txt`), then run:

```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

Raw dataset files are not committed to GitHub (see `.gitignore`).
