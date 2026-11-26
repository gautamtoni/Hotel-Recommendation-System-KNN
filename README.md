# 🏨 Hotel Recommendation System Using KNN

## 📌 Project Overview
The Hotel Recommendation System is a Machine Learning project that recommends similar hotels using the K-Nearest Neighbors (KNN) algorithm.

The system identifies hotels based on geographical location and star rating.

## 🎯 Project Objective
To recommend the five nearest hotels that belong to the same country and have the same star rating as the selected hotel.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## 🧠 Machine Learning Algorithm
**K-Nearest Neighbors (KNN)**

- Algorithm: Nearest Neighbors
- Distance Metric: Euclidean Distance
- Feature Scaling: StandardScaler

## 📊 Dataset
- Original records: 108,048
- Cleaned records: 108,044
- Dataset features include hotel name, city, country, star rating, latitude and longitude.

## ⚙️ Project Workflow
1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Feature Scaling
7. KNN Model Training
8. Hotel Recommendation
9. Model Testing

## 📍 Features Used
- Star Rating
- Latitude
- Longitude

## 🔍 Recommendation Process
1. User enters a hotel name.
2. The system finds the selected hotel.
3. Hotels from the same country and with the same star rating are filtered.
4. Euclidean distance is calculated.
5. The five nearest hotels are recommended.

## 🚀 How to Run
1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Upload the hotel dataset.
4. Run the notebook cells sequentially.
5. Enter a hotel name to get recommendations.

## 📌 Sample Results
The system was tested using:
- Amistad Hotel
- Mediteran Bungalow Galeb
- Hotel Diadem

The model successfully returned five recommendations for each tested hotel.

## 👨‍💻 Author
Your Name
