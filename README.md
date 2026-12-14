# Task 3: Linear Regression

## AI & ML Internship

### Objective
To implement and understand Simple Linear Regression and Multiple Linear Regression using Python and Scikit-learn.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Dataset
**California Housing Dataset**

The dataset is obtained by Elevate Labs in  `Kaggle` function.

It contains housing-related information such as:
- price
- area
- bedrooms
- bathrooms
- stories
- mainroad
- guestroom
- basement
- hotwaterheating
- airconditioning
- parking
- prefarea
- furnishingstatus

**Target Variable:** Price

## Project Workflow

### 1. Data Loading
- Imported the required libraries.
- Loaded the Housing dataset.
- Converted the dataset into a Pandas DataFrame.

### 2. Data Preprocessing
- Checked data types.
- Checked and encoded categorical columns.
- Handled missing values.
- Removed duplicate records.
- Checked invalid values.

### 3. Data Visualization
- Histograms to understand feature distributions.
- Boxplots to identify potential outliers.
- Correlation heatmap to understand relationships.
- Scatter plot to visualize the relationship between median income and house prices.

### 4. Train-Test Split
Split the dataset into:
- 80% Training data
- 20% Testing data

### 5. Simple Linear Regression
Used Median Income as the independent variable to predict house prices.

### 6. Multiple Linear Regression
Used all eight independent variables to predict house prices.

### 7. Model Evaluation
Evaluated model performance using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

### 8. Model Comparison
Compared Simple and Multiple Linear Regression based on their evaluation metrics.

## Key Learnings
- Understanding Linear Regression.
- Difference between Simple and Multiple Linear Regression.
- Data preprocessing and visualization.
- Model training and prediction.
- Regression evaluation metrics.
- Coefficient interpretation.

## Project Structure

```text
Task-3-Linear-Regression/
│
├── Task_3_Linear_Regression.ipynb
├── README.md
├── requirements.txt
└── screenshots/
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Task_3_Linear_Regression.ipynb`.
5. Run all cells sequentially.

## Conclusion

This project demonstrates the implementation of Simple and Multiple Linear Regression using Scikit-learn. Both models are evaluated using MAE, MSE and R² score to understand their prediction performance.

## Author
AI & ML Internship Participant
