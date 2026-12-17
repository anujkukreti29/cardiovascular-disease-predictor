# Cardiovascular Disease Predictor

I built this project during a hackathon in my third semester to explore how deep learning can be used in healthcare. It is a simple web app that uses a trained neural network to classify cardiovascular disease risk based on 12 health-related inputs.

## How it works

The user enters details such as age, blood pressure, cholesterol and heart rate. The Flask backend passes these inputs to a trained Keras model, which returns a High Risk or Low Risk prediction on the web page.

## Tech stack

- Python, Flask
- TensorFlow, Keras, NumPy
- HTML, CSS, JavaScript

## Run locally

```bash
git clone https://github.com/anujkukreti29/cardiovascular-disease-predictor.git
cd cardiovascular-disease-predictor
pip install flask tensorflow numpy
python app.py
```

Open `http://127.0.0.1:5000` in your browser. Make sure your Python version is compatible with TensorFlow.

## About the project

This was one of my early hands-on projects in machine learning and web development. I've kept the original hackathon implementation as part of my learning journey.

The training code, dataset and evaluation metrics are not included. This prototype is intended for local, educational use only and has not been clinically validated. Do not use it for medical decisions or enter real patient data, as inputs are logged to the console.
