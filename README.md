# Edge-Based Chest X-Ray Processing

How much space can we save by compressing a chest X-ray differently inside and outside the predicted lung area? This Python notebook compares image enhancement, classical lung segmentation and region-aware compression. It also estimates processing time and transmission costs for an edge device.

[Open the notebook with saved figures and results](Chest_XRay_Edge_Processing.ipynb)

## What the experiment found

On 15 resized test images, the region-aware encoder used **61.5% fewer bytes than whole-image PNG**. JPEG at a similar size produced higher average image fidelity inside the reference lung masks. Running segmentation again on the reconstructed images gave the region-aware method a higher mean Dice score.

| Encoding | Mean bytes per image | Lung PSNR (dB) | Lung SSIM | Dice after decoding |
|---|---:|---:|---:|---:|
| Whole-image PNG | 33,697 | 60.000 (capped) | 1.000 | 0.7889* |
| Region-aware PNG + JPEG | 12,959 | 38.353 | 0.958 | 0.8192 |
| JPEG at a similar size | 12,472 | 40.842 | 0.978 | 0.7871 |

*The PNG row uses the original segmentation score because lossless PNG preserves every pixel of the resized image. The region-aware size includes an estimated 16-byte header.*

These numbers come from the saved notebook run. The same 15 images were used to select the segmentation method and report its performance, so the comparison is exploratory.

## How it works

1. **Prepare the images.** Pair each grayscale X-ray with a reference lung mask and resize both to 256 × 256 pixels. The saved run sampled 100 of 704 usable pairs with seed 42. The split was 70/15/15. The classical algorithms require no model training.
2. **Enhance contrast.** Compare histogram equalization, CLAHE and filtering methods using entropy, contrast-to-noise ratio and contrast improvement.
3. **Find the lungs.** Compare Otsu thresholding, morphological cleanup and Chan–Vese refinement. Otsu with morphology on the combined enhancement achieved the highest mean Dice score of 0.7889.
4. **Encode each region.** Expand the predicted lung mask by three pixels. Store that region as lossless PNG and the mask as a one-bit PNG. Halve the background dimensions and encode it as JPEG at quality 25.
5. **Measure performance.** Compare the reconstructions against the reference masks and original resized images. The saved run reported 16.25 ms per image for the processing stages with OpenCV limited to one thread. Raspberry Pi timings are estimates.

## Run the notebook

### Kaggle

1. Import the notebook into a Python session and attach [Chest Xray Masks and Labels](https://www.kaggle.com/datasets/nikhilpandey360/chest-xray-masks-and-labels) by nikhilpandey360.
2. Run the cells in order. The notebook looks for neighboring `CXR_png` and `masks` directories. If it cannot locate them, it attempts a download with KaggleHub, which requires internet access and roughly 5 GB of disk space.
3. Keep `LIMIT = 100` to match the saved configuration. Set it to `None` to process all available pairs.

### Local JupyterLab

From the repository folder, create a virtual environment with Python 3.11 or 3.12.

```bash
python -m venv .venv
```

Activate it with `.venv\Scripts\activate.bat` in Windows Command Prompt or `source .venv/bin/activate` on macOS or Linux. Then run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab Chest_XRay_Edge_Processing.ipynb
```

To use a local copy, set `DATA_ROOT` in Section 0 to the parent folder of `CXR_png` and `masks`. The JPEG 2000 comparison needs an OpenCV build with JPEG 2000 support.

## Outputs and limits

The notebook writes a report to `results/summary.md`, CSV files to `results/tables/` and plots to `results/figures/`. The dataset is downloaded separately. The notebook includes example images from the saved run.

Only pixels inside the expanded prediction are preserved exactly. Missed lung areas and structures outside the mask can lose detail. Dice measures mask overlap and cannot establish diagnostic quality. This educational experiment has no clinical validation.
