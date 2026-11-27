# How Early Can I Predict In-Hospital Mortality?

**Comparing 6-, 12-, 24-, and 48-Hour ICU Observation Windows**

## Team Member

Siyu Gong

## 1. Clinical Question

Early prediction of in-hospital mortality may help clinicians identify high-risk ICU patients earlier. However, a shorter observation window provides less information, so the prediction may be less accurate. A longer observation window provides more information, but clinicians need to wait longer before getting the prediction. This project will study the trade-off between prediction time and model performance.

My main question is: **How much predictive performance is lost when I use the first 6, 12, or 24 hours of ICU data instead of the first 48 hours?** I will evaluate both discrimination and calibration. I will also compare regularized logistic regression and tree-based models to see whether observation time affects their performance differently.

This project builds on the checkpoint analysis and focuses on comparing different prediction times. I will use the same evaluation framework for all four time windows and use the 48-hour results as the reference.

## 2. Dataset, Cohort, and Outcome

I will use the [PhysioNet/CinC Challenge 2012 dataset](https://physionet.org/content/challenge-2012/1.0.0/), released under the Open Data Commons Attribution License v1.0 (ODC-BY). The primary analysis will use set-a, containing 4,000 ICU stay records.

The cohort consists of patients with ICU stays of at least 48 hours. The outcome is **in-hospital mortality**, obtained from the accompanying outcome file. The same eligible records will be used across all four observation windows. Patients will not be excluded simply because early measurements are missing.

Because all included patients stayed in the ICU for at least 48 hours, the early-window results will not directly apply to all patients present at 6 or 12 hours, including those who die or leave the ICU before 48 hours.

## 3. Analysis and Validation Design

I will first summarize patient characteristics, mortality rate, and missing data. I will compare the proportion of missing data and the number of measurements across the four time windows to see how much information is available at each prediction time.

For each window, I will only use measurements collected up to the prediction time to create features. I will use the same feature definitions for all four windows. These features will include admission characteristics and the mean, minimum, maximum, last observed value, number of measurements, and missingness indicators for clinical variables, together with a ventilation-documentation indicator.

I will compare **Elastic Net logistic regression** and **gradient-boosted trees**. I will fill missing numerical predictors with the mean and categorical predictors with the mode, followed by one-hot encoding. I will also standardize predictors for logistic regression. All preprocessing steps that learn from data will use only the training folds.

I will use stratified nested cross-validation on set-a, with five outer folds to evaluate performance and three inner folds to select hyperparameters. I will use the same fold assignments for all time windows and model types. I will tune each time window separately but follow the same search procedure. This will help me compare the models fairly and avoid data leakage.

I will mainly evaluate performance using **AUROC, calibration plots, and Brier score**. I will also examine precision-recall curves and average precision. I will show how performance changes with observation time and compare each earlier window with the 48-hour window.

I will estimate uncertainty in the AUROC differences using **2,000 paired bootstrap samples of patients' out-of-fold predictions**. Each sample will use the same patients across windows and models. I will report earlier-minus-48h AUROC differences and 95% confidence intervals. These intervals will use fixed predictions and will not include uncertainty from retraining or tuning.

I will also compare the two models within each window using paired AUROC differences and approximate two-sided tests, with Holm correction across the four model comparisons.

I will use SAPS-I and SOFA as clinical benchmarks. I will compare them only with the 24-hour and 48-hour models. Each comparison will use the same patients with an available score. 

## 4. Expected Findings and Interpretation

I hypothesize that longer observation windows will generally improve predictive performance, but with diminishing gains. In particular, 24-hour predictions may approach the performance of 48-hour predictions. These are hypotheses rather than assumed results.

I will interpret performance differences alongside changes in missingness and measurement availability and quantify the predictive cost of earlier assessment. I will discuss which prediction time a clinician might prefer, weighing the loss in performance against the opportunity for earlier review or action.


## AI Assistance Disclosure

I used AI to help check data quality, identify implausible values in the raw data, and write code loops for fitting models or other purposes.

AI reduced my coding workload, allowing me to take on more model comparisons. However, as a task becomes more complex, I find it harder to follow the framework suggested by AI. Relying too heavily on that framework can make it difficult to maintain a clear analytical workflow and develop a deeper understanding of the methods and results.


## Reference

Silva I, Moody G, Scott DJ, Celi LA, Mark RG. Predicting in-hospital mortality of ICU patients: The PhysioNet/Computing in Cardiology Challenge 2012. *Computing in Cardiology*. 2012;39:245–248. [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC3965265/).
