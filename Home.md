Welcome to the Forecasting wiki!
An End-to-End Project on Time Series Analysis and Forecasting For Autobuy (Leads, Looks and Buy)

Time series analysis comprises methods for analyzing time series data in order to extract meaningful statistics and other characteristics of the data. Time series forecasting is the use of a model to predict future values based on previously observed values.
We will demonstrate different approaches for forecasting leads, looks and buy with time series. Let’s get started!

The Dataset
We are using Looks vs Leads dataset that can be downloaded from here.
R Code:-
library(tseries)
library(forecast)
# Import dataset
west<-read.csv("Month_west.csv")
View(west)
head(west)
 
There are several categories in the Looks vs Leads data; we start from time series analysis and forecasting for leads.
Taking only leads dataset
west_df<-data.frame(west[,1:2])
west_test<-data.frame(west[49:59,1:2])
 
Converting data into time serried module
tsdata<-ts(west$Lead,start=c(2014,01),end=c(2018,11),frequency=12)
 
Visualizing Leads Time Series Data
autoplot(tsdata, xlab = "Year", ylab = "Leads", main = "Actual Leads from 2014 to 2018", color = "blue")
 
Some distinguishable patterns appear when we plot the data. The time-series has seasonality pattern, such as leads are always low at the beginning of the year and high at the end of the year. There is always an upward trend within any single year with a couple of low months in the mid of the year. The plot clearly shows that we have a good leads from mid of 2015 till 2018 and there is drop of leads in mid 2017 to 2018.
Decomposing Seasonal Data
A seasonal time series, in addition to the trend and random components, also has a seasonal component. Decomposing a seasonal time series means separating the time series into these three components. In R we can use the decompose () function to estimate the three components of the time series.
We can also visualize our data using a method called time-series decomposition that allows us to decompose our time series into three distinct components: trend, seasonality, and noise.

The plot above clearly shows that the leads are unstable, along with its obvious seasonality.


Splitting into train and test dataset
trainset<-ts(west$Lead,start=c(2014,01),end=c(2017,12),frequency=12)
testset<-ts(west$Lead,start=c(2018,01),end=c(2018,11),frequency=12)
testset1<-tsdata[49:59]

Time series forecasting with ARIMA
We are going to apply one of the most commonly used methods for time-series forecasting, known as ARIMA, which stands for Autoregressive Integrated Moving Average.
ARIMA models are denoted with the notation ARIMA(p, d, q). These three parameters account for seasonality, trend, and noise in data:

fit.arima<-auto.arima(trainset)
Series: trainset 
ARIMA(0,1,1)(0,0,1)[12] 

Coefficients:
          ma1    sma1				
      -0.3914  0.3291	
s.e.   0.1390  0.1896

sigma^2 estimated as 7545:  log likelihood=-276.26
AIC=558.52   AICc=559.08   BIC=564.07

fcast.arima<-data.frame(forecast(fit.arima,h=12))
Point. Forecast    Lo.80    Hi.80    Lo.95     Hi.95
Jan 2018       679.7914 568.4684 791.1144 509.5376  850.0453
Feb 2018       683.0911 552.7763 813.4060 483.7917  882.3905
Mar 2018       681.5117 534.6406 828.3828 456.8917  906.1316
Apr 2018       689.2573 527.5160 850.9987 441.8953  936.6194
May 2018       702.3106 526.9555 877.6657 434.1281  970.4931
Jun 2018       698.9729 510.9874 886.9585 411.4738  986.4720
Jul 2018       708.1539 508.3347 907.9732 402.5568 1013.7511
Aug 2018       711.5098 500.5196 922.5001 388.8282 1034.1915
Sep 2018       615.8606 394.2618 837.4594 276.9545  954.7667
Oct 2018       698.4622 466.7401 930.1844 344.0737 1052.8508
Nov 2018       664.6821 423.2606 906.1035 295.4598 1033.9043
Dec 2018       701.4035 450.6577 952.1494 317.9209 1084.8862

> 





summary(fit.arima)

Series: trainset 
ARIMA(0,1,1)(0,0,1)[12] 

Coefficients:
          ma1    sma1
      -0.3914  0.3291
s.e.   0.1390  0.1896

sigma^2 estimated as 7545:  log likelihood=-276.26
AIC=558.52   AICc=559.08   BIC=564.07

Training set error measures:
                   ME     RMSE      MAE      MPE     MAPE      MASE        ACF1
Training set 13.08635 84.10301 44.64585 1.467968 9.995047 0.2495731 -0.02611328

Actual vs Fitted 







Forecasted output of leads for 2018 using ARIMA model
Time series forecasting with SARIMA
Autoregressive Integrated Moving Average, or ARIMA, is one of the most widely used forecasting methods for univariate time series data forecasting. Although the method can handle data with a trend, it does not support time series with a seasonal component.
An extension to ARIMA that supports the direct modeling of the seasonal component of the series is called SARIMA.

It adds three new hyper parameters to specify the auto regression (AR), differencing (I) and moving average (MA) for the seasonal component of the series, as well as an additional parameter for the period of the seasonality.
Trend Elements
There are three trend elements that require configuration. They are the same as the ARIMA model; specifically:
p: Trend auto regression order.
d: Trend difference order.
q: Trend moving average order.
Seasonal Elements
There are four seasonal elements that are not part of ARIMA that must be configured; they are:
P: Seasonal autoregressive order.
D: Seasonal difference order.
Q: Seasonal moving average order.
m: The number of time steps for a single seasonal period.
SARIMA Model in R
Installing necessary packages in R for SARIMA model 

library(astsa)
fit.sarima<-sarima(trainset,p=0,d=0,q=1,P=0,D=1,Q=0,S=12)
fcast.sarima<-data.frame(sarima.for(trainset,12,1,0,0,0,1,0,12))
fit.sarima$BIC
summary(fcast.sarima)
plot(as.vector(tsdata[49:60]),col="blue",type="l",main="Actual vs Fitted",xaxt="n",xlab="",ylab="Leads")
lines(as.vector(fcast.sarima$pred),col="green")
legend("top",legend=c("Actual","Fitted"),col=c("blue","green"),bty="n",lty=c(1,1))




Actual vs. Fitted Leads



In the above chart we can see the actual vs fitted leads data. It clearly shows that the fitted value is too high compared to the actual. The model gives a high performance on the training set.

Forecasted chart using SARIMA model:-

Predicted Output for the real dataset:-


Inference:-

From the below chart we can see that. By Using SARIMA model we can get the leads to be increasing from 2019 to 2020 and the average leads will be around 840 all over the year.
It shows a high forecasted result for 2019.


Predicted Value:-

Month	predicted value
Jan-19	797.8261
Feb-19	774.5097
Mar-19	725.7217
Apr-19	762.5902
May-19	805.8768
Jun-19	884.0954
Jul-19	935.5931
Aug-19	883.6042
Sep-19	1000.2867
Oct-19	896.7474
Nov-19	822.0585
Dec-19	799.2684

