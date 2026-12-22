# 3D U-Net for brain tumor segmentation

A volumetric U-Net in MONAI, trained with five-fold cross-validation on multimodal brain MRI and evaluated case
by case.

[Report](report-BraTS2020.pdf) · [Project page](https://anirudhnbharadwaj.vercel.app/projects/unet3d-brats)

<p align="center">
  <img src="output/prediction_fold0.png" alt="Predicted tumor segmentation beside the ground truth, fold 0" width="820" />
</p>

## Results

The average best whole tumor Dice across the five folds is **0.6181**. Per-case means over 64 validation cases:

| Region | Dice |
|---|---:|
| Whole tumor | **0.634** |
| Enhancing tumor | 0.452 |
| Tumor core | 0.447 |

Whole tumor HD95 is **8.85**, and individual cases reach a Dice of 0.84. Per-case scores are in
[`output/results_table.csv`](output/results_table.csv), and they show the spread that a single average hides.

| Dice across folds | HD95 across folds |
|---|---|
| ![Dice for each region across folds](output/dice_UNet3D.png) | ![HD95 for each region across folds](output/hd95_UNet3D.png) |

## Method

- **Input:** FLAIR, T1w, T1gd and T2w volumes, with rotations, flips and additive noise as augmentation.
- **Model:** a 3D U-Net implemented in MONAI, with a cyclic learning rate schedule.
- **Evaluation:** Dice and HD95 for enhancing tumor, tumor core and whole tumor, per case and per fold.

## Running it

```bash
pip install -r requirements.txt
python src/main.py --config config/hyperparams.json
```

Download `Task01_BrainTumour` from the
[dataset folder](https://drive.google.com/drive/folders/1HqEgzS8BV2c7xYNrZdEAnrHk7osJJ--2), then set `data_path`
and `output_path` in `config/hyperparams.json`. On a SLURM cluster, submit `run_braTS.slurm`.
`src/run_optuna.py` runs the hyperparameter search.

| Path | Contents |
|---|---|
| `src/models.py` | The 3D U-Net |
| `src/data.py` | Loading, preprocessing and augmentation |
| `src/main.py` | Training, cross-validation and evaluation |
| `src/utils.py` | Metrics and visualization |
| `output/` | Plots, predictions, per-case results and TensorBoard logs |

Course project for CAP 5516 Medical Image Computing, University of Central Florida, 2025.
