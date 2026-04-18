\# Time Series and Machine Learning Approaches for a Product's Demand Forecasting



Originally developed: 2019
Updated and improved: 2026



Author:

Javaria Ahmad

Ph.D. in Computer Science (Data Science and Security)



\---



\## Project Goal



\- Use classical time series models and machine learning approaches

\- Analyze the product demand data and making predictions for future demand trends to optimize inventory and supply chain

\- Compare:

&#x20;  - ARIMA

&#x20;  - SARIMAX

&#x20;  - Naive baseline

&#x20;  - Random Forest

\- Select the best approach for noisy real-world data

\- Perform lag-based feature engineering for better predictions



\---



\## Data Explained



\- The dataset has various products and the order demand information for them over 5 years 

\- Each record has information about:

&#x20;  - Product code

&#x20;  - Product warehouse

&#x20;  - Category

&#x20;  - Date

&#x20;  - Order demand

\- Select only the demand data for Product\_1159 to see focused trends for this product

\- Perform a focused analysis and forecasting for Product\_1159



\---



\## Data Preprocessing


- Issues are present with the data:

&#x20;  - Irregularity of time intervals

&#x20;  - Duplicate dates

&#x20;  - Missing values

\- Issues are resolved by:

&#x20;  - Date aggregation

&#x20;  - Setting to daily frequency

&#x20;  - Interpolation



Continuous data is important for time series models.



\---



\## Exploratory Data Analysis



\- The demand shows irregular peaks lacking any obvious trend

\- The data seems noisy with external influences



\---



\## Stationarity Analysis



\- The stationarity analysis of time series is performed using the Augmented Dickey-Fuller (ADF) test

\- The p-value < 0.05, stationarity is confirmed.



\---



\## Rolling Mean and Standard Deviation Analysis



\- Rolling mean and standard deviation do not have any pronounced trends, only some trivial fluctuations

\- Mean and variance seem to be stable

\- This analysis along with the significantly low ADF test p-value shows the series to be stationary



\---



\## Seasonal Decomposition Analysis



The seasonal decomposition analysis shows that:

\- There is no defined trend

\- High noise in the residual component

\- Seasonality is missing a definite pattern



The classical time series approaches may not be the best in this case.



\---



\## Autocorrelation Function (ACF) and Partial Autocorrelation (PACF) Analysis


- Analyze ACF and PACF for insights about the best ARIMA perimeters

\- ACF shows slow taper off and no abrupt changes. This implies autoregressive behavior, not pure moving average

\- PACF plot shows an abrupt cut-off after 1 lag. This indicates AR(1) component



\---



\## ARIMA Model Set Up



\- Set up of multiple ARIMA models and evaluating based on AIC, BIC, HQIC factors

\- AR(2) model is the best fit as there are lowest values for AIC, BIC, HQIC



\---



\## Visualize ARIMA Fitted Values (2,0,0)



\- Visualize fitted values with original values over 260 weeks (5 years)

\- The fitted values lie close to the data showing that the model represents the patterns well.



\---



\## Exponential Smoothing Analysis



\- Use an alternative model, Exponential Smoothing to understand trends

\- Considering the parameters alpha and gamma to check adaptation with level and seasonal changes

\- The alpha and gamma values show random fluctuations and no significant seasonal pattern detection



\---



\## Splitting the Data



\- Splitting into training and testing partitions for forecasting

\- Performing the training on past data while testing it on unseen data



\---



\## Naive Prediction (Baseline)



\- Creating a baseline for comparing with other models, assuming that future values are same as last observed value

\- Evaluating the forecasting performance using the RMSE value

\---



\## ARIMA Model



\- Using ARIMA model for training using the training partition and forecasting demand on the unseen data

\- Evaluating the forecasting performance using the RMSE value.

\- ARIMA shows that the prediction for order demand is flatter than the original data

\- ARIMA has not done well to capture the ups and downs. Due to the data nature, ARIMA is not well-suited



\---



\## SARIMAX Model



\- Trying SARIMAX model after ARIMA has done poorly because SARIMAX brings in seasonal structure

\- SARIMAX mildly improves prediction but still does poorly overall

\- Due to the weak seasonality SARIMAX suffers.



\---



\## Comparing Model Performance



\- Comparing:

&#x20;  - Baseline

&#x20;  - ARIMA

&#x20;  - SARIMAX

\- ARIMA and SARIMAX are not significantly different from the baseline

\- As the data lacks much seasonality structure and has noise, both ARIMA and SARIMAX perform poorly


RMSE Naive: 72478.10407435978
RMSE ARIMA: 70158.40653050467
RMSE SARIMAX: 70839.73477078966



\---



\## Applying ML Approach



\- Classical linear time series models have done poorly on this data

\- Applying an ML approach using lag-based features to deal with non-linearity

\- Random Forest shows to perform much better than previous approaches


RMSE RF: 19377.70589554331



\---



\## Conclusion



\- This project analyzes a product's order demand and performs predictions for future demand using time series models and Random Forest approach

\- It is clear that:

&#x20;  - Due to the nature of data and inconsistent seasonality, ARIMA and SARIMAX perform poorly
   - Random Forest performs well by making use of lag features



\---



\## Tech Stack



* Python
* Pandas
* NumPy
* Matplotlib
* Statsmodels
* Scikit-learn



\---



\## Visualizations





\# Dataset Overview: Product Demand Over Time

<img src="images/DatasetOverviewProductDemandOverTime.png" width="600">



\# Rolling Statistics

<img src="images/RollingStats.png" width="600">



\# Seasonal Decomposition Analysis

<img src="images/SeasonalDecompositionAnalysis.png" width="600">



\# ACF Analysis

<img src="images/ACF.png" width="600">



\# PACF Analysis

<img src="images/PACF.png" width="600">



\# ARIMA Fitted Values Versus Original

<img src="images/ARIMAFittedValues.png" width="600">



\# ARIMA Prediction Versus Original Values

<img src="images/ARIMAPredictionVsOriginal.png" width="600">



\# SARIMAX Prediction Versus Original Values

<img src="images/SARIMAXPredictionVsOriginal.png" width="600">



\# Random Forest Prediction Versus Original Values

<img src="images/RFPredictionVsOriginal.png" width="600">





