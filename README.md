# week7-forecasting

1.2

In the 30-day graph, the weekly rise and fall is much easier to see. When all of the data in the 365 day algorithm is condensed into the same size graph as the 30 day, it's much harder to see how the graph changes throughout a 7-day cycle.

1.3

We test the model on data it hasn't trained on to ensure that the model isn't outputting data that it has 'memorized'.



Baseline Method	MAE (Units Off)
0	2.1 Average	28.588892
1	2.2 Naive	14.248566
2	2.3 Seasonal Naive	8.993592
Winner: Seasonal Naive (2.3) The Seasonal Naive baseline wins because it is the only one that accounts for the weekly cycle.

The Average baseline completely ignores both the weekly cycle.

The Naive baseline predicts "tomorrow = today", which fails because a weekday value will be used to predict a weekend drop, and vice versa.

The Seasonal Naive baseline avoids this issue by mapping days to their counterpart the week before, taking into account the weekly cycle.



3.2

The regression baseline lost because it cannot account for trend shifts. Even though the Naive model doesn't 'see' the weekly cycle, it stays closer to recent data points, which will give it an edge over the regression model that continues in a straight line.




Baseline Method	MAE (Units Off)
0	2.1 Average	28.588892
1	2.2 Naive	14.248566
2	2.3 Seasonal Naive	8.993592
3	Linear Regression (m * day + c)	14.578890




Baseline Method	MAE (Units Off)
0	2.1 Average	28.588892
1	2.2 Naive	14.248566
2	2.3 Seasonal Naive	8.993592
3	Linear Regression (m * day + c)	14.578890
4	Linear Regression with Weekday OHE	6.586635
4.2

The model got to 6.58. Since virtually all of this error is due to random noise, there isn't really room for improvement.
