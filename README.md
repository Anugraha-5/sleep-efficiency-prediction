# 🧠 Sleep Efficiency Prediction using Machine Learning

---

## 📌 Introduction
Sleep is an important factor for human health and well-being. Poor sleep efficiency can lead to health issues like stress, fatigue, and reduced productivity.

This project focuses on predicting **sleep efficiency** using machine learning techniques based on lifestyle and sleep-related factors such as sleep duration, awakenings, caffeine intake, and sleep stages.

---

## 🎯 Objective
The main objectives of this project are:

- To analyze factors affecting sleep efficiency  
- To build a machine learning model that predicts sleep efficiency  
- To identify key features influencing sleep quality  

---

## 📊 Dataset Description
The dataset contains information about individuals’ sleep patterns and habits.

### Features:
- Age  
- Gender  
- Sleep duration  
- REM sleep percentage  
- Deep sleep percentage  
- Light sleep percentage  
- Awakenings  
- Caffeine consumption  
- Alcohol consumption  
- Smoking status  
- Exercise frequency  
- Bedtime & Wakeup time  

### Target Variable:
- **Sleep Efficiency** (value between 0 and 1)

---

## 💡 Use Cases
This project can be used in:

- Healthcare analysis  
- Fitness and wellness applications  
- Sleep monitoring systems  
- Lifestyle improvement recommendations  

---

## ⚙️ Methodology / Approach

### 1. Data Collection
- Dataset obtained from Kaggle  

### 2. Data Preprocessing
- Removed missing values  
- Converted time data into numerical format  
- Converted categorical data into numeric form  

### 3. Feature Engineering
- Extracted bedtime and wakeup hours  
- Selected relevant features for prediction  

### 4. Model Building
- Used **Linear Regression** algorithm  

### 5. Model Training
- Split dataset into training and testing sets  

### 6. Prediction
- Model predicts sleep efficiency for new data  

---

## 🛠️ Solution
The solution involves building a predictive model that takes user input (sleep and lifestyle data) and outputs the predicted sleep efficiency.

### Workflow:
- Accepts input data  
- Processes and converts into numeric format  
- Applies trained model  
- Produces predicted output  

---

## 🧪 Technologies / Python Modules Used

- **pandas** → data handling  
- **numpy** → numerical operations  
- **matplotlib** → data visualization  
- **seaborn** → advanced visualization  
- **scikit-learn** → machine learning  

---

## 📈 Model Evaluation

The model performance is evaluated using:

- **MAE (Mean Absolute Error)** → measures prediction error  
- **MSE (Mean Squared Error)** → measures squared error  
- **R² Score** → measures model accuracy  

### Interpretation:
- R² close to 1 → Good model  
- Lower MAE & MSE → Better performance  

---

## 📊 Results

- The model successfully predicts sleep efficiency  
- Important factors identified:
  - Sleep duration  
  - Awakenings  
  - REM sleep percentage  
  - Deep sleep percentage  

---

## 🧪 Example Prediction

**Input:**
- Age: 25  
- Sleep Duration: 7.5 hours  
- Awakenings: 2  

**Output:**


---

## 🔮 Future Improvements

- Use advanced models like Random Forest or XGBoost  
- Increase dataset size  
- Build a web/app interface  
- Add real-time sleep tracking  

---

## 📌 Conclusion

This project demonstrates that machine learning can effectively predict sleep efficiency using lifestyle and sleep data.

It helps in understanding how different factors influence sleep quality and can be useful in improving overall health and wellness.

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
