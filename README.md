# Iris-Flower-Prediction---Flask-Docker
A machine learning web application that predicts Iris flower species using a Random Forest classifier, Flask, REST API, and Docker.

## Project Overview

This project predicts the species of an Iris flower using machine learning.

The application uses:

- Python
- Scikit-learn
- Random Forest Classifier
- Flask
- HTML
- Docker

## Dataset

The Iris dataset from Scikit-learn is used for this project.

The model uses four features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The model predicts one of three Iris species:

- Setosa
- Versicolor
- Virginica

## Machine Learning Model

Random Forest Classifier is used for prediction.

## Flask Application

The Flask application provides a simple web interface where users can enter flower measurements.

It also provides an API endpoint:

POST /api/predict

Example JSON:

{
    "sepal_length": 5.1,
    "sepal_width": 3.5,
    "petal_length": 1.4,
    "petal_width": 0.2
}

## Docker

Build the Docker image:

docker build -t iris-flask-app .

Run the container:

docker run -p 5000:5000 iris-flask-app

Open the application:

http://127.0.0.1:5000

## Project Structure

iris-flask-docker/

├── app.py

├── requirements.txt

├── Dockerfile

├── .dockerignore

├── README.md

└── templates/

    └── index.html

## Skills Demonstrated

- Python
- Machine Learning
- Random Forest
- Flask
- REST API
- Docker
- Git
- GitHub
