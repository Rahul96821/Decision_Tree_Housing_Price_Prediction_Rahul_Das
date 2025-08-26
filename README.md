🏡 Housing Price Prediction

This project aims to build a machine learning model to predict the price of houses based on multiple features such as area, number of bedrooms, bathrooms, stories, furnishing status, and amenities like air conditioning, parking, etc.

📊 Dataset

The dataset contains 545 records of houses with the following features:

price → Target variable (house price)

area → Built-up area (sq. ft.)

bedrooms → Number of bedrooms

bathrooms → Number of bathrooms

stories → Number of stories (floors)

mainroad → 1 if located on main road, 0 otherwise

guestroom → 1 if guest room present, 0 otherwise

basement → 1 if basement present, 0 otherwise

hotwaterheating → 1 if hot water heating available, 0 otherwise

airconditioning → 1 if air conditioning available, 0 otherwise

parking → Number of parking spaces

prefarea → 1 if located in preferred area, 0 otherwise

semi-furnished, unfurnished → Furnishing status (dummy variables)

🛠️ Project Workflow

Data Preprocessing

Train-test split (70:30) → 381 training samples, 164 test samples

Encoding categorical variables (already in binary/dummy format)

Feature scaling for regression models

Model Building

Applied Decision Tree Regressor (max depth = 3 for interpretability)

Evaluated using R² Score and RMSE

Evaluation

R² Score (Train): ~0.62

The tree revealed that area and bathrooms were the most important predictors, followed by parking, air conditioning, and furnishing status.

📈 Results & Insights

Houses with larger area and more bathrooms tend to have significantly higher prices.

Amenities like parking and air conditioning also play a strong role in price appreciation.

Furnishing type (semi-furnished/unfurnished) influences lower-priced homes more.

The Decision Tree provided interpretability but showed moderate performance (underfitting).

✅ Conclusion

The model explains ~62% of price variation, demonstrating that machine learning can capture major patterns in housing prices.

To improve performance, ensemble models like Random Forest, Gradient Boosting, or XGBoost can be used.

This project highlights the importance of area, bathrooms, and amenities as key drivers of housing prices.
