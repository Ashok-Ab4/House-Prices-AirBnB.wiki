## Model Planning and Building:

Since there were no clear correlations in the data, and that the number of predictors was vastly lesser than the sample size, the preliminary model chosen to find the best combination of predictors was the linear regression model.
Firstly a simple linear model was trained which had all the predictors in the train dataset. The summary statistics for this revealed an RMSE of 44.61 and an adjusted R squared of 50%

This was disappointing so some interaction terms were added to the model. The summary statistics for that revealed an RMSE of 44.39 and an adjusted R squared of 51%. Not enough of an increment to warrant complicating the data.

Then a few non linear factors were added to the model to hopefully explain more of the deviation in the variance. This revealed an RMSE of 44.1 and an adjust R squared of 51.9%. Again barely any change so it was decided to keep the original multiple linear regression model without any of the interaction or the non linear terms because they were making no change to the performance of the model. Indicative of possible defects in the data collection or cleaning process or the data being faulty overall.

Once the variables were set, different models were chosen that could provide better performance to the simple linear model for the given dataset. They were trained with the caret package using a 5 fold cross validation.

1) Linear model
The cross validated model performance: RMSE = 44.4
R squared = 50.92%
2) Ridge model
RMSE = 44.5667
R squared = 50.84%
![Screen Shot 2021-01-19 at 10 04 54 PM](https://user-images.githubusercontent.com/55112763/105064090-7d667300-5aa2-11eb-8e2f-9f56bef140f3.png) 
3) Lasso model
The cross validated model performance: RMSE = 44.615
R squared = 50.92%
![Screen Shot 2021-01-19 at 10 04 59 PM](https://user-images.githubusercontent.com/55112763/105064094-7e97a000-5aa2-11eb-81ec-4f8aedc84bd0.png)
 4) Knn model
The cross validated model performance: RMSE = 39.33704
R squared = 52.54%
![Screen Shot 2021-01-19 at 10 05 05 PM](https://user-images.githubusercontent.com/55112763/105064097-7fc8cd00-5aa2-11eb-9fbd-5315011952c1.png)
 
5) Random forest model
The cross validated model performance: RMSE = 18.72349
R squared = 56.88%
![Screen Shot 2021-01-19 at 10 05 09 PM](https://user-images.githubusercontent.com/55112763/105064100-80f9fa00-5aa2-11eb-8f0f-f03cc22e149d.png)
 6) Boosting tree model
The cross validated model performance: RMSE = 40.94233
R squared = 57.01%
 
7) Bagging tree model
The cross validated model performance: RMSE = 45.142
R squared = 49.36%
![Screen Shot 2021-01-19 at 10 05 14 PM](https://user-images.githubusercontent.com/55112763/105064106-81929080-5aa2-11eb-8fe0-8c2d92b9e778.png)


[Next: Conclusion](https://github.com/Ashok-Ab4/House-Prices-AirBnB/wiki/Conclusion-and-Scope)

