# 🏥 AI-Powered Disease Prediction System

## 📌 Project Overview

The **AI-Powered Disease Prediction System** is a machine learning-based web application designed to predict possible diseases based on symptoms provided by users.

The system uses machine learning techniques to analyze user-selected symptoms and generate a predicted disease. It provides a user-friendly interface where users can register, log in, enter symptoms, view prediction results, and maintain their prediction history.

The main objective of this project is to demonstrate how Artificial Intelligence and Machine Learning can be integrated into healthcare applications to support preliminary disease prediction.

## 🎯 Objectives

- Predict possible diseases based on user symptoms.
- Apply machine learning techniques to healthcare-related data.
- Develop REST APIs using FastAPI.
- Store and manage user information using MySQL.
- Provide an interactive and user-friendly web application.
- Maintain users' disease prediction history.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Machine Learning | Disease prediction |
| Scikit-learn | Model development and prediction |
| Pandas | Dataset processing |
| NumPy | Numerical operations |
| MySQL | Database management |
| HTML | Frontend structure |
| CSS | Frontend styling |
| Bootstrap | Responsive user interface |
| Joblib | Model serialization and loading |

## ⚙️ Key Features

### 1. User Authentication
- User registration and login.
- User profile management.
- Secure password handling.

### 2. Symptom-Based Disease Prediction
- Users can select or enter symptoms.
- The system processes the selected symptoms.
- The trained machine learning model predicts a possible disease.

### 3. Machine Learning Integration
- Processes symptom-based input data.
- Uses a trained classification model.
- Generates disease prediction results.

### 4. Prediction History
- Stores previous prediction records.
- Allows users to review their prediction history.

### 5. Database Management
- MySQL database integration.
- Stores user details and prediction information.
- Supports backend database operations.

## 🧠 Machine Learning Workflow

1. **Dataset Collection:** Uses a disease-symptom dataset containing disease labels and corresponding symptoms.
2. **Data Preprocessing:** Handles missing values and prepares symptom data for model training.
3. **Feature Preparation:** Converts symptoms into a machine-readable format.
4. **Model Training:** Trains a machine learning classification model using the prepared dataset.
5. **Model Integration:** Loads the trained model into the FastAPI backend.
6. **Prediction:** Accepts user symptoms and generates a predicted disease.

## 🏗️ Project Architecture

```text
DiseasePredictionSystem/
│
├── backend/
│   ├── main.py
│   ├── predictor.py
│   ├── schemas.py
│   └── models/
│
├── database/
│
├── docs/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── signup.html
│   ├── dashboard.html
│   ├── prediction.html
│   ├── result.html
│   ├── history.html
│   └── profile.html
│
├── ml/
│   ├── data/
│   └── training/
│
├── .env.example
├── .gitignore
└── README.md
```

*Note: Update this structure if your actual folder structure differs.*

## 🔄 Application Workflow

1. User opens the application.
2. User creates an account or logs in.
3. User accesses the dashboard.
4. User selects symptoms.
5. The frontend sends the symptom data to the FastAPI backend.
6. The backend processes the input and calls the machine learning model.
7. The model generates a disease prediction.
8. The prediction result is displayed to the user.
9. Prediction history can be stored and retrieved from MySQL.

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/DiseasePredictionSystem.git
```

### Step 2: Navigate to the Project Folder

```bash
cd DiseasePredictionSystem
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure your database credentials and other required environment variables.

### Step 6: Configure MySQL Database

Create the required MySQL database and configure the database connection according to your project settings.

### Step 7: Run the FastAPI Application

```bash
uvicorn backend.main:app --reload
```

If your `main.py` is inside a different package structure, adjust the command accordingly.

### Step 8: Access API Documentation

Open your browser:

```text
http://127.0.0.1:8000/docs
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend health |
| GET | `/ml-status` | Check ML model status |
| GET | `/symptoms` | Retrieve available symptoms |
| POST | `/signup` | Register a user |
| POST | `/login` | Authenticate a user |
| GET | `/profile/{user_id}` | Retrieve user profile |
| GET | `/login-history/{user_id}` | Retrieve login history |
| POST | `/predict` | Predict disease from symptoms |

*These endpoints describe the project API structure; confirm them against the actual implementation.*

## 💡 Example Prediction

**Sample Input Symptoms:**

- Itching
- Skin Rash
- Nodal Skin Eruptions

**Example Output:**

```json
{
    "predicted_disease": "Fungal infection"
}
```

*Example output for demonstration only. Actual results depend on the trained model and its implementation.*

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming and backend development.
- Machine learning model integration.
- Working
