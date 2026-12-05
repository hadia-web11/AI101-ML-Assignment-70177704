# Flickr8k Dataset

The Flickr8k dataset is used for Task C3 (Image Captioning). It is not included in this repository because of its size.

**Dataset source:** [Flickr8k – Kaggle](https://www.kaggle.com/datasets/adityajn105/flickr8k)

**Dataset details:**
- 8,091 images.
- Five human-written captions per image.
- 40,455 captions in total.
- Dataset files include the `Images/` folder and `captions.txt`.

## Download Instructions

The notebook downloads the dataset automatically using `kagglehub`.

Run the following code in a Kaggle Notebook:

```python
import kagglehub

path = kagglehub.dataset_download("adityajn105/flickr8k")
print("Dataset downloaded to:", path)
```

Make sure Kaggle access is configured before running the download cell. Follow the notebook instructions to load and prepare the downloaded dataset.

## Important: Files Not Included in GitHub

Do not commit the following files or folders:

- Flickr8k image files (`Images/`).
- Cached image features (`feats_*.npy`).
- Model checkpoints (`ckpt_*.pt`).

These files are excluded through the repository's `.gitignore` configuration.

## Dataset Reference

- **Source:** Kaggle – `adityajn105/flickr8k`
- **Licence:** CC0 1.0 (as listed on the Kaggle dataset page).
- **Original paper:** Hodosh, Young and Hockenmaier, "Framing Image Description as a Ranking Task," JAIR, 2013.

The dataset must be downloaded separately before running the image-captioning experiments.