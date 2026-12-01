## Real Estate Price Prediction
This project explores how machine learning can estimate residential property prices using details such as location, area, bedrooms, bathrooms, property type, and amenities.


## Project Files
- RealEstatePricePrediction.ipynb — explores the data, prepares it, trains models, and evaluates predictions.
- Real_Estate_Price_Prediction_Raw_Dataset.xlsx — the property dataset used in the analysis.

- 
## What’s Included
- Exploratory analysis of property prices and their relationship to property features
- Data checks and cleaning, including inconsistent category labels
- Feature engineering, including area per bedroom and floor ratio
- Comparison of a baseline model, Linear Regression, Decision Tree, and Random Forest
- Random Forest hyperparameter tuning and feature importance analysis

- 
## Results
The initial Random Forest model performed best in the model comparison, with an R² score of 0.868 and a mean absolute error of ₹18.298 lakh. Hyperparameter tuning did not improve test-set performance, so the original Random Forest model was retained.

These results apply to this dataset and evaluation split; they are not a guarantee of accuracy for other properties or markets.


## Getting Started
1. Install Python and the libraries listed below.
2. Open RealEstatePricePrediction.ipynb in Jupyter Notebook or JupyterLab.
3. Make sure the Excel workbook is in the notebook’s working directory.
4. Run the notebook cells in order.

5. 
## Requirements
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- openpyxl
