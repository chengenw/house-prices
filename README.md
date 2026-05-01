# House Prices Prediction

Predict residential home prices using the Ames Housing dataset.

This project demonstrates an end-to-end machine learning workflow, including data preprocessing, feature engineering, model training, and evaluation.

**Result**: Top 9% on the Kaggle leaderboard (RMSE)

## Tools
- pandas, NumPy
- scikit-learn
- SciPy
- matplotlib, seaborn

## Models
- Lasso Regression
- ElasticNet
- Gradient Boosting Regressor
- LightGBM
- XGBoost
- Model ensembling

## Start the notebook
```
docker run --rm -p 8888:8888 -v E:/lab/kaggle:/home/jovyan/work -v E:/lab/kaggle/.kaggle/kaggle.json:/home/jovyan/.kaggle/kaggle.json kaggle-notebook
```