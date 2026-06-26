# Model Comparison

## Model 1: Marketing Spend

* Dependent Variable: Monthly Sales
* Independent Variable: Marketing Spend
* R-Squared: 0.1672
* Coefficient: 2.1296
* P-Value: 2.48E-14

### Interpretation

Marketing spend has a positive relationship with monthly sales. However, the model explains only 16.72% of the variation in sales, which means many other factors also influence sales performance.

---

## Model 2: Footfall

* Dependent Variable: Monthly Sales
* Independent Variable: Footfall
* R-Squared: 0.7363
* Coefficient: 35.6780
* P-Value: 4.75E-94

### Interpretation

Footfall is a very strong predictor of monthly sales. The model explains 73.63% of sales variation. Stores with higher customer traffic generally achieve higher sales.

---

## Model 3: Multiple Regression

* Dependent Variable: Monthly Sales
* Independent Variables:

  * Marketing Spend
  * Footfall
  * Inventory Availability Percentage
  * Residential Dummy Variable
* R-Squared: 0.8158
* Adjusted R-Squared: 0.8134

### Interpretation

The multiple regression model provides the best performance among all models. It explains 81.58% of the variation in monthly sales. All included variables were statistically significant and contributed useful information to the model.

---

## Final Model Selection

The Multiple Regression Model was selected as the final model because it has the highest R-Squared value and provides the most complete explanation of sales performance.

## Limitations

* Regression identifies association, not causation.
* External factors such as economic conditions, local competition, and customer preferences may also affect sales.
* Results are based on historical data and may not perfectly predict future outcomes.
