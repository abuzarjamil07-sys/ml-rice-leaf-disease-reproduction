# Raisin Grains Classification - paper reproduction (AIC354)

Reproduction of: A. Bisri and M. Man, "Machine Learning Algorithms Based on Sampling Techniques for Raisin Grains Classification",
JOIV: International Journal on Informatics Visualization, vol. 7, no. 1, pp. 7-14, 2023. DOI: 10.30630/joiv.7.1.970

Author: Abuzar Jamil (FA24-BCS-124), COMSATS University Islamabad, Lahore Campus

## What it does
Trains Random Forest, Gradient Boosted Trees, Naive Bayes, Logistic Regression and a neural network on the UCI Raisin dataset
(900 samples, 7 features, 2 classes) with stratified and shuffled sampling at 40/30/20/10 % test sizes, repeats the experiment
over 10 seeds, and compares the results with the paper's Tables V and VI.

## Files
- `AIC354_Raisin_Reproduction.ipynb` - main notebook (run in Google Colab: Runtime > Run all)
- `Raisin_Dataset.xlsx` - dataset (UCI ID 850, https://archive.ics.uci.edu/dataset/850/raisin)
- `results_seed42.csv`, `results_10_seeds.csv` - all metrics from the runs
- `fig_*.png` - charts
- `requirements.txt` - libraries

## Main finding
Performance level of the paper is reproduced (accuracy about 80-90 %), but the advantage of shuffled sampling is only about 0.9 points
over 10 seeds and is not statistically significant (paired t-test p = 0.136).

## Dataset citation
Cinar, I., Koklu, M., Tasdemir, S. (2020). Raisin [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5660T
