# Cloud Detection in Very-High-Resolution Optical Satellite Imagery

## Classical Signal Processing vs. Pretrained Deep Learning Models

Break Through Tech AI Studio — Fall 2026  
Host organization: Ursa Space Systems

## Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Kiki Han | [@KikiHanAKKH](https://github.com/KikiHanAKKH) | Dark-channel prior and HOT-style methods; collaborated on image tiling. |
| Bushra Islam | [@bushraislam](https://github.com/bushraislam) | Brightness/saturation thresholding and CloudSEN12; collaborated on image tiling. |

## Project Highlights

- Built notebook implementations of brightness/saturation thresholding, the dark-channel prior, and a HOT-style visible-band index for cloud-mask generation.
- Explored pretrained CloudSEN12 and Segment Anything (SAM) models on Maxar/Vantor imagery.
- Processed large scenes in tiles and aligned predicted masks with Maxar cloud-label rasters for comparison.
- Recorded one-scene evaluation metrics for the dark-channel and HOT-style methods. The repository does not yet contain a complete, comparable benchmark across all methods.

## Setup and Installation

The notebooks use public Maxar Open Data URLs; the satellite imagery is not included in this repository. Most notebooks use Google Colab-style paths such as `/content`, so Colab is the most direct environment described by the current code. Dependencies are installed individually for each notebook rather than through a shared environment; `requirements.txt` is empty and package versions are not pinned.

1. Clone the repository:

   ```bash
   git clone https://github.com/Break-Through-Tech/Ursa-Space-Systems-1A-cloud-detection-in-very-high-resolution-optical-satellite-imagery.git
   cd Ursa-Space-Systems-1A-cloud-detection-in-very-high-resolution-optical-satellite-imagery
   ```

2. Open a notebook from `notebooks/` in Google Colab or another Jupyter environment.

3. Install the packages required for the selected notebook using its individual setup/install cells. Dependencies used across the notebooks include Rasterio, NumPy, SciPy, Matplotlib, OpenCV, PyTorch, scikit-learn, CloudSEN12, and Segment Anything. The SAM notebook also downloads the `vit_b` checkpoint. Package versions are not pinned in the repository.

4. Run the notebook cells in order. The notebooks retrieve scenes and cloud-label rasters from public Maxar S3 URLs. Outputs are written to the notebook environment and are not committed to the repository.

## Project Overview

This project is part of the Break Through Tech AI Studio Fall 2026 program and addresses a challenge from Ursa Space Systems. It explores ways to identify and mask clouds in very-high-resolution optical satellite images, where cloud cover can obscure ground features used by downstream imagery analysis.

The project compares classical image-processing approaches with pretrained computer-vision models. The project overview describes an intended reproducible comparison on VHR imagery, including analysis of errors such as thin clouds, smoke, and bright non-cloud surfaces. The notebooks currently contain exploratory implementations and partial evaluations rather than a finalized benchmark.

## Data Exploration

The project overview identifies the Maxar Open Data Program / Vantor as the imagery source. It describes the data as cloud-optimized GeoTIFFs, over 10 GB in total, and links to the [Maxar Open Data catalog](https://radiantearth.github.io/stac-browser/#/external/maxar-opendata.s3.amazonaws.com/events/catalog.json). The repository's `data/` folder contains only a placeholder; image files are accessed from public S3 URLs in the notebooks.

The notebooks reference scenes from the Tonga Volcano, Cyclone Emnati, and Cyclone Chido events. They use visual imagery and corresponding cloud-label rasters. The classical methods read RGB visual TIFFs and process scenes in 520 × 520 pixel windows. The CloudSEN12 notebook reads WorldView-3 bands in NIR, red, green, blue order and aligns predictions with a Maxar reference mask.

The mask-handling code treats Maxar label value 1 as clear, 2 as cloud, and 3 as cloud shadow; the classical evaluation functions score cloud pixels against non-cloud pixels and exclude NoData. Scene selection and the labels available in the referenced products limit how broadly the current notebook results can be generalized.

## Model Development

The repository contains these notebooks:

| Notebook / approach | What the code does |
|---|---|
| `Brightness_Saturation_Threshold.ipynb` | Builds a cloud mask from brightness (maximum RGB channel) and saturation thresholds; includes a threshold-tuning routine and mask-evaluation functions. |
| `Dark-channel prior.ipynb` | Computes a local dark-channel value and thresholds it to produce a cloud mask; processes imagery in tiles and aligns output with the reference mask. |
| `HOT-style.ipynb` | Fits a clear-sky relationship between red and blue values, then thresholds the blue-excess score to identify candidate clouds. |
| `CloudSEN12.ipynb` | Loads the pretrained `dtacs4bands` CloudSEN12 model and applies it to WorldView-3 NIR/R/G/B inputs. |
| `SAM.ipynb` | Runs the pretrained Segment Anything `vit_b` model on image tiles and combines its automatic region proposals into a union mask. The notebook does not add a cloud-specific classification step to those generic proposals. |
| `September_deliverable.ipynb` | Downloads/reads Maxar visual imagery and cloud masks and saves image tiles for inspection. |

The classical notebooks use tile-based processing to handle large GeoTIFFs. The SAM notebook uses 1,024 × 1,024 pixel tiles. The repository does not document a train/validation split or model fine-tuning procedure; the pretrained-model notebooks use pretrained weights.

## Results and Key Findings

The table combines metrics saved in notebook outputs with values from the team's findings screenshots. These are reported results for the evaluated scenes/configurations; the repository does not provide a complete, controlled multi-scene benchmark.

| Method | Precision | Recall | F1 | IoU | Accuracy |
|---|---:|---:|---:|---:|---:|
| Brightness/saturation threshold | 0.9903 | 0.6430 | 0.7797 | 0.6390 | Not reported |
| Dark-channel prior | 0.9986 | 0.5037 | 0.6696 | 0.5033 | 0.6870 |
| HOT-style, threshold 20 | 0.4128 | 0.1886 | 0.2589 | 0.1487 | 0.3200 |
| CloudSEN12 | 0.9994 | 0.8935 | 0.9435 | 0.8930 | Not reported |

The findings screenshots describe both the brightness/saturation method and CloudSEN12 as more conservative than the Maxar cloud mask. The dark-channel notebook notes that the method can miss cloud edges and may classify bright non-cloud surfaces, such as sand, as clouds. The HOT-style notebook notes false positives over water and bright surfaces such as sand.

The brightness/saturation and CloudSEN12 metric values above came from findings screenshots supplied by the team; those values were not present in the uploaded notebook outputs. The SAM notebook generates region proposals and a union mask, but does not report cloud-segmentation metrics.

## Next Steps

- Run and record the brightness/saturation and CloudSEN12 evaluations against the same reference masks used for the other methods.
- Add a cloud-specific selection method and evaluation for SAM proposals before treating them as cloud predictions.
- Evaluate every method on a shared set of scenes and report the scene, threshold settings, valid-pixel handling, and metrics for each run.
- Test whether parameters tuned on one scene transfer to other events and identify errors involving thin cloud, smoke, water, and bright land surfaces.
- Add a documented environment with pinned package versions and complete the team roster, license, and acknowledgements.

## References

- [Challenge Project Overview](Challenge-Project-Overview.md) — project scope, organization, dataset source, and program context.
- [Maxar Open Data catalog](https://radiantearth.github.io/stac-browser/#/external/maxar-opendata.s3.amazonaws.com/events/catalog.json) — imagery source referenced by the project overview.
- [Segment Anything repository](https://github.com/facebookresearch/segment-anything) — installation source referenced by the SAM notebook.

## Acknowledgements

Thank you to Nicholas LaVigne, Challenge Advisor, and Pradumna Gautam (@Pradumnapradumna-gautam), AI Studio Coach, for their guidance and support.
