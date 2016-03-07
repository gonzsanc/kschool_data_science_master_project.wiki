## Balancing and Normalization

The tests have been performed until now with a partial transformation, removing non alphabetical symbols and stemming words. The terms frequency was minimally also used to filter the variables of study. 

From the 3,000 tweets analyzed only a 14,30% of them were actually job position openings, and the other 85,70% were a collection of tweets about miscellaneous topics. 

The data is quite unbalanced because of the lower proportion of job offers among the tweets, that initially affected negatively the sensitivity of the classfication model, in which the most frequent segments were over-represented and the objective topic ignored. 

On the other hand, only term frequencies were taken as predictors, but there are other specific and generic variables that could be added to the model. Other ways to improve the model design may include adding more variables not related to word frequencies, normalizing the data or transforming it may improve its quality and should be also tested.

The variables were reduced in the previous section 100 times making use of factorial analysis through ANOVA. Having less predictors allows to use more sophisticated methods which execution is more intensive and not compatible with higher dimensionality. _Gradient Boosting Machine_ models will be added to the examples. However, if the results are not satisfactory it may be ultimately due to lack of significative training data, and when the data is insufficient no matter the model used it won't be robust. After reducing dimensionality the system and introducing GBM, the accuracy improved, specially increasing the TP rate, which is the first objective to achieve with this model. If job positions are lost by now it is something the project can live with provided that the hit rate is high enough. Further improvements may be done later but having a working design is the first step to begin. The confusion matrices generated are above 85% TP rate, even if the FN rate is still moderately high too. The model is missing many opportunities.

```{r}

set.seed(12345)
fit.gbm1 <- gbm( jobs_raw_train$is_job_offer ~ ., data=job_train, 
                 dist="adaboost", n.tree = 50000,
                shrinkage = 0.001, train.fraction = 0.7)
par(ask=T)
#Perf provides the expected number of trees, but this measure is not exact
perf <- gbm.perf(fit.gbm1)
#Best performance "perf" iterations...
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