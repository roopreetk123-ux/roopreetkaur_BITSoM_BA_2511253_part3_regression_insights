# Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

The objective of this project was to identify the factors that are most strongly associated with monthly sales performance across retail stores. The analysis was conducted to help leadership make better decisions regarding marketing investments, inventory management, store operations, and customer growth strategies.

---

## Dataset Description

The dataset contains monthly performance information for multiple retail stores.

### Key Variables

**Dependent Variable**

* monthly_sales

**Independent Variables**

* marketing_spend
* footfall
* inventory_availability_pct
* avg_discount_pct
* customer_rating
* staff_count
* competitor_distance_km
* holiday_flag
* store_type
* region

---

## Data Preparation

The dataset was reviewed and prepared for regression analysis.

The following steps were performed:

* Checked the dataset structure.
* Prepared numerical variables for regression.
* Created dummy variables for categorical variables.
* Preserved the original dataset in a separate sheet.
* Created a regression-ready dataset.

---

## Dummy Variable Approach

Store Type was converted into dummy variables.

The following dummy variables were created:

* Residential Dummy
* High Street Dummy
* Airport Dummy

Reference Category:

* Mall

The reference category was excluded to avoid the dummy variable trap and multicollinearity issues.

---

## Regression Approach

Three regression models were developed.

### Model 1

Dependent Variable:

* Monthly Sales

Independent Variable:

* Marketing Spend

Results:

* R-Squared = 0.1672

---

### Model 2

Dependent Variable:

* Monthly Sales

Independent Variable:

* Footfall

Results:

* R-Squared = 0.7363

---

### Model 3 (Multiple Regression)

Dependent Variable:

* Monthly Sales

Independent Variables:

* Marketing Spend
* Footfall
* Inventory Availability Percentage
* Residential Dummy

Results:

* R-Squared = 0.8158
* Adjusted R-Squared = 0.8134

---

## Model Comparison Summary

Model 1 showed that marketing spend has a positive relationship with monthly sales but explained only a limited amount of variation.

Model 2 demonstrated that footfall is a strong predictor of monthly sales and explained a substantial proportion of sales variation.

Model 3 achieved the highest explanatory power and provided the best overall performance by combining multiple business drivers.

---

## Final Model Selected

The Multiple Regression Model was selected as the final model because it achieved the highest R-Squared value (0.8158) and explained approximately 81.58% of the variation in monthly sales.

---

## Business Recommendation

The analysis suggests that leadership should focus on:

* Increasing customer footfall.
* Maintaining high inventory availability.
* Continuing effective marketing investments.
* Monitoring the performance of Residential stores.

Footfall was identified as the strongest predictor of monthly sales.

---

## Assumptions and Limitations

* Regression analysis identifies associations but does not prove causation.
* Results are based on historical data.
* External factors such as competition, weather, economic conditions, and local market trends may influence sales.
* The model may not capture every factor affecting store performance.

---

## Screenshots Included

The repository contains the following screenshots:

* simple_regression_output.png
* multiple_regression_output.png
* residuals_preview.png
* model_comparison_preview.png

These screenshots provide evidence of the regression analysis and model evaluation process.

---

## Repository Contents

* Original dataset
* Regression workbook
* Model comparison analysis
* Residual analysis
* Regression summary
* Model equations
* Final recommendation
* Supporting screenshots

This project demonstrates the use of regression analysis to generate business insights and support data-driven decision making.
