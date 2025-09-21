# Salary Prediction using Linear Regression

This project predicts **employee salaries** based on their **years of experience** and **age** using a Multiple Linear Regression model.  
It is built in Python with `scikit-learn` and visualized using `matplotlib`.

---

## 📂 Project Structure
salary-prediction/
│── dataset.csv # Input dataset
│── predictions.csv # Model predictions (optional)
│── salary_prediction.ipynb # Jupyter Notebook with full code
│── requirements.txt # Dependencies
│── README.md # Project documentation


---

## ⚡ Features
- Load and preprocess dataset (`YearsExperience`, `Age`, `Salary`)
- Train a Multiple Linear Regression model
- Evaluate performance using R² Score and RMSE
- Predict salaries for new employees
- Visualize actual vs predicted salaries

---

## 🚀 Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/salary-prediction.git
   cd salary-prediction

2. Install dependencies:
  pip install -r requirements.txt

3. Run Jupyter Notebook:
  jupyter notebook

📊 Results

    Intercept (β0): e.g., 26.5
    
    Coefficients (β1, β2): e.g., YearsExperience=~7.11, Age=~3.25
    
    Train R²: ~0.98
    
    Test R²: ~0.97

📌 Example Prediction:
    
    Input: YearsExperience=10, Age=34  
    Predicted Salary ≈ 120,000
    
    <img width="681" height="647" alt="Screenshot 2025-09-21 193518" src="https://github.com/user-attachments/assets/592f6c8c-9538-4615-bad8-0581aceafa0d" />


