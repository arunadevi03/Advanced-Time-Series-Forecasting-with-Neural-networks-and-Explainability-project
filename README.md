This project develops and evaluates an LSTM-based neural network to forecast hourly electricity demand using the AEP Hourly Load dataset. The work integrates time-series preprocessing, feature engineering, deep learning modelling, and model evaluation, forming a complete predictive analytics pipeline. 

1. Dataset & Preprocessing
The dataset contains hourly electricity load (AEP_MW) values. Several preprocessing steps were applied to ensure data quality:

Datetime parsing and sorting, followed by removal of duplicate timestamps.

Enforcement of hourly frequency and interpolation of missing values using time-based interpolation, ensuring continuity in the time series.

Seasonal decomposition (using additive model with daily/annual periodicity) was performed to visually analyze trend, seasonality, and residual components.

Additional temporal features, such as hour of day and month, were extracted, and boxplots were generated to explore load variation patterns across time. 

2. Feature Engineering
Two important lag features were created to capture temporal dependencies:

lag_24: load value from the previous day (24 hours earlier).

lag_168: load value from the previous week (168 hours earlier).

These features enhance the model’s ability to learn daily and weekly seasonality patterns inherent in electricity demand. 

Neuaral networks and explainabi…

Afterward, a MinMaxScaler normalized the features, and a sequence-generation function created input windows of 24-hour lookback periods for training the LSTM. 

3. Model Architecture
A deep LSTM neural network was built using TensorFlow/Keras. The architecture consists of:

LSTM layer (64 units) with return sequences enabled

Dropout (0.2) to reduce overfitting

Second LSTM layer (32 units)

Another Dropout (0.2)

Dense layer (16 units, ReLU activation)

Output Dense layer (1 unit)

The model was compiled with Adam optimizer and Mean Squared Error (MSE) loss. This architecture is well-suited for capturing long-term dependencies in time-series data. 


4. Training & Evaluation
The model was trained for 10 epochs with a 90/10 split for training and validation sets. Predictions were produced on the test set, inverse-scaled, and compared against actual load values.

Key performance metrics:

RMSE (Root Mean Square Error)

MAE (Mean Absolute Error)

Both metrics indicate the degree to which model predictions differ from actual values. A visualization comparing the first 500 predicted vs. actual values highlights the model’s forecasting accuracy and its ability to follow real load patterns. 

5. Results & Insights
The model demonstrates strong forecasting capability, capturing major trends and seasonal behaviors of electricity demand. The inclusion of lag features significantly improves predictive accuracy by helping the LSTM understand daily and weekly consumption cycles.

Data visualizations—such as seasonal decomposition, hourly/monthly load distributions, and prediction plots—provide valuable insights into load behavior and model performance.

6. Conclusion
This project successfully applies deep learning techniques, specifically LSTM networks, to forecast hourly electricity load. Through rigorous preprocessing, thoughtful feature engineering, and an effective neural architecture, the model achieves reliable predictive performance. The workflow illustrates a robust and modern approach to time-series forecasting and lays a strong foundation for integrating explainability methods (e.g., SHAP) in future extensions.




