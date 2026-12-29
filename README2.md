# Box Office Estimator

A Jupyter notebook that estimates how much a film will gross at the US box office, using its budget, release season and whether it is a sequel. It uses linear regression and reports a typical range along with each estimate.

The notebook is named `BoxOfficeEstimator.ipynb`. The data it uses is US box office data, not Indian market data.

## How it works

1. **Warm-up:** compares three simple approaches on six well-known films (predicting the average, doubling the budget, and linear regression).
2. **Cleaning:** loads 3,201 films and keeps the 2,896 with a budget above $1M and US gross above zero.
3. **Features:** builds the inputs listed below.
4. **Training:** splits the data into 70% for training (2,027 films) and 30% for testing (869 films).
5. **Evaluation:** compares the model with two simpler methods.
6. **Estimation:** provides a function that returns an estimate and a typical range.

## Inputs used by the model

| Feature | Meaning |
|---|---|
| `budget_m` | Production budget in millions of US dollars |
| `summer` | 1 if released in May, June or July, otherwise 0 |
| `holiday` | 1 if released in November or December, otherwise 0 |
| `sequel` | 1 if the title looks like a sequel (for example "2" or "III"), otherwise 0 |

## Results

Mean absolute error (MAE) is the average size of a miss, so lower is better. R² shows how much of the variation in earnings is explained, where 1 is perfect.

| Method | MAE ($M) | R² |
|---|---|---|
| Always predict the training average | 43.79 | -0.001 |
| Hand-picked weights | 42.41 | 0.093 |
| Linear regression | 31.21 | 0.416 |

### What the model learned

Starting from a base of about $4.1M:

| Factor | Change in estimated gross |
|---|---|
| Each extra $1M of budget | +$0.98M |
| Summer release | +$22.2M |
| Holiday release | +$16.3M |
| Sequel | +$32.0M |

These are patterns in past data. They do not show that changing a release date or budget will cause the change in earnings.

### Accuracy by budget

| Budget | Test films | Typical miss ($M) | Median actual gross ($M) |
|---|---|---|---|
| Under $20M | 403 | 21.8 | 11.7 |
| $20M to under $60M | 297 | 30.9 | 34.1 |
| $60M and over | 169 | 54.3 | 97.1 |

## Getting started

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas, NumPy, scikit-learn

```bash
pip install pandas numpy scikit-learn notebook
```

### Data

Place `movies_project.csv` in the same folder as the notebook. It needs these columns:

- `Title`
- `Release_Date`
- `Production_Budget`
- `US_Gross`
- `MPAA_Rating` (present in the data, not used by the model)

### Run

```bash
jupyter notebook bookmyshowestimator.ipynb
```

Run the cells from top to bottom.

## Usage

```python
# A $100M film released in summer, not a sequel
pred, low, high = box_office_estimate(budget_m=100, summer=1)
# pred is about 124, with a typical range of about 70 to 178 ($M)
```

The range is the estimate plus or minus the typical miss for that budget group. It is a guide, not a guaranteed or statistical confidence interval.

## Where this project can be used

- **Learning and teaching:** a clear example of a full regression workflow, from baseline to evaluation.
- **Early planning:** a rough first estimate for a film before detailed forecasting is done.
- **Comparing scenarios:** seeing how estimates differ by budget, season or sequel status.
- **Benchmarking:** a simple baseline that more advanced models should beat.
- **Adapting to other markets:** the same steps can be applied to other data, such as Indian box office figures, after retraining and testing.

It should not be used on its own for investment, financing or distribution decisions.

## Limitations

- Estimates cover US box office gross only, not worldwide earnings.
- Large hits are badly underestimated. For example, Avatar earned about $760M against an estimate of $252M.
- Cast, director, genre, marketing spend, reviews and competition are not considered.
- Sequel detection relies on the title, so sequels without a number (such as The Dark Knight) are missed.
- Dollar values are not adjusted for inflation in the notebook.
- The typical ranges are calculated from the test data, so they have not been checked on separate, unseen films.

## Possible improvements

- Add genre, rating, cast and director information.
- Adjust budgets and earnings for inflation.
- Use a proper sequel or franchise field.
- Try other models, such as random forests or gradient boosting, or predict the logarithm of earnings.
- Use cross-validation for more reliable error estimates.
