# Dynamic Pricing for Fitness Classes (ML Model)

A MentorMind internship project (cult.fit, with Imarticus Learning).

## The question
How can a fitness studio set smarter prices for its classes, based on demand, time and location, without losing customers?

## The data
- Class booking records from 1 April to 30 June 2018.
- 5 studio sites: BRP, HXP, NBL, SBP and TSC.
- Each row is one class, with the site, activity, date, start time, class size, number booked and price (INR).
- Occupancy = number booked / class size x 100. This makes small and large classes comparable.
- The data file is provided by the programme, so it is not included here.

## Notebooks (in order)
| # | Notebook                            | What it does                                                    |
|---|------------------------------------ | ----------------------------------------------------------------|
| 1 | Data cleaning and preprocessing     | Cleans the raw files and creates the new columns                |
| 2 | EDA                                 | Explores demand by site, activity, time slot, weekday and price |
| 3 | Price elasticity model              | Measures how occupancy reacts to price                          |
| 4 | Demand forecasting model            | Forecasts daily occupancy for the next 14 days                  |
| 5 | Dynamic pricing algorithm and rules | Builds small pricing rules and tests them                       |

## Data cleaning and notes
- 7 rows were excluded from the analysis. They are SBP Aquafit classes with a class size of 6 but 19 to 31 people booked, which looks like a recording error. They stay in the original file, flagged.
- New columns: Occupancy, Hour, Day name and Time slot (Early Morning, Mid Morning, Midday, Afternoon, Early Evening, Late Evening).
- Leftover words ("Am", "noon") were removed from activity names.
- The weekday is taken from the booking end date, assuming it is the class date.

## Main findings (EDA)
- HXP and BRP are the fullest sites (about 65 to 67% average occupancy). NBL is the emptiest.
- Late evenings and weekends are the busiest. Thursdays and afternoons are the quietest.
- Average occupancy rose to about 61% in early May, then fell to about 50% by the end of June.
- Price is almost fixed for each class: 142 of 150 site-and-activity combinations have only one price.

## Price elasticity model
- Model: linear regression (scikit-learn) on log of price and log of occupancy, with site, weekday and time slot as inputs. Using logs means the price coefficient reads as elasticity (percent change in occupancy for a 1% change in price).
- Result: the price coefficient is about -0.024, so a 10% price rise goes with only about a 0.24% fall in occupancy. R-squared is about 0.23, so the model is modest.
- Site and time slot matter much more than price.
- Limit: price barely changes within a class, so the model mostly compares different classes. This shows a link, not proof of cause.

## Demand forecasting
- Classes were averaged into one occupancy number per day (91 days). The first 77 days were used for training and the last 14 days for testing.
- ARIMA(2,1,2) gave an almost flat forecast. MAE 4.28, RMSE 4.98.
- SARIMAX with a 7-day seasonal pattern did better. MAE 3.67, RMSE 4.27.
- The final SARIMAX model was trained on all 91 days and forecast 1 to 14 July 2018. The forecast is between about 43% and 54%, with weekends highest and Thursdays lowest.

## Dynamic pricing rules
- Expected occupancy is the average occupancy for each site and time slot in the older data (1 April to 16 June).
- Price change: +10% if expected occupancy is 75% or more, +5% for 60 to 75%, no change for 40 to 60%, and -10% below 40%.
- Weekday push: +2% on Saturday and Sunday, -2% on Thursday. The final change is capped at 12% up or down.
- Test on the last 14 days (17 to 30 June): the +10% group had 73.6% real occupancy and the -10% group had 28.8%, so the rules found busy and quiet classes correctly.
- Revenue simulation (old revenue: 14,438,263 INR) with three guesses of how customers react to price: about +1.76%, +0.81% and -0.04%. The plan did not lose money in any guess, but the gain is small.

## Limits
- Only 91 days of data and a 14-day test.
- No real price tests, so customer reactions are guesses.
- The price elasticity result is weak.
- Revenue only, with no costs.
- All sites are combined in the forecast.

## Recommendation
Try small price changes on a few high-demand classes first (HXP, BRP and evening classes) and measure the result. For quiet classes (NBL, afternoons and midday), try offers and promotion before discounts.

## Presentation
[Presentation with Business Recommendations (PDF)](Presentation%20with%20Business%20Recommendations_Menaka.pdf)

## Tools
Python, pandas, NumPy, scikit-learn, statsmodels, matplotlib, seaborn
