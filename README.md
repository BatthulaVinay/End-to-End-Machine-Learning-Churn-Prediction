## 📊 Customer Churn Prediction 

[View Live Hugging Space](https://huggingface.co/spaces/BatthulaVinay/customer-churn-prediction)
<!-- Badges Section -->
<p align="left">
  <a href="https://huggingface.co/spaces/BatthulaVinay/customer-churn-prediction">
    <img src="https://img.shields.io/badge/Live_Demo-Link-brightgreen?style=for-the-badge&logo=appveyor" alt="HuggingFace Space">
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>
  <a href="https://www.docker.com/">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  </a>
  <a href="https://fastapi.tiangolo.com/">
    <img src="https://img.shields.io/badge/FastAPI-05998B?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  </a>
  <a href="https://streamlit.io/">
    <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  </a>
  <a href="https://huggingface.co/spaces/BatthulaVinay/customer-churn-prediction">
  <img src="https://img.shields.io/badge/Hugging%20Face-Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face Spaces">
</a>
</p>

Built an end-to-end customer churn prediction system using a modular machine learning pipeline. The project includes data ingestion, preprocessing, model training, model explainability, a reusable prediction pipeline, a FastAPI REST API, and an interactive Streamlit application. The Streamlit application is containerized with Docker and deployed on Hugging Face Spaces.

## 🎯 Problem Statement

Customer churn is one of the biggest challenges in the telecom industry.

This project predicts customers who are likely to churn so businesses can proactively retain high-risk customers using targeted interventions.

## 📑 Table of Contents

- [🛠️ Tech Stack](#️-tech-stack)
  
- [📸 Demo Screenshots](#-demo-screenshots)
  
- [🚀 Key Engineering Features](#-key-engineering-features)
  
- [⭐ Project Highlights](#-project-highlights)
  
- [📂 Project Structure](#-project-structure)
  
- [📊 Dataset Overview](#-dataset-overview)
  
- [📊 Model Performance Comparison](#-model-performance-comparison)
  
- [📈 Model Performance Improvement](#-model-performance-improvement)
  
- [🏆 Why XGBoost?](#-why-xgboost)
  
- [🏗️ System Architecture](#️-system-architecture)
  
- [🔍 Model Explainability](#-model-explainability)
  
- [🚀 Deployment Architecture](#-deployment-architecture)
  
- [📡 API Reference](#-api-reference)
  
- [⚙️ Installation](#️-installation)
  
- [▶️ Running the Application](#️-running-the-application)
  
- [🔮 Future Improvements](#-future-improvements)
  
- [📚 Lessons Learned](#-lessons-learned)
  
- [🛠️ Engineering Challenges](#-engineering-challenges)
  
- [📄 License](#-license)
  
- [👨‍💻 Author](#-author)

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| **Programming Language** | Python |
| **Data Analysis** | Pandas, NumPy |
| **Data Visualization** | Matplotlib, Seaborn |
| **Machine Learning** | Scikit-learn, XGBoost |
| **Backend API** | FastAPI, Pydantic, Uvicorn |
| **Frontend** | Streamlit |
| **Deployment** | Docker, Hugging Face Spaces |
| **Version Control** | Git, GitHub |

## Demo Screenshots

<img src="images/image_1.png" width="400"> <img src="images/image1.png" width="400">
<img src="images/image_2.png" width="400"> <img src="images/image2.png" width="400">
<img src="images/image_3.png" width="400"> <img src="images/image3.png" width="400">
<img src="images/image_4.png" width="350"> <img src="images/image4.png" width="440">

## 🚀 Key Engineering Features

- **Modular ML Pipeline:** Implemented separate components for data ingestion, preprocessing, model training, and prediction.
- **Model Benchmarking:** Compared Logistic Regression, Decision Tree, Random Forest, and XGBoost using F1-score.
- **Model Explainability:** Implemented coefficient-based explanations, tree feature importance, and permutation importance.
- **REST API:** Developed a FastAPI backend exposing customer churn predictions through REST endpoints.
- **Interactive Interface:** Built a Streamlit application for collecting customer information and displaying predictions.
- **Containerization:** Used Docker to package the application for consistent deployment.
- **Cloud Deployment:** Deployed the Streamlit application on Hugging Face Spaces.
- **Reusable Preprocessing:** Saved the fitted preprocessing object and reused it during inference.

## ⭐ Project Highlights

- Built a modular end-to-end customer churn prediction system.
- Implemented a reusable preprocessing and prediction pipeline.
- Compared four machine learning model families using F1-score.
- Developed a FastAPI prediction endpoint.
- Built an interactive Streamlit application.
- Containerized the application using Docker.
- Deployed the application on Hugging Face Spaces.

## 📂 Project Structure

```text
customer-churn-prediction/
│
├── artifacts/                 # Trained model and preprocessing artifacts
│
├── images/                    # Screenshots and project assets
│
├── notebook/                  # Jupyter notebooks for EDA and model development
│
├── src/                       # Core source code
│   ├── components/            # Data ingestion, transformation, model training
│   ├── pipeline/              # Training and prediction pipelines
│   ├── exception.py           # Custom exception handling
│   ├── logger.py              # Logging configuration
│   └── utils.py               # Utility functions
│
├── app.py                     # Streamlit web application
├── main.py                    # FastAPI REST API
│
├── Dockerfile                 # Docker image configuration
├── Docker-compose.yml         # Multi-container configuration
│
├── requirements.txt           # Project dependencies
├── setup.py                   # Package configuration
│
├── .dockerignore              # Docker ignore rules
├── .gitignore                 # Git ignore rules
├── .gitattributes             # Git LFS configuration
│
├── LICENSE                    # MIT License
└── README.md                  # Project documentation
```

## 📊 Dataset Overview

The project uses a **telecommunications customer churn dataset** to predict whether a customer is likely to discontinue the service.

| Attribute | Details |
|-----------|---------|
| **Domain** | Telecommunications |
| **Total Records** | 3,333 customers |
| **Total Features** | 19 input features + 1 target column |
| **Target Variable** | `Churn` (Binary Classification: True / False) |
| **Dataset Type** | Structured Tabular Data |

### Key Features

The dataset contains customer demographics, subscription details, service usage, and customer support interactions, including:

- State
- Account Length
- Area Code
- International Plan
- Voice Mail Plan
- Number of Voice Mail Messages
- Total Day Minutes, Calls, and Charges
- Total Evening Minutes, Calls, and Charges
- Total Night Minutes, Calls, and Charges
- Total International Minutes, Calls, and Charges
- Customer Service Calls

The preprocessing pipeline removes selected redundant or unnecessary columns before training. Numerical features are standardized, binary Yes/No features are encoded, and categorical features are one-hot encoded. The same fitted preprocessing object is reused during inference.

### Prediction Target

The objective is to predict whether a customer will **churn** (leave the telecom service) based on historical usage patterns and account information.

- **False** → Customer is retained
- **True** → Customer is likely to churn
  
## 📊 Model Performance Comparison

| Model | Precision | Recall | ROC-AUC | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **XGBoost** | **0.752** | 0.784 | **0.901** | **0.768** |
| Random Forest | 0.617 | 0.814 | 0.892 | 0.702 |
| Decision Tree | 0.611 | 0.680 | 0.767 | 0.644 |
| LR + SMOTE | 0.250 | 0.907 | 0.811 | 0.392 |
| Standard LR | 0.237 | **0.928** | 0.816 | 0.378 |

## 📈 Model Performance Improvement

| Model               | F1-score  | Improvement over baseline |
| ------------------- | --------- | ------------------------- |
| Logistic Regression | 0.378     | Baseline                  |
| Decision Tree       | 0.644     | +70.37%                   |
| Random Forest       | 0.702     | +85.71%                   |
| XGBoost             | **0.768** | **+103.17%**              |

## 🏆 Why XGBoost?

XGBoost was selected as the best-performing candidate based on F1-score in the current evaluation split.

## 🏗️ System Architecture

```mermaid
graph TD

    A[Customer Dataset]

    A --> B[Data Analysis]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering]
    D --> E[Train/Test Split]

    E --> F[Model Training]

    F --> G[Logistic Regression]
    F --> H[Decision Tree]
    F --> I[Random Forest]
    F --> J[XGBoost]

    G --> K[Model Evaluation]
    H --> K
    I --> K
    J --> K

    K --> L[Best Model<br/>XGBoost]

    L --> M[Save Model.pkl]

    M --> N[FastAPI Backend]

    N --> O[Streamlit Frontend]

    O --> P[User Input]

    P --> Q[Prediction]

    Q --> R[Explainability]

    R --> S[Business Decision]

    style F fill:#F4B183
    style L fill:#5DADE2
    style S fill:#16A085
```

## 🔍 Model Explainability

Implemented feature-level interpretation using linear model coefficients, tree-based feature importance, and permutation importance to help understand the factors associated with churn predictions.

### Key Business Insights

Examples of important churn indicators include:

- Customer service calls
- International plan usage
- Total day minutes
- Account length
- Voice mail plan

## 🚀 Deployment Architecture

The application is deployed as an end-to-end machine learning system on **Hugging Face Spaces**, enabling users to submit customer information and receive real-time churn predictions through an interactive web interface.

### Deployment Flow

```text
User
   │
   ▼
Streamlit Frontend
   │
   ▼
FastAPI Backend
   │
   ▼
Preprocessing Pipeline
   │
   ▼
XGBoost Model
   │
   ▼
Prediction + Confidence Score
   │
   ▼
Display Results to User
```

### Deployment Components

| Component | Technology |
|-----------|------------|
| **Frontend** | Streamlit |
| **Backend API** | FastAPI |
| **ML Model** | XGBoost |
| **Containerization** | Docker |
| **Hosting** | Hugging Face Spaces |

🔗 **Live Demo:** https://huggingface.co/spaces/BatthulaVinay/customer-churn-prediction

## 📡 API Reference

The project exposes a REST API using **FastAPI** for real-time customer churn prediction.

### Base URL

```
http://localhost:8000
```

---

### Health Check

**GET /**

Checks whether the API is running.

---

### Predict Customer Churn

**POST /predict**

Predicts whether a customer is likely to churn based on account usage and customer information.

#### Request Body

```json
{
  "account_length": 100,
  "total_day_minutes": 175.0,
  "total_eve_minutes": 180.0,
  "total_night_minutes": 200.0,
  "total_intl_minutes": 10.0,
  "customer_service_calls": 1,
  "number_vmail_messages": 0,
  "total_day_calls": 100,
  "total_eve_calls": 100,
  "total_night_calls": 100,
  "total_intl_calls": 5,
  "international_plan": "no",
  "voice_mail_plan": "yes",
  "area_code": 415
}
```

#### Response

```json
{
  "churn_prediction": 0,
  "churn_probability": 0.0831,
  "label": "No",
  "explanation": {
    "method": "feature-importances",
    "top_features": [
      {
        "feature": "example_feature",
        "importance": 0.25
      }
    ]
  }
}
```

---

### Response Fields

| Field | Description |
|--------|-------------|
| `churn_prediction` | Predicted class (`0 = No Churn`, `1 = Churn`) |
| `churn_probability` | Probability of customer churn |
| `label` | Human-readable prediction (`Yes` or `No`) |
| `explanation` | feature importance for the prediction |

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/BatthulaVinay/End-to-End-Machine-Learning-Churn-Prediction.git
cd End-to-End-Machine-Learning-Churn-Prediction
```

### 2. Create a Virtual Environment (Recommended)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI Server

```bash
uvicorn main:app --reload
```

The API will be available at:

```
http://localhost:8000
```

Interactive API documentation:

```
http://localhost:8000/docs
```

### 5. Run the Streamlit Application

```bash
streamlit run app.py
```

The web application will be available at:

```
http://localhost:8501
```

## ▶️ Running the Application

1. Start the FastAPI server.
2. Launch the Streamlit application.
3. Open the Streamlit URL in your browser.
4. Enter customer information.
5. Click **Predict Churn**.
6. View the prediction probability and explanation.

The FastAPI API and Streamlit interface can run independently. The Streamlit application directly calls the reusable prediction pipeline rather than making HTTP requests to FastAPI.

## 🔮 Future Improvements

- [ ] Implement **CI/CD pipelines** using GitHub Actions for automated testing and deployment.
- [ ] Integrate **MLflow** for experiment tracking, model versioning, and reproducibility.
- [ ] Add **Data Version Control (DVC)** for dataset and model artifact management.
- [ ] Deploy the application on **AWS/GCP/Azure** with scalable cloud infrastructure.
- [ ] Add **model monitoring** to track prediction performance and detect concept drift.
- [ ] Implement **data validation** using Great Expectations to ensure input data quality.
- [ ] Support **batch predictions** by accepting CSV file uploads.
- [ ] Add **authentication and rate limiting** to secure the prediction API.
- [ ] Improve API reliability with **unit tests** and **integration tests**.
- [ ] Container orchestration using **Kubernetes** for high availability and scalability.

## 📚 Lessons Learned

Building this project provided valuable experience in developing and deploying an end-to-end machine learning application. Key takeaways include:

## Lessons Learned

- Modularizing an ML project improves code organization and
  separation of responsibilities.
- Training and inference must use the same fitted preprocessing
  pipeline.
- Model evaluation requires appropriate metrics, particularly
  for imbalanced classification problems.
- Saving model and preprocessing artifacts makes inference
  reusable.
- Deploying ML applications involves more than model training:
  APIs, interfaces, containerization, and deployment are also
  important.

## 🛠️ Engineering Challenges

During the development of this project, several engineering challenges were encountered and addressed:

## Engineering Challenges

- **Class Imbalance:** Incorporated class weighting strategies
  into Logistic Regression, Random Forest, and XGBoost
  configurations.

- **Modular Architecture:** Separated data ingestion,
  transformation, model training, and prediction into
  reusable components.

- **Preprocessing Consistency:** Saved the fitted preprocessing
  object and reused it during inference.

- **Model Selection:** Implemented a training component that
  compares multiple classification algorithms using F1-score.

- **API Development:** Built a FastAPI endpoint to accept
  structured customer information and return predictions.

- **Application Deployment:** Containerized the Streamlit
  application using Docker and deployed it on Hugging Face Spaces.

- **Explainability:** Implemented coefficient-based and
  feature-importance methods to interpret model behavior.
  
## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for more information.

## 👨‍💻 Author

**Vinay Batthula**

- GitHub: https://github.com/BatthulaVinay
- Hugging Face: https://huggingface.co/BatthulaVinay
