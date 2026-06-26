# Model Equations

## Simple Regression Model 1

Monthly Sales = 560777.35 + 2.1296(Marketing Spend)

### Interpretation

For every additional unit spent on marketing, monthly sales increase by approximately 2.13 units on average.

---

## Simple Regression Model 2

Monthly Sales = 446410.58 + 35.678(Footfall)

### Interpretation

For every additional customer visit, monthly sales increase by approximately 35.68 units on average.

---

## Multiple Regression Model

Monthly Sales =
134204.31

* 1.1787(Marketing Spend)
* 33.9559(Footfall)
* 2996.7265(Inventory Availability %)

- 23712.3862(Residential Dummy)

### Coefficient Interpretation

Marketing Spend:
A higher marketing budget is associated with higher sales.

Footfall:
Higher customer traffic is strongly associated with increased sales.

Inventory Availability:
Stores with better inventory availability tend to achieve higher sales.

Residential Dummy:
Residential stores tend to generate lower sales compared with the reference category.

---

## Dummy Variable Explanation

Dummy variables were created for store type.

Reference Category: Mall

Residential Dummy:

* Residential Store = 1
* Other Store Types = 0

The coefficient shows the difference in expected sales compared with Mall stores.

---

## Final Model Selected

The Multiple Regression Model was selected because it achieved the highest R-Squared value (0.8158) and explains the largest proportion of variation in monthly sales.
