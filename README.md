# Does entanglement help angle-encoded variational quantum classifiers on medical images?

Code and result tables for the paper *"Does entanglement help angle-encoded variational quantum classifiers on
medical images? A controlled study of accuracy, site shift, calibrated uncertainty and noise"*. The manuscript is in
preparation; this README will be updated with the reference once it is published.

Thirteen public medical imaging datasets are encoded once by a frozen DINOv2-B backbone, projected to eight angles on
training rows only, and classified by 8-qubit circuits with and without CNOT gates, with fixed or trainable input
scaling, and by classical heads matched in parameter count or in function class. Every head gets the same splits,
tuning budget and five seeds. Circuits are simulated exactly with a PyTorch state-vector simulator that each
notebook checks against PennyLane (and Qiskit in notebook 06) before any long run.

## Notebooks

Run in this order. Each notebook reads the output folder of the ones before it; the paths are set in its first cell.

| Notebook | What it does |
|---|---|
| `01_features.ipynb` | Downloads the datasets, builds patient-grouped splits and site labels, extracts frozen features |
| `02_heads.ipynb` | Simulator and heads, checked against PennyLane; first comparison |
| `03_rq1_tuning_seeds.ipynb` | Equal-budget tuning, five seeds, shuffled labels (two heads), width sweep, backbone ablation |
| `03b_rq1_depth_surrogates.ipynb` | Depth 2/4/8 and Fourier surrogates against qubit count |
| `04_rq1_rq2_edge_reup_loso.ipynb`, `04b_continue_two_gpus.ipynb` | Grid-edge rule, re-uploading circuits, full-feature reference, leave-one-site-out (04b runs the same jobs on two GPUs) |
| `05_rq3_calibration_conformal.ipynb` | ECE, temperature scaling, split conformal prediction in distribution and under shift |
| `05b_rq3_trainable_scale.ipynb` | Calibration and conformal sets for the trainable-scale circuits |
| `06_rq4_shot_device_noise.ipynb` | Finite shots and the IBM Heron r2 (`FakeKingston`) noise model in Qiskit Aer |
| `06b_rq4_trainable_scale.ipynb` | Shots and device noise for the trainable-scale circuits |
| `06c_rq4_device_noise_three_seeds.ipynb` | Device noise (`FakeKingston`) for the fixed- and trainable-scale circuits on 1,000 test images per dataset and seeds 0–2; reuses the trained models of 06 and 06b and checks that it reproduces their exact predictions. The device-noise results in the paper come from this notebook |
| `07_layout_variants_diagnostics.ipynb` | Final rotation layer, trainable scaling, re-uploading diagnostics, shot-noise mechanism |
| `08_dressed_circuits_64_inputs.ipynb` | Dressed circuits reading 64 inputs, with matched classical heads |
| `08b_ts_control_and_bottleneck_v2.ipynb` | Trainable-scale product-state control and bottleneck checks |
| `09_ts_sites_reup.ipynb` | Trainable-scale circuits on unseen sites; trainable-scale re-uploading |
| `10_more_datasets_v2.ipynb` | Four further MedMNIST datasets (13 in total) |
| `11_fixed_scale_and_patience.ipynb` | Fixed input scales c = 0.5 and 0.25; re-uploading with patience 100 |
| `12_scale_and_parity.ipynb` | Scale comparison on all 13 datasets at 2 and 8 layers; parity positive control |
| `13_controls_all_heads_v2.ipynb` | Graded linear-plus-parity control; shuffled labels for all 12 heads; backbone ablation with the six-value grid |
| `14_small_scales_linearity.ipynb` | Fixed input scales c = 0.125 and 0.0625; linearity of each trained circuit in its inputs; all equivalence tests from unrounded values at margins of 0.005, 0.01 and 0.02 |
| `15_raw_pixel_headroom.ipynb` | Raw 28-pixel inputs for the eight MedMNIST datasets (same rows and splits): does the entanglement gap grow when the inputs leave more room for a nonlinear model? |
| `16_raw_pixels_13_datasets.ipynb` | Raw pixels for all 13 datasets (28 × 28, bicubic, same rows and splits; Camelyon17 read from the packed copy that notebook 01 writes): entanglement gap and perceptron gain against nonlinear headroom. Extends notebook 15, whose runs it reuses |
| `17_ham10000_sources.ipynb` | HAM10000 split into its four source collections (Rosendahl, ViDIR Modern, ViDIR MoleMax, Vienna Dias) and added to the leave-one-site-out analysis, giving 14 source folds; lesions found in two collections go to the collection that holds most of their images |

`notebooks/versions/` holds earlier versions kept for the record (notebook 01 v4 with hash-based duplicate detection, replaced by the thumbnail-correlation version used for the paper; single-GPU notebook 04, notebook 05 v1/v2,
notebook 10 v1, notebook 13 v1, whose tables cell missed runs reused from earlier notebooks; v2 fixes that).

Every notebook runs self-tests (simulator against PennyLane, leakage checks, parameter counts) before its long runs
and stops if one fails. Runs are recorded in a ledger (`results.parquet`) keyed by a hash of their configuration, so
an interrupted session resumes without repeating finished runs. All runs used Kaggle notebooks with two T4 GPUs.

## Results

`results/` holds the CSV tables written by each notebook (`r04` = notebook 04, and so on), including the per-dataset
tables at two, four and eight layers, depth means and width sweeps that are not printed in the paper, and three
summary files: `equivalence_tests.csv` (bootstrap intervals and TOST), `rq2_sites_only.csv` (the 10 acquisition-site
folds of Camelyon17, CXR and the retina task) and `shot_budget_fit.csv` (shots needed for a 0.005 AUC loss). The 14-source
comparison, including the four HAM10000 sources, is in `r17/T17_comparisons.csv`, and the HAM10000 image-to-source map used
for it in `r17/T17_site_map.csv`.

## Data

All datasets are public and are downloaded from their original sources: Camelyon17 (WILDS), CheXpert and NIH
ChestX-ray14 (pleural effusion), Fitzpatrick17k, HAM10000, APTOS 2019, DDR and IDRiD (diabetic retinopathy grade),
and the MedMNIST v2 datasets. Their licences and terms of use apply; no images are redistributed here. Notebook 17 needs the HAM10000 metadata file
from the Harvard Dataverse deposit (doi:10.7910/DVN/DBW86T), which has the `dataset` column naming each image's source;
attach it to the notebook and set `QML_HAM_META` to its path. The Kaggle copy of the metadata lacks this column. Gated
backbones are read with a Hugging Face token stored as a Kaggle secret named `HF_TOKEN`, never in the code.

## Requirements

See `requirements.txt`. Notebook 06 also installs `qiskit`, `qiskit-aer` and `qiskit-ibm-runtime`; notebook 10
installs `medmnist`.

## Licence and citation

MIT (see `LICENSE`). If you use this code before the paper is published, please cite this repository.
