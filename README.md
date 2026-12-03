# Can Simple Measurements Help Predict Body Fat?

**Sanjit Subhash | STAT 4110**

This project uses R to explore how well simple body measurements
can predict body fat percentage. It compares three regression
models and checks how well they predict observations left out
during model fitting.

## Dataset

The provided dataset, `fat.dat.txt`, contains 252 men and 19
variables. These include age, weight, height, body fat estimates,
and measurements around different parts of the body.

The outcome used in this analysis is body fat percentage
calculated using Brozek's equation.

The data were supplied by Dr. A. Garth Fisher at Brigham Young
University. The assignment documentation is titled
*Fitting Percentage of Body Fat to Simple Body Measurements*.

## What the Code Does

1. Loads the data and names the columns.
2. Checks the data size, missing values, and summary statistics.
3. Keeps a copy of the original data.
4. Updates case 42's height from 29.5 to 69.5 inches, following
   the suggestion in the dataset notes, and recalculates BMI.
5. Creates a body fat histogram and an abdomen-versus-body-fat
   scatterplot.
6. Fits three linear regression models.
7. Checks diagnostic plots and influential observations.
8. Compares model coefficients with and without case 39.
9. Compares prediction errors using 10-fold cross-validation.

The height update is treated as an assumed correction.

## Models Compared

| Model | Predictors |
|---|---|
| Model 1 | Abdomen circumference |
| Model 2 | Abdomen circumference, weight, age |
| Model 3 | Abdomen circumference, weight, age, height, neck, wrist |

Density, the alternative body fat estimate, and fat-free weight
were excluded as predictors because they are mathematically
linked to the outcome.

## How to Run

Only base R is needed. No extra packages are required.

1. Download the R script and the provided `fat.dat.txt` dataset.
2. Open `Subhash_Sanjit.R` in RStudio.
3. Change the dataset path in `read.table()` to match where
   the file is saved on your computer.
4. Run the script from top to bottom.

For example, if the dataset is in your current working directory,
use `"fat.dat.txt"` as the file path in the existing loading code.
Keep the column names and other loading arguments unchanged.

The script displays tables in the console and graphs in the
Plots pane or inline notebook output.

Cross-validation uses `set.seed(4110)` so the fold assignment
can be reproduced with the same R random-number settings.

## Main Results

Average body fat was 18.94%. Abdomen circumference had a strong
positive correlation with body fat, at about 0.814.

All three models used the same 10 cross-validation folds.

| Model | CV RMSE | CV MAE |
|---|---:|---:|
| Abdomen only | 4.54 | 3.65 |
| Abdomen, weight, and age | 4.15 | 3.39 |
| Six predictors | 4.18 | 3.39 |

RMSE means root mean squared error. MAE means mean absolute
error. Both are measured in body fat percentage points, and
lower values mean better predictions.

The abdomen, weight, and age model was selected because it had
the lowest errors and used fewer predictors than the six-predictor
model. The difference between those two models was small.

The selected model explained about 71.9% of the variation in
body fat in the full dataset. Its cross-validated average
absolute error was about 3.39 percentage points.

Abdomen and weight were statistically significant after
accounting for the other predictors. Age was not
(p = 0.707), so this analysis does not establish that age
itself improved prediction.

## Limitations

- The dataset includes only men.
- The height correction for case 42 is an assumption based
  on the dataset documentation.
- Diagnostic plots showed some curvature and uneven residual
  spread.
- Case 39 was influential. Removing it gave fairly similar
  coefficients in the selected model, so it was retained.
- Cross-validation gives an internal estimate of prediction
  performance. Separate data would be needed to check
  performance in other populations.
- These relationships do not prove cause and effect.

## Takeaway

Simple body measurements helped estimate body fat, but the
predictions were still approximate. Adding more measurements
did not necessarily lead to better predictions in this comparison.