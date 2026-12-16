readme_text = """# AI-Based Sales Prediction

This project uses Python and machine learning in Jupyter Notebook to forecast daily sales (`Total_Sales`) and demand (`Units_Sold`) from historical retail/e-commerce data.

## Dataset (`ai_sales_prediction_dataset.csv`)
Contains **500 daily records** with:
- **Features:** `Date` (with engineered `Month`, `DayOfWeek`, `IsWeekend`, and lagged `Rolling_7d_Sales_Mean`), `Product_Category`, `Region`, `Customer_Segment`, `Unit_Price`, `Discount_Rate`, `Marketing_Spend`, and `Is_Holiday`
- **Targets:** `Total_Sales` and `Units_Sold`

## Models Tested
- **Linear Regression**
- **Random Forest Regressor** (also used for `Units_Sold`)
- **Gradient Boosting Regressor** (used for feature importance, error inspection, and saving with `joblib`)

## Evaluation Metrics
- **MAE (Mean Absolute Error):** Average absolute prediction error
- **RMSE (Root Mean Squared Error):** Penalizes larger errors more heavily
- **R² Score:** Proportion of variance in sales explained by the model
- **5-Fold Cross-Validation:** Evaluates average score and consistency across 5 splits
"""

with open("README.md", "w", encoding="utf-8") as f:
    f.write(readme_text.strip() + "\n")

print("Saved README.md!")
