## Factor Reduction

Several methods have been tried to reduce dimensionality beyond the reduction to the most significant terms of the term document matrix. This significance has been found by applying ANOVA variability analysis to the training sample:

1. PCA (Principal Component Analysis)
2. LSA (Latent Semantic Analysis)
3. Text Mining sparsity filtering
4. Decision trees
5. Linear regression coefficient analysis
6. Sample data set rebalancing to find an optimal ration between positive and negative records.

All of the previos techniques have not improved the results. Probably the data set is still small (3,000 messages in all), and what it would be adivsable is to increase the samples in order to get better fit models. Some sparsity reduction lead to a higher TP (true positive) hit ratio of more than 90% but offering worse sensitivity, with a reduction of up to 1/3 of the TP detected previously. Maybe, one of the more intersting pieces of code wrote while analyzing the dimensionality reduction is the rebalancing algorithm improvement that is presented next:

```{r}
REBALANCING
#Twice no jobs than jobs:
RebalancingFactor = 0.5 #ratio -> jobs/nojobs
#Which messages for training are jobs offers and which are not.
indexj1 <- which (jobs_raw_train$is_job_offer==1)
indexj0 <- which (jobs_raw_train$is_job_offer==0)

j1 <- jobs_raw_train[indexj1]

set.seed(12345)
#Number of rows to get:
RowsToInclude <- min(nrow(jobs_raw_train),nrow(j1)/RebalancingFactor)
j0 <- jobs_raw_train[sample(indexj0,RowsToInclude)]
set.seed(12345)
#Tweet and other Twitter objects collection:
jobs_raw_train <- sample(rbind (j1,j0))

#Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)

j1 <- sample.job.messages.dtm[indexj1,]
set.seed(12345)
j0 <- sample.job.messages.dtm[sample(indexj0,RowsToInclude),]
#Term document matrix with term frequencies per document:
job_train <- do.call(tm:::c.DocumentTermMatrix, list(j0,j1) )
set.seed(12345)
job_train <-job_train [sample(c(seq(1,job_train$nrow))),]

#Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)
#Optionally removing sparsity (a bit improves the results, but it generally makes it worse):
#job_train  <- removeSparseTerms(job_train,0.995)
```
A simple linear regression model is enough to analyze again the anova output and delimit the terms to be included in the model.

```{r}
fit.lm <- lm(jobs_raw_train$is_job_offer ~ . ,data=job_train)
p <- predict(fit.lm,job_test)
table(ifelse(p>=0.5,1,0),jobs_raw_test$is_job_offer)

s <- anova(fit.lm)
#etc...
```
The results from the anova fuction are linked to their respective conceps. Two additional columns are calculated to have the relative weitgh of each squared sum and the cumulative sum as well.

```  
df      sumsq     meansq     fvalue       pvalue     terms    sumsqRel sumsqRelacum
  1:  1 18.9415977 18.9415977 356.458717 7.733461e-72     appli 0.111186374    0.1111864
  2:  1 14.4657731 14.4657731 272.228932 1.542334e-56     alert 0.084913474    0.1960998
  3:  1 12.7545444 12.7545444 240.025610 1.686247e-50       job 0.074868634    0.2709685
  4:  1  6.0962848  6.0962848 114.724951 6.861211e-26 administr 0.035784933    0.3067534
  5:  1  5.7190754  5.7190754 107.626311 1.945347e-24   recruit 0.033570730    0.3403241
 ---                                                                                    
115:  1  0.2182988  0.2182988   4.108128 4.284564e-02      food 0.001281405    0.8353358
116:  1  0.2148444  0.2148444   4.043120 4.452180e-02      math 0.001261127    0.8365969
117:  1  0.2089743  0.2089743   3.932651 4.753057e-02   graduat 0.001226670    0.8378236
118:  1  0.2060400  0.2060400   3.877433 4.911430e-02      feel 0.001209446    0.8390331
119:  1  0.2058125  0.2058125   3.873150 4.923942e-02      quit 0.001208111    0.8402412
```

All the 119 terms have gone through linear, logistic, random forest and gradient boosting models, having the gradient booster model outperformed the rest. Instead of reducing the sample size or the factor size by groping in principal components, grouping together conditionally the variables has been another hitting ratio improvement. It has been taken into account the ANOVA output and also the association among terms in the documents. Associated terms have been also computed in pairs.

```{r}
findAssocs(job_train.dtm,head(fit.lm.coefficients$terms,n=5),0.15)

$appli
hire click 
0.32  0.24 

$alert
london       need technician    project 
0.18       0.18       0.17       0.15 

$job
jobsearch    london 
0.25      0.17 

$administr
assist   system  univers opportun   corpor    organ 
0.28     0.19     0.19     0.17     0.16     0.16 

$recruit
limit develop 
0.17    0.16 

```

And, therefore the model formula looks like this:
```{r}
fit.gbm2 <- gbm( jobs_raw_train$is_job_offer ~  
                   #gouping most influencing variables among them.
                   appli*alert + appli*job + appli*recruit + appli*opportun+
                   appli*vacanc + appli*administr+appli*develop
                   +alert*job + alert*recruit + alert*opportun+alert*vacanc+
                   alert*administr+alert*develop+
                  job*recruit + job*opportun + job*vacanc+job*hire+job*administr+
                   job*develop+job*advisor +  job*assist+job*applic
                 +job*hire+
                  #grouping most influencing variables among their asssociated words
                   appli*hire + 
                   alert*need + alert*technician  +
                   jobsearch + job*jobsearch + 
                   administr*assist  + administr*opportun 
                   + administr*corpor  
                   +recruit*limit + recruit*develop
                   
                                  , data=job_train, 
                 dist="adaboost", n.tree = 50000,
                 shrinkage = 0.001, train.fraction = 0.7)

fit.gbm1 <- fit.gbm2
par(ask=T)
#Perf provides the expected number of trees, but this measure is not exact
perf <- gbm.perf(fit.gbm1)
#Best performance "perf" iterations...
p <- predict(fit.gbm1, job_test, n.trees = perf)
p <- ifelse (p>=0.5,1,0)
#p <- ifelse(rescale(p)>=0.5,1,0)
cm <- confusionMatrix(p,jobs_raw_test$is_job_offer )
cm$table

Confusion Matrix:
Prediction   0   1
           0 606  85
           1  7  52
```
According to the confusion matrix the TP hit ratio is over 85% again. This hit rate is meaningful because of its similarity with the accumulated linear regression _ANOVA_ variablity table above(84%), got using least squares function. The 85% mark was only surpassed using the sparsity reduction function, but at the expense of a significative reduction of the model sensibility:

```
Confusion Matrix:
Sparsity reduction function.
Prediction   0   1
           0 610 103
           1   3  34
```

## Fine-Tuning the Gradient Boosting Machine
With an approximate 15% of misclassification rate for positive predictions over out of the training set test data, the system still requires strong human intervention in order to polish the output up. That hit ratio may be considered acceptable within the scope of this exercise. The following parts will gear towards refining the model and creating applied interactive visualization dashboards.

The paper about [Boosted Regression Trees for ecological modeling](https://cran.r-project.org/web/packages/dismo/vignettes/brt.pdf) by _Jane Elith_ and _John Leathwick_ seems quite interesting, enough to give it a try and use it as initial guide to analyze the current model.

Source code for this section: [here](https://github.com/gonzsanc/kschool_data_science_master_project/blob/master/04_Twitter_Data_Science/Twitter_006_003_Data_Optimization.R)