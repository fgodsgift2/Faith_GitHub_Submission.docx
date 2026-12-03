Predicting Climate-Sensitive Deaths in Eastern Uganda
End-to-end machine learning project (Data Science and Machine Learning course). The task is to predict whether a recorded death is climate-sensitive (is_climate_sensitive = 1) from demographic, location, time and climate variables.
Contents
File
Description
Climate_Sensitive_Mortality_Model.ipynb
Full analysis: data checks, EDA, feature engineering, model comparison, tuning, evaluation, interpretation, findings
predictions.csv
Predictions for Test.csv: label at 0.50 threshold, label at balanced threshold, and probability
data/
Train.csv, Test.csv and the two data dictionaries
requirements.txt
Python packages
How to run
pip install -r requirements.txt
jupyter notebook Climate_Sensitive_Mortality_Model.ipynb
Run all cells. The notebook looks for the data in data/. It takes a few minutes (hyperparameter search is the slowest step).
Approach
