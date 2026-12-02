 🏡 House Price Prediction Using Machine Learning

📌 Project Overview

The **House Price Prediction System** is a Machine Learning project that predicts house prices based on various property features such as bedrooms, bathrooms, living area, lot size, floors, location, and other important factors.

The project uses a Linear Regression model to estimate house prices and provides a simple web interface using Flask, HTML, and CSS.

## 🎯 Project Objectives

- Predict house prices using Machine Learning.
- Analyze different features affecting house prices.
- Understand the relationship between property features and prices.
- Build a user-friendly house price prediction web application.
- Deploy the application for online access.

📂 Dataset Information

The dataset contains **4,600 records and 18 columns**.

### Dataset Features

| Feature | Description |
|---|---|
| date | Date of house sale |
| price | House selling price (Target Variable) |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| sqft_living | Living area in square feet |
| sqft_lot | Lot area in square feet |
| floors | Number of floors |
| waterfront | Waterfront property indicator |
| view | Property view rating |
| condition | House condition rating |
| sqft_above | Area above ground |
| sqft_basement | Basement area |
| yr_built | Year the house was built |
| yr_renovated | Year of renovation |
| street | Street address |
| city | City name |
| statezip | State and ZIP code |
| country | Country name |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Flask
- HTML
- CSS
- Pickle
- Git & GitHub
- Render (Deployment)

⚙️ Machine Learning Workflow

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature selection.
5. Encoding categorical variables.
6. Splitting data into training and testing sets.
7. Training the Linear Regression model.
8. Evaluating model performance.
9. Saving the trained model using Pickle.
10. Integrating the model with Flask.
11. Deploying the application.

🖥️ Project Structure

```text
House_Price_Prediction/
│
├── app.py
├── House_Prediction.pkl
├── data.csv
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── README.md
```

 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/anikethamidwar19-bot/House_Price_prediction.git
```

### Step 2: Navigate to Project Folder

```bash
cd House_Price_prediction
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run Flask Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

🔮 Prediction System

Users can enter property details such as:

- Bedrooms
- Bathrooms
- Living area
- Lot size
- Floors
- Waterfront
- View
- Condition
- Year built
- Year renovated
- City

The trained Machine Learning model processes these inputs and predicts the estimated house price.

 🌐 Deployment

The application is deployed using **Render**.

GitHub Repository: https://github.com/anikethamidwar19-bot/House_Price_prediction

 📚 Learning Outcomes

- Practical understanding of Linear Regression.
- Working with real-world datasets.
- Data preprocessing and feature engineering.
- Model training and prediction.
- Flask web application development.
- Integrating Machine Learning models with web applications.
- GitHub project management and deployment.

 👨‍💻 Author

**Aniketh Amidwar**

Machine Learning | Python | Data Science | AI

---

⭐ If you find this project useful, consider giving the repository a star!
