## Balancing and Normalization

Until now the tests have been performed with the data as it is. From the 3,000 tweets analyzed only a 14,30% of them were actually job position openings, and the other 85,70% a collection of tweets about miscellaneous topics. The data is quite unbalanced and it leads to a biased result in which the most frequent segment is over-represented, making the model weak when predicting job positions. Sencondly only term frequency is being taken as predictor, but there are other specific and generic variables that could be added to the model. Having different magnitudes each one of those different predictors, normalizing the data, or transforming it, may improve its quality and should be also tested.

Having less predictors allows to use more sophisticated methods. Taking advantage of this fact _Gradient Boosting Machine_ models will be added to the examples. However, the more data the better expected outputs. If the results are not satisfactory it may be ultimately due to lack of significative training data. The model change immediately changes the system's accuracy, specially increases the TP rate, being that the first objective to achieve in the model. If job positions are lost by now it is something the project can live with provided that the hit rate is high enough. Improvements may be done later but having a working design is the first step to begin. The confusion matrices generated are above 85% TP rate, even if the FN rate is still moderately high too. The model is missing many opportunities.

```{r}
set.seed(12345)
fit.gbm1 <- gbm( jobs_raw_train$is_job_offer ~ ., data=job_train, 
                 dist="adaboost", n.tree = 50000,
                shrinkage = 0.001, train.fraction = 0.7)
par(ask=T)
#  gbm.perf returns estimated best number of trees.  This is a bit misleading 
#  since we're using the test sample both to validate and to test.
perf <- gbm.perf(fit.gbm1)
#Best performance 345 iterations...
p <- predict(fit.gbm1, job_test, n.trees = perf)
p <- ifelse (p>0.5,1,0)
cm <- confusionMatrix(p,jobs_raw_test$is_job_offer )
cm$table

#Confusion Matrix GBM model
        Reference
Prediction   0   1
         0 605  86
         1   8  51
```