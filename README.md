# Titanic Survival Prediction (EDA & Machine Learning)

An end-to-end data science project analyzing passenger survival patterns on the Titanic and building classification models to predict survival.

## Project Workflow
1. **Data Cleaning:** Handled missing values in `age` using median imputation and encoded categorical features (`sex`).
2. **Exploratory Data Analysis (EDA):** Visualized survival rates across passenger classes and gender using `seaborn` and `matplotlib`.
3. **Feature Engineering:** Created a `family_size` feature combining `sibsp` and `parch`.
4. **Modeling & Evaluation:** Trained and compared **Logistic Regression** and **Random Forest** classifiers using `scikit-learn`.

## Key Results
- Female passengers and 1st-class passengers had significantly higher survival rates.
- Both **Logistic Regression** and **Random Forest** achieved **80.4% test accuracy**.

## Tools Used
- Python, Pandas, Matplotlib, Seaborn, Scikit-Learn, Google Colab
