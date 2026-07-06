# 🚗 Car Price Prediction System 
An end-to-end Machine Learning web application that predicts the resale price of a car based on its historical specifications and features. This iteration of the project encapsulates the entire system architecture—including data transformations, the trained Random Forest Regressor model, and the Flask backend environment—inside a highly secure, isolated Docker container for seamless cloud deployment.
# Tech Stack & Container Ecosystem
- Core Language: Python 3.10
- Containerization Engine: Docker
- Machine Learning & Data Processing: Scikit-learn, Pandas, NumPy
- Backend Web Framework: Flask
- Production Web Server: Gunicorn (WSGI)
- Model Serialization: Pickle
- Cloud Infrastructure Gateway: Render (Docker Runtime Container Service)
# Production Directory Architecture
This project strictly follows containerization production guidelines, eliminating the need for environment-specific cloud management artifacts like Procfile or runtime.txt by managing environment specifications natively inside a single container blueprint:


<img width="788" height="356" alt="image" src="https://github.com/user-attachments/assets/42bbf3c6-0444-44af-ac9e-5d29a3fba1eb" />

 # Dataset & Feature Alignment
The machine learning pipeline utilizes the Vehicle Dataset from CarDekho (sourced dynamically from Kaggle). Predictions are queried directly from the trained Machine Learning binary array with zero fallback or placeholder values. The model evaluates the following target metrics:

<img width="885" height="371" alt="image" src="https://github.com/user-attachments/assets/f874e64f-4b77-42dc-9e98-518890c6841e" />

# ⚙️ How to Setup and Run Locally

<img width="1027" height="541" alt="image" src="https://github.com/user-attachments/assets/eb274f59-e6d0-4ac9-a6c7-e4c413f012ab" />

<img width="1018" height="362" alt="image" src="https://github.com/user-attachments/assets/28d1b118-346a-4d42-b8bb-d1223a0656c1" />

# Live Cloud Deployment via Docker
  The architecture is containerized and deployed automatically using continuous integration connected directly to Render:

- Render parses the root Dockerfile to build an isolated, lightweight python:3.10-slim Linux sandbox environment.
- Dependencies are safely installed inside the container sandbox according to layer caching rules.
- The production server opens public communication ports inside the sandbox layer via Gunicorn web workers bound directly to Render's gateway environment, bypassing local system dependencies completely.

