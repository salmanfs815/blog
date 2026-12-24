---
title: "Forecasting COVID-19 Cases in April 2020, and What the Models Missed"
date: 2020-04-21
description: "A five-person course project that pitted four machine learning models against early COVID-19 data for Canada, the US and Italy. I co-built the support vector regression model."
tags:
  - projects
  - python
  - machine-learning
  - sfu
---

In April 2020, everyone wanted to know the same thing: how bad is this going to get? For our biomedical computing course at SFU (CMPT 340, Spring 2020), five of us set out to answer that question with machine learning. We took the confirmed case counts for Canada, the US and Italy, and each team member built a different kind of model to forecast where the curves were heading.

## Four models, one question

The data was a Kaggle data set of daily COVID-19 cases by country, from January 22 to April 17, 2020, along with World Bank population density figures. Each model took a different approach to the same curves:

- **LSTM neural network:** a recurrent network that looks at the last few days of cases to predict the next one.
- **Polynomial regression:** fits a curve to the data. Degree 4 fit well without overfitting.
- **ARIMA:** a classic time-series model, tuned by grid search and checked by looking at its residuals.
- **Support vector regression (SVR):** the model I built with my teammate Zully Comas.

## My part: support vector regression

An SVR fits a line through the data while trying to keep as many points as possible inside a margin around it. Case counts don't grow in a straight line, so we used a radial basis function (RBF) kernel, which lets the model bend to follow the curve.

For each country we:

1. Cleaned the data, for example removing the cruise ship cases that the data set listed under Canada, and added up the provinces and states into one daily national total.
2. Held out the most recent 20% of days for testing, so the model was always judged on days it hadn't seen.
3. Tuned the model's settings (C, gamma and tolerance) separately for each country, because each curve had a very different shape and scale.

On the held-out days, the models explained 75% of the variation in Canada's cases, 83% in Italy's and 90% in the US's. Then we let each model run forward about three months, to mid-July.

![The SVR model's forecast for US confirmed cases: training data in blue, the test period in red, and the forecast in green climbing to almost 18 million cases by day 179, in mid-July 2020.](/images/covid-forecasting/svr-us-prediction.png)

The LSTM, polynomial regression and SVR models all agreed on the ranking: the US would see the most cases, then Italy, then Canada. In our conclusions, we pointed to the timing of each country's response. Canada and Italy put nationwide stay-at-home measures in place on March 18 and March 21, while some US states still hadn't issued orders by then, and Canada's quick response lined up with its lower numbers.

## Looking back

The ranking held up. The numbers didn't. Our SVR forecast the US at nearly 18 million confirmed cases by mid-July. In reality, the US [passed 4 million on July 23, 2020](https://www.npr.org/sections/coronavirus-live-updates/2020/07/23/894688178/u-s-hits-4-million-cases-of-coronavirus-adding-a-million-new-cases-in-just-15-da).

That gap is the most useful lesson from the project. A model that only sees a curve assumes the future will behave like the past. It can't know that people will stay home, that testing will change, or that policies will shift. We noted that limit in our report, but seeing the size of the miss makes it real: a forecast is only as good as what its inputs can see.
