Welcome to the Yield Curve forecasting project in BISI course [CST2105 ](https://www.algonquincollege.com/sat/program/business-intelligence-system-infrastructure/). Any coding files, dataset and relevant files will be posted in this GitHub repository.

Steps of project:

1) Define the problem: What Is a Yield Curve? A yield curve is a line that plots yields (interest rates) of bonds having equal credit quality but differing [maturity dates]. The slope of the yield curve gives an idea of future interest rate changes and economic activity. Investors can use the yield curve to make predictions on where the economy might be headed and use this information to make their investment decisions. If the bond yield curve indicates an economic slowdown might be on the horizon, investors might move their money into defensive assets that traditionally do well during recessionary times, such as consumer staples. If the yield curve becomes steep, this might be a sign of future inflation. In this scenario, investors might avoid long-term bonds with a yield that will erode against increased prices.

2) Gather and explore the datasets to better understand the variables and the relationship between them through summary statistics and PowerBI /Tableau visualization techniques while also making it easy to spot anomalies, understand insights, test hypotheses, and verify assumptions within the dataset.
 
3) Select Models: the datasets transformed, based on the availability of historical data, the type of the dataset, the magnitude of the relationship between the explanatory and forecast variable, and the use case of the forecast. 

Facebook Prophet prediction model: Forecasting systems that have a seasonal component Testing different time series forecasting methods. Strengths:
Robust to outliers and missing data/Built in methods to deal with shifts in the time series trend/Ability to easily add additional regressors to the model. / Built in methods to handle hyper parameter tuning and cross validation. Works best with several periods of historical data that has a strong seasonal component.

I will also Compare Autoregressive integrated moving average (ARIMA) models and neural network RNNs and LSTM models, which suit well for time series forecasting. Python with ML library.

4) Use and evalue Models: Once the model and its parameters are established, forecasts are then generated, and the model performance is evaluated once the results are available. Python with ML library.

5) correlation study with inflation and international trade



Datasets considered:
* [Treasury constant maturity](https://fred.stlouisfed.org/categories/115)
* [US inflation:Consumer Price Index for All Urban Consumers](https://fred.stlouisfed.org/tags/series?t=inflation)
* [US Producer Price Index](https://www.bls.gov/ppi/databases/)
* [Michigan Inflation Expectation](https://fred.stlouisfed.org/series/MICH)
* [Imports of Goods and Services US](https://fred.stlouisfed.org/series/IMPGS)
* [Imports of Goods and Services the world](https://data.worldbank.org/indicator/NE.IMP.GNFS.ZS?end=2021&start=2021&view=map)
* [US-China Trade War Tariffs](https://www.piie.com/research/piie-charts/us-china-trade-war-tariffs-date-chart#:~:text=Average%20US%20tariffs%20on%20Chinese%20exports%20remain%20elevated,trade%20%28measured%20in%20terms%20of%202017%20import%20levels%29.)
* [US Dollar Exchange Rates](https://www.federalreserve.gov/releases/h10/summary/default.htm)


Hypothesis:
* [Yield Curves](https://medium.com/@sarit-maitra/pca-monte-carlo-simulation-for-vasicek-interest-rate-model-9522858cc89d)
* [Bank of Canada](https://www.bankofcanada.ca/2021/04/understanding-how-monetary-policy-works/) If we raise our policy interest rate, people might expect inflation to fall. If we lower it, people might expect inflation to rise 
* CORRELATION ANALYSIS between Internation Trade and Inflation [1981](https://www.nber.org/papers/w0713)

Plotting & Machine learning:
* [2D Plotting](https://clinthoward.github.io/portfolio/2017/08/19/Rates-Simulations/)
* [3D plotting](https://pieriantraining.com/visualizing-historical-yield-curves-with-plotly-and-python/)
* [Linear Regression](https://medium.com/swlh/linear-regression-machine-learning-in-python-227f062bd07c)
* [US-Canada Exchange rate](https://www.federalreserve.gov/releases/h10/hist/dat96_ca.htm)


 

 

Important Deadline:

11/13 Find a team member.
11/21 Paper Selection.
11/21 Project Proposal.
12/01 Coding and visualization
12/04 presentation.


