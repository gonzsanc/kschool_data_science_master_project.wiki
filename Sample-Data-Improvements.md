## Balancing samples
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
Searching better results the sample data was rebalanced by taking all the positive results and a similar size set of negative results to have a balanced data set. In order to test the new samples they were processed with logistic regression, gbm and random forest predictors.

```{r}
#Main balancing sript:
indexj1 <- which (jobs_raw_train$is_job_offer==1)
indexj0 <- which (jobs_raw_train$is_job_offer==0)
j1 <- jobs_raw_train[indexj1]
set.seed(12345)
j0 <- jobs_raw_train[sample(indexj0,nrow(j1))]
set.seed(12345)
jobs_raw_train <- sample(rbind (j1,j0))

#Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)

job_train <- as.data.table(job_train)
j1 <- job_train[indexj1]
set.seed(12345)
j0 <- job_train[sample(indexj0,nrow(j1))]
set.seed(12345)
job_train <- as.data.frame(sample(rbind (j1,j0)))

#Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)

#Random Forest Test:
bestmtry <- tuneRF(job_train,jobs_raw_train$is_job_offer_factor, ntreeTry=2000, 
                              stepFactor=2,improve=0.001, trace=TRUE, plot=TRUE, 
                              dobest=F)

jobs.rf  <-randomForest(jobs_raw_train$is_job_offer_factor ~ .,data=job_train, mtry=14, 
                        ntree=2000, 
                        keep.forest=TRUE, importance=TRUE,test=rbind(jobs_raw_test$is_job_offer_factor,job_test))

p <- predict(jobs.rf,job_test)
table(p,jobs_raw_test$is_job_offer )
#Result:
p     0   1
  0 572  37
  1  41 100
```
It seems that the data is not improved by resampling, and that it had an important improvement when reducing dimensionality.

The last data set improvement will be focused on two main aspects:

1. Factor reduction to reduce noise and capture the signal within a few variables.
2. Addition of other variables not related to term frequency.

The source code [here](https://github.com/gonzsanc/kschool_data_science_master_project/blob/master/04_Twitter_Data_Science/Twitter_006_002_Data_Optimization.R) includes all the examples and much more. 
