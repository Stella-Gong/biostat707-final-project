# How early can I predict the risk of in-hospital mortality?

BIOSTAT707 Final Project
Siyu Gong
sole project

1. Project Introduction 
 
I used PhysioNet/CinC 2012 set A to compare how well the ICU data at the previous 6, 12, 24 and 48 hours could predict in-hospital mortality. My main question is: Compared with waiting for 48 hours, how much prediction performance will be lost in advance prediction?

## 2. Data and Methods

The data came from the [PhysioNet/CinC Challenge 2012](https://physionet.org/content/challenge-2012/1.0.0/), released under the ODC-BY 1.0 license. Set A contains 4,000 patients, including 554 in-hospital deaths (13.85%). All patients stayed in the ICU for at least 48 hours.

I treated negative values, nonfinite values, values outside predefined ranges, and invalid category codes as missing. For each observation window, I used only records available up to that time to construct 222 predictors. These included admission characteristics, the mean, minimum, maximum, last value, measurement count, and missingness indicator for clinical variables, plus an indicator of documented mechanical ventilation.

I compared Elastic Net logistic regression and gradient-boosted trees (GBT). I used mean imputation for numerical variables and mode imputation with one-hot encoding for categorical variables. I also standardized predictors for Elastic Net. All preprocessing steps that learned parameters were fitted within the training folds.

I used stratified nested cross-validation, with five outer folds to generate out-of-fold (OOF) predictions and three inner folds to select hyperparameters based on log loss. All models and observation windows used the same outer splits and a fixed random seed.

## 3. Notebook content

- Compare missingness and available measurement counts across the four observation windows.
- Evaluate predictive performance using AUROC, AP, Brier score, log loss, ROC/PR curves, and calibration plots.
- Use 2,000 paired patient-level bootstrap samples to estimate confidence intervals for AUROC differences between earlier windows and 48h.
- Compare GBT with Elastic Net within each window and apply Holm correction to the four model-comparison p-values.
- Compare the 24h and 48h models with SAPS-I and SOFA using the same patients with an available score for each comparison. 
- Use SHAP to explain feature contributions in Elastic Net.
- Compare overlap among the top-20 highest-risk patients across windows and show their observed in-hospital mortality outcomes.
- Plot OOF decision curves over risk thresholds of 5%–50%, comparing the models with reviewing all patients and reviewing no patients, without selecting an optimal threshold.

All analysis and plotting code is included in `Final_project.ipynb`.

## 4. main results and my choice

As the observation window gets longer, both models predict better overall. Elastic Net's AUROC rises from 0.7623 at 6h to 0.8429 at 48h. GBT's rises from 0.7738 to 0.8504. The grouped calibration curves stay close to the diagonal overall, but they don't clearly improve with longer windows.

I chose the 24h GBT as the preferred model for this project. It balances early prediction against predictive performance. It has an AUROC of 0.8194, an AP of 0.4483, and a Brier score of 0.0968. Of the 20 patients with the highest predicted risk, 19 died in the hospital.

## 5. file

| File or folder | Contents |
|---|---|
| `Final_project.ipynb` | Full code, figures, results, discussion, and AI use statement |
| `Final_project.html` | Exported notebook |
| `pixi.toml`, `pixi.lock` | Reproducible environment and task setup |
| `requirements.txt` | Python dependencies and versions |
| `data/` | Raw data |
| `output/` | Analysis outputs |
| `run.log` | Saved run log |


## 6. how to run

Run the following commands from the project directory:

```bash
pixi install --locked
pixi run --locked lab
```

Open `Final_project.ipynb` in JupyterLab and select the Python 3 kernel. Run the cells in order for the complete analysis.

To rerun all analyses, save notebook outputs, and export HTML:

```bash
pixi run --locked final-project
```

This retrains all models. The previous model-training run took approximately 23 minutes; total runtime depends on the computer.

To export the notebook’s saved results to HTML without retraining:

```bash
pixi run --locked export-html
```

## 7. Limitations

All patients stayed in the ICU for at least 48 hours, so the results may not apply to patients who died or left the ICU earlier. At an early prediction time, it is also unknown whether a patient will meet this condition.

I performed internal validation on set A only and had previously explored this dataset. Nested cross-validation cannot remove all bias from repeated research choices.

Mean and mode imputation do not account for imputation uncertainty, and summary features lose details about changes over time.

## 8. AI Use Statement

I used AI to help check data quality, identify implausible values in the raw data, and write code loops for tasks such as model fitting.

AI reduced my coding workload, allowing me to compare more models and results. However, as tasks became more complex, I found it harder to follow the analytical frameworks suggested by AI. Relying too heavily on these frameworks could make it difficult for me to maintain a clear analytical workflow and develop a deeper understanding of the methods and results.