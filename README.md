🔥 FlareGuard – Forest Fire Prediction Web App

FlareGuard is a Flask-based web application that predicts wildfire risk using NASA FIRMS (MODIS & VIIRS satellite data) combined with live weather conditions from the Weatherstack API.

It uses a trained machine learning model (Random Forest) to classify and estimate fire risk probability.

🚀 Features
Predicts wildfire probability based on live weather + NASA FIRMS data

Fetches real-time weather from Weatherstack API

Interactive web UI with alerts (Low / Moderate / High Fire Risk)

Trained ML model saved as model.pkl


⚙️ Installation & Setup::

1.Clone the repo:

2.Install dependencies:

pip install flask scikit-learn pandas requests

3.Train the model:

python forest_fire.py

4.Run the web app:

python app.py

5.Open in your browser:

http://127.0.0.1:5000/ (appears on your terminal)

📌 Requirements

Python 3.8+

Flask

scikit-learn

pandas

requests

Weatherstack API key (replace API_KEY in app.py)

Disclaimer: This project is copyrighted, no modifications or redistribution allowed
