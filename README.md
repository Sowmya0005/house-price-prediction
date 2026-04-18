# house-price-prediction
ML project to predict house prices using Linear Regression
#  House Price Prediction

##  Project Overview
A Machine Learning project that predicts house prices
based on various features like area, bedrooms, 
bathrooms etc. using Linear Regression.

##  Technologies Used
- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook

##  Dataset
- Source: Kaggle Housing Prices Dataset
- 545 rows and 13 columns

##  Steps Performed
1. Loaded and explored dataset
2. Checked and cleaned missing values
3. Visualized Area vs Price relationship
4. Trained Linear Regression model
5. Evaluated model with R² Score: 0.65
6. Predicted new house prices

##  Model Performance
| Metric | Score |
|--------|-------|
| R² Score | 0.65 |
| RMSE | 1,324,506.96 |

##  Screenshots
### Area vs Price
![graph1](screenshots/area_vs_price.png)

### Actual vs Predicted
![graph2](screenshots/actual_vs_predicted.png)

##  How to Run
1. Clone this repository
2. Install requirements:
pip install pandas numpy scikit-learn 
matplotlib seaborn
3. Open house_price.ipynb in Jupyter
4. Run all cells