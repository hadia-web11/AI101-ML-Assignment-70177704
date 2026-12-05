# Flickr8k data (not included in this repository)

Dataset: Flickr8k, Kaggle `adityajn105/flickr8k`
https://www.kaggle.com/datasets/adityajn105/flickr8k
(8,091 images with five captions each; `Images/` folder and `captions.txt`.)

## How to get it

The notebook downloads it automatically with `kagglehub`:

```python
import kagglehub
path = kagglehub.dataset_download("adityajn105/flickr8k")
```


Do not commit the images or the cached feature files (`feats_*.npy`) or checkpoints (`ckpt_*.pt`).

- Source: Kaggle, `adityajn105/flickr8k`
  https://www.kaggle.com/datasets/adityajn105/flickr8k
- Content: 8,091 images, each with 5 human-written captions (40,455 captions).
- Licence: CC0 1.0 (public domain) as listed on the Kaggle page.
- Original paper: Hodosh, Young and Hockenmaier, "Framing image description as a ranking task", JAIR 2013.
- The data are NOT committed to this repository (see `.gitignore`).
- How to get it: in a Kaggle Notebook