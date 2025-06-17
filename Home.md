Welcome to the price-prediction-model- wiki!
  


🏠 Real Estate Price Prediction – Wiki
📌 Overview
This project aims to build a machine learning model to predict real estate prices based on features like the number of rooms, bedrooms, square footage, parking spaces, and price per square foot. The final application is deployed using Streamlit for interactive use.

real_estate_price_predictor/
│
├── data/
│   └── real_estate_data.csv
│

├── notebooks/
│   └── eda_and_model_training.ipynb
│

├── app/
│   └── app.py                 # Streamlit app
│

├── model/
│   └── realestate_model.pkl   # Trained model
│

├── requirements.txt
├── README.md
└── .gitignore


<html>
<body>
<!--StartFragment--><html><head></head><body>
Feature | Description
-- | --
rooms | Total number of rooms
bedrooms | Number of bedrooms
area_sqft | Total area in square feet
parking | Number of parking spaces
price_per_sqft | Price per square foot

</body></html><!--EndFragment-->
</body>
</html>


📊 Model
Model Type: Linear Regression

Libraries Used: pandas, scikit-learn, matplotlib, seaborn, streamlit

Metrics:

R² Score

RMSE (Root Mean Squared Error)



🚀 Deployment
Platform: Streamlit Cloud

Link: [  https://house-price-prediction-modell.streamlit.app/  ]

Run locally with:
streamlit run app/app.py


EXAMPLE PREDICTIONS 
<html>
<body>
<!--StartFragment--><html><head></head><body>
Rooms | Bedrooms | Area (sqft) | Parking | Price/sqft | → Predicted Price
-- | -- | -- | -- | -- | --
3 | 2 | 1200 | 1 | 150 | ₹1,80,000

</body></html><!--EndFragment-->
</body>
</html>

git clone https://github.com/RohitPodicheti/price-prediction-model-.git
cd price-prediction-model-
pip install -r requirements.txt
streamlit run app/app.py


🧠 Future Work
Add more features like location, year built, amenities

Experiment with advanced models like XGBoost or Random Forest

Add a feature importance chart in the app

