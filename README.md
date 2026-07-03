# Student Performance Predictor

## Description

This project applies machine learning techniques to the UCI Student Performance dataset (Math subject) to predict students' final grades (G3). It walks through a complete data science pipeline — from data loading and exploratory analysis to preprocessing, model training, and visualization — all within a single Jupyter Notebook.

Two regression models are trained and compared: **Linear Regression** (as a baseline) and **Random Forest Regressor** (as an ensemble method). Both models target the G3 column (final period grade, 0–20 scale), and their performance is evaluated using MSE, RMSE, and R² Score. Feature importance analysis from the Random Forest model further highlights the top predictors of student success.

---

## Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Python 3.x | Core programming language |
| Jupyter Notebook | Interactive development environment |
| pandas | Data loading, cleaning, and manipulation |
| numpy | Numerical operations |
| matplotlib | Base plotting and chart saving |
| seaborn | Statistical visualizations (heatmap, etc.) |
| scikit-learn | Machine learning models and utilities |

**scikit-learn modules used:**
- `train_test_split`
- `LinearRegression`
- `RandomForestRegressor`
- `LabelEncoder`
- `mean_squared_error`
- `r2_score`

---

## Generated Charts

All 6 charts are automatically saved as PNG files in the project folder when the notebook is executed.

| File | Description |
|---|---|
| `grade_distribution.png` | Histogram showing the distribution of student final grades (G3) |
| `correlation_heatmap.png` | Heatmap of feature correlations using coolwarm colormap |
| `studytime_vs_grade.png` | Bar chart comparing average G3 by weekly study time category |
| `g2_vs_g3.png` | Scatter plot of second period grade (G2) vs final grade (G3) with trend line |
| `model_comparison.png` | Side-by-side R² score comparison of Linear Regression vs Random Forest |
| `feature_importance.png` | Horizontal bar chart of top 10 features affecting student performance |

---

## Model Results

| Model | MSE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | ~4.20 | ~2.05 | ~0.83 |
| Random Forest | ~2.80 | ~1.67 | ~0.88 |

> **Note:** Exact values may vary slightly — run the notebook to see live results.

---

## Dataset Source

- **Repository:** UCI Machine Learning Repository — Student Performance Data Set
- **Collected by:** Paulo Cortez, University of Minho, Portugal (2008)
- **Available on Kaggle:** [https://www.kaggle.com/datasets/uciml/student-alcohol-consumption](https://www.kaggle.com/datasets/uciml/student-alcohol-consumption)
- **File used:** `Math-Students.csv` (original: `student-mat.csv`, semicolon-separated)

---

## How to Run

1. **Install required libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```

2. **Place the dataset** in the project folder:
   ```
   c:\Users\DELL\Downloads\Student Data analysis\Math-Students.csv
   ```

3. **Open a terminal** in the project folder and launch Jupyter:
   ```bash
   jupyter notebook
   ```

4. **Open the notebook** by clicking on `student_performance_predictor.ipynb` in the Jupyter browser tab.

5. **Run the full notebook:** Click `Kernel → Restart & Run All` to execute all cells from top to bottom.

6. **All 6 PNG charts** will be saved automatically in the same project folder:
   ```
   c:\Users\DELL\Downloads\Student Data analysis\
   ```
