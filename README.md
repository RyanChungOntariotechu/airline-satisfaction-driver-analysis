# Customer Satisfaction Analysis in the Airline Industry

**Ontario Tech University | MBAI 5300G – Programming and Data Processing | Topic 9**

## Project Overview
This project uses Python and the Invistico Airline dataset to examine passenger satisfaction, compare airline services and travel classes, and identify areas for improvement. The notebook includes data cleaning, charts, correlation analysis, Logistic Regression, Gradient Boosting and SHAP visualizations.

## Requirements
Python 3.x, Jupyter Notebook, and:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- shap

Install the required packages:
```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn shap notebook
```

## How to Run the Code
1. Download `Invistico_Airline.csv` from [Kaggle](https://www.kaggle.com/datasets/sjleshrac/airlines-customer-satisfaction) and place it in the same folder as `Airline_Data.ipynb`.
2. Open `Airline_Data.ipynb` in Jupyter Notebook and run all cells in order.
3. The notebook saves `Invistico_Airline_clean.csv` and displays the analysis results.

## Outputs Generated
- Cleaned passenger dataset
- Service-rating histograms and travel-class distribution chart
- Passenger satisfaction percentages and average service ratings
- Satisfaction by travel class and correlation charts
- Logistic Regression and Gradient Boosting evaluation, including confusion matrices
- SHAP visualizations and recommendations

## Team Contributions
| Task | Group member |
| --- | --- |
| Data sourcing | All members |
| Research questions development | All members |
| Data loading, exploration and cleaning | Gbadeyan Jewel Jaiyeola, Ryan Chung 
| Q1: Overall passenger satisfaction | Gbadeyan Jewel Jaiyeola, Ryan Chung|
| Exploring distributions | Valerie Mafany Ndeley | Ryan Chung, Ryan Chung|
| Q2: Service ratings | Diana Otieno, Ryan Chung|
| Q3: Satisfaction by class | Diana Otieno, Ryan Chung | 
| Q4: Correlations and predictive models, Ryan Chung |
| Q5: Recommendations | Ryan Chung |
| Project report | All members |
| README documentation | Gbadeyan Jewel Jaiyeola |

## References
- [Invistico Airline dataset – Kaggle](https://www.kaggle.com/datasets/sjleshrac/airlines-customer-satisfaction)
- [Scikit-learn documentation](https://scikit-learn.org/stable/)
- [SHAP documentation](https://shap.readthedocs.io/)

## Notes
This README accompanies the Jupyter Notebook, original dataset, cleaned dataset and analysis code. Keep the original CSV in the same folder as the notebook. Zero service ratings were treated as missing values; this is an analytical assumption.
