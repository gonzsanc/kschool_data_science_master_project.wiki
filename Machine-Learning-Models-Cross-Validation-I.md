In an attempt to improve both the current classification model and data format and structure, a considerable effort has been put to tweak the _gradient boosting machine_ parameters, to select significant features through and within the Twitter messages. Everything with no remarkable improvement at all compared to the previous section's _gbm_ configuration that was just set using rule-of-thumb standard configurations.

Until this moment the principal feature selected has always been term frequency extracted from document term matrices of the tweets, considering each tweet a document. Rebalancing the data set by using a more similar number of messages of each type drove to worse results in all the occassions. This fact suggests that, when using term frequencies, the used models were well optimised and that maybe an improvement would be achieved by increasing the training data size or changing other undetermined external factors, as well as incorporating new algorithms. For instance, leaving everything as it is and including other inputs to the model such as if geolocation is enabled or the account verified. But including those kind of inputs would probably improve the model accuracy, but at the expense of making it more dependent on Twitter; reason why that change has been rejected till now. This project focuses on natural language analysis and classification more than on examining what types of Twitter users exist and how they behave. Twitter messages have many similarities with conventional classified ads, for this reason Twitter is only being considered as boot camp for the model and a very convenient source of relevant data without any doubt.

## Boosted Regression Trees Optimization

Searching for _gradient boosting_ model optimisation techinques the paper by _Jane Elith and John Leathwick_ on _Boosted Regression Trees for ecological modeling_ (January 9, 2016) seemed quite interesting and it has been followed to tweak the current model. The paper is on this URL: [https://cran.r-project.org/web/packages/dismo/vignettes/brt.pdf](https://cran.r-project.org/web/packages/dismo/vignettes/brt.pdf) and the source code (interesting in particular to get the training graphs) is here too: [https://github.com/cran/dismo/tree/master/R](https://github.com/cran/dismo/tree/master/R).

The other two main inspirational sources have been the book [92 Applied Predictive Modelling Techniques in R](http://www.goodreads.com/book/show/27739331-92-applied-predictive-modeling-techniques-in-r) and the advices on language analytics in relation to this issue by Carlos Gil Bellosta from [DATANALITYCS](http://www.datanalytics.com/) some weeks ago on TF-IDF analysis.

**Loading prerequisites:**

Basically, the processed messages are loaded and then the single terms naively analyzed for statistical significance on topic calssification using a linear model. The _document term matrix_ is reduced and limited to only those terms that collaborate on the model variance, same as in the previous sections. The standard record approach is maintained so that the exact match between the columns of the training and test sets is kept. For term frequency analysis the following dimensionality reduction method has shown itself to be better than other reduction processes such as PCA or sparsity reduction.

```{r}
#Libraries
require(data.table)
require(tm)
require(dismo)
require(gbm)

#Data (from Microsoft Onedrive - see prerequisites section)
load ("./TwitterData/003_iii_rda/sample.jobs.messages.processed.rda")
load("./TwitterData/003_iii_rda/sample.job.messages.corpus.rda")
load("./TwitterData/003_iii_rda/sample.job.messages.dtm.rda")

#[...]

#Data preparation ... (see github Code section)...
#Here a lof of code has been omitted to improve clarity.

#[...]

#ANOVA analysis to reduce dimensionality through coefficients matrix.
fit.lm <- lm(jobs_raw_train$is_job_offer ~ . ,data=job_train)
p <- predict(fit.lm,job_test)

table(ifelse(p>=0.5,1,0),jobs_raw_test$is_job_offer)
     0   1
  0 588  67
  1  25  70

s <- anova(fit.lm)

#Gets significant columns
fit.lm.coefficients <- as.data.frame(s)
colnames(fit.lm.coefficients) <- c("df","sumsq","meansq","fvalue","pvalue")
fit.lm.coefficients$terms <- rownames(s)
fit.lm.coefficients <-   fit.lm.coefficients[rownames(fit.lm.coefficients)!="Residuals",] 
rownames (fit.lm.coefficients) <- NULL
fit.lm.coefficients <- as.data.table(fit.lm.coefficients)
sum.coef <- sum(fit.lm.coefficients$sumsq)

#Leaving only statistically significant coefficients and calculating acumulative variability.
fit.lm.coefficients <- fit.lm.coefficients[fit.lm.coefficients$pvalue<=0.05,]
fit.lm.coefficients <- fit.lm.coefficients[order(-fit.lm.coefficients$sumsq)]
fit.lm.coefficients$sumsqRel <- fit.lm.coefficients$sumsq/sum.coef
fit.lm.coefficients$sumsqRelacum <- cumsum(fit.lm.coefficients$sumsqRel) 

#Adjusting job_train to the definition
job_train <- get.standard.record(fit.lm.coefficients$terms,job_train)
#Test set must have the same columns as the training set.
job_test <- get.standard.record(dataFrame = job_test,columnNames = colnames(job_train))

job_train.f <- cbind(jobs_raw_train$is_job_offer,job_train)
```

The _job_train_ and _job_test_ objects are document term matrices converted into data.frame objects with identical column structure (the columns are filled with zeros when missing in the original data set). Those data sets will be used to train and test the _gradient boosting machine_, continuing with the model refinement as left in the previous section.

Even if the linear regression model used to chase the data variability is too basic, the results are sufficient and not hit by chance. The confusion matrix generated has an accuracy of over 90% and 65% for non job-related and job-related messages, with an overall multiple R-squared of 67% and p-value lower than 2.2e-16. That's why it is used as quick method to discard irrelevant features from the model. The thresold is set to variable p-value lower than the 0.05 standard `fit.lm.coefficients <- fit.lm.coefficients [fit.lm.coefficients$pvalue <= 0.05,]`, but it could be increased or decreased at will, getting other suitable configurations. 

So, for now the current variable _job_train.f_ contains the aforementioned document term matrix object plus an additional column that indicates whether the document is a job vacancy tweet or not. The level 1 corresponds to job offers and the level 0 to other message types. The only data reduction is coming from the _ANOVA_ analysis results consisting on the massive term removal from the _DTM_ dataframe that has left the next terms while omitting the rest:

```{r}
> fit.lm.coefficients$terms
  [1] "appli"      "alert"      "job"        "administr"  "recruit"    "develop"    "advisor"   
  [8] "assist"     "engin"      "area"       "exp"        "locat"      "center"     "freelanc"  
 [15] "opportun"   "vacanc"     "custom"     "latest"     "hire"       "cdl"        "execut"    
 [22] "manag"      "central"    "analyst"    "skill"      "jobsearch"  "agent"      "corpor"    
 [29] "cashier"    "consult"    "design"     "full"       "account"    "view"       "repres"    
 [36] "descript"   "need"       "hospit"     "technician" "fit"        "manufactur" "posit"     
 [43] "bank"       "join"       "gift"       "right"      "partner"    "unit"       "compani"   
 [50] "dalla"      "product"    "properti"   "associ"     "want"       "costum"     "staff"     
 [57] "architect"  "west"       "civil"      "specialist" "direct"     "healthcar"  "steve"     
 [64] "applic"     "limit"      "target"     "english"    "district"   "thought"    "open"      
 [71] "technic"    "employ"     "power"      "weekend"    "york"       "miss"       "medic"     
 [78] "uae"        "work"       "sale"       "salari"     "nigeria"    "secur"      "friend"    
 [85] "london"     "doctor"     "regist"     "don"        "career"     "problem"    "hard"      
 [92] "big"        "click"      "onlin"      "trump"      "check"      "tech"       "base"      
 [99] "polg"       "financi"    "lose"       "call"       "better"     "refund"     "pls"       
[106] "day"        "economist"  "trust"      "cover"      "junior"     "justic"     "websit"    
[113] "commerci"   "contact"    "food"       "math"       "graduat"    "feel"       "quit"
```

### Gradient Boosting Trees Cross-Validation with bagging:

The R _dismo_ package provides several methods to optimize the gradient boosting trees parameters and inputs to the model. The first analysis will consist on determining the optimal number of trees for the model. A recommended bagging coefficient of 0.5 is also included to allow smoothing, better classification and lowering the risk of overfitting. The learning rate is set to 0.005 to work with a range of several thousand trees. By way of an advance at the results, the number of trees didn't prove to be very relevant above the one-thousand mark for this specific issue. The following command executes the model optimisation process:

```{r}
job_train.tc5.lr005 <- gbm.step(
  data=job_train.f, gbm.x = 2:ncol(job_train.f), gbm.y = 1,
  family = "bernoulli", tree.complexity = 5,
  learning.rate = 0.005, bag.fraction = 0.5)
```

It takes over 10 minutes to complete and the model chooses 5600 trees as the optimal configuration. It must be said that there is always a certain degree of randomness and the number of trees may be different in subsequent executions with slightly accuracy differences that are in general terms irrelevant, reason why the gradient approximation is used on the other hand. The output produced by the gmb.step method is as follows:

![Gradient Boosting Tree Step Optimization with Bootstrapping](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/gbm.step_term_freq.png)

```
 GBM STEP - version 2.9 
 
Performing cross-validation optimisation of a boosted regression tree model 
for jobs_raw_train$is_job_offer and using a family of bernoulli 
Using 2250 observations and 119 predictors 
creating 10 initial models of 50 trees 

 folds are stratified by prevalence 
total mean deviance =  0.7719 
tolerance is fixed at  8e-04 
ntrees resid. dev. 
50    0.6888 
now adding trees... 
100   0.6423 
150   0.6098 
200   0.5843 
250   0.5647 
300   0.5493 
350   0.5368 
400   0.5269 
450   0.5182 
500   0.5114 
550   0.5054 
600   0.5005 
650   0.496 
700   0.4923 
750   0.4894 
800   0.4867 
850   0.4844 
900   0.4821 
950   0.4801 
1000   0.4783 
1050   0.4767 
1100   0.4752 
1150   0.4739 
1200   0.4728 
1250   0.4717 
1300   0.4709 
1350   0.4697 
1400   0.4688 
1450   0.4679 
1500   0.4671 
1550   0.4663 
1600   0.466 
1650   0.4654 
1700   0.4648 
1750   0.4644 
1800   0.4638 
1850   0.4634 
1900   0.4629 
1950   0.4622 
2000   0.4619 
2050   0.4614 
2100   0.461 
2150   0.4607 
2200   0.4602 
2250   0.4598 
2300   0.4593 
2350   0.459 
2400   0.4587 
2450   0.4581 
2500   0.4579 
2550   0.4576 
2600   0.4575 
2650   0.457 
2700   0.4566 
2750   0.4565 
2800   0.4564 
2850   0.4561 
2900   0.4558 
2950   0.4556 
3000   0.4554 
3050   0.4552 
3100   0.4549 
3150   0.4548 
3200   0.4546 
3250   0.4545 
3300   0.4542 
3350   0.454 
3400   0.4537 
3450   0.4535 
3500   0.4535 
3550   0.4534 
3600   0.4531 
3650   0.4527 
3700   0.4525 
3750   0.4524 
3800   0.4525 
3850   0.4522 
3900   0.4522 
3950   0.452 
4000   0.4519 
4050   0.4519 
4100   0.4519 
4150   0.4517 
4200   0.4517 
4250   0.4515 
4300   0.4513 
4350   0.4511 
4400   0.4509 
4450   0.4508 
4500   0.451 
4550   0.4507 
4600   0.4505 
4650   0.4504 
4700   0.4504 
4750   0.4502 
4800   0.4501 
4850   0.4499 
4900   0.4499 
4950   0.4498 
5000   0.4496 
5050   0.4496 
5100   0.4496 
5150   0.4494 
5200   0.4492 
5250   0.4493 
5300   0.4492 
5350   0.4492 
5400   0.4493 
5450   0.4491 
5500   0.449 
5550   0.4489 
5600   0.4487 
fitting final gbm model with a fixed number of 5600 trees for jobs_raw_train$is_job_offer
```

And the predictive power over the test set (not used to train the model) is quite promising, throwing an accuracy of 82% to classify correctly job offers and of 88% to correctly classify messages not related to job position openings.

```{r}
> preds <- predict.gbm(job_train.tc5.lr005, job_test.f,n.trees=5600, type="response")
> table(ifelse(preds>0.5,1,0),jobs_raw_test$is_job_offer )
      0   1
  0 601  71
  1  12  66
```
Besides the factors considered relevant by the _GBM_ model are fewer than the ones starred by the ANOVA over the _glm_ algorithm. 

![GBM Relative Feature Influence graph](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/predict.gmb.relevant.factors.png)

The values corresponding to the previous graph for features with positive relative influence reads as the following histogram shows:

```
> summary(job_train.tc5.lr005)
        var      rel.inf
         job 2.798878e+01
       appli 8.651616e+00
     recruit 6.819506e+00
        hire 6.687464e+00
       engin 6.250508e+00
        sale 4.826105e+00
       manag 4.502265e+00
     develop 4.086755e+00
      assist 3.221874e+00
       alert 3.066415e+00
    opportun 2.492939e+00
      design 2.046354e+00
        open 1.763908e+00
      latest 1.721447e+00
        join 1.601509e+00
        full 1.470635e+00
   jobsearch 1.383173e+00
     analyst 1.166508e+00
        bank 1.005532e+00
       check 9.668518e-01
      execut 9.347576e-01
     account 9.190886e-01
        work 9.122087e-01
      custom 9.077618e-01
       locat 4.952171e-01
  specialist 4.835566e-01
       onlin 4.357486e-01
      london 4.244282e-01
       power 3.272297e-01
     compani 3.123811e-01
    freelanc 3.025419e-01
         big 2.351623e-01
       posit 2.017356e-01
     product 1.720707e-01
      friend 1.423758e-01
      better 1.390083e-01
        call 1.383373e-01
         don 1.151938e-01
      regist 9.134123e-02
       staff 7.369652e-02
        feel 7.041889e-02
      salari 6.893690e-02
      websit 6.598764e-02
      career 6.108866e-02
      doctor 5.865416e-02
         day 5.852413e-02
       click 5.285061e-02
     contact 3.937915e-02
     problem 1.746956e-02
        hard 1.195953e-02
      applic 6.722288e-03
      justic 3.463399e-03
        gift 5.630789e-04
```

### GBM Optimisation through factor reduction

Running times are important and they are critical in many applications where deadlines are tight compared with the amount of time that each experiment takes. Another optimization tool provided by the _dismo_ package is the feature simplification. This method however is very costly but one finished, the method will suggest a number of variables to be removed without impacting significantly the model accuracy, saving time in future executions.

However, we will start by removing variables that appeared to have a null contribution to the model variability during the _gradient boosting trees_ step process, obtaining a lighter data set at no accuracy cost at all since all the variables that have positive relative influence are retained within the data set:

```{r}
#Extraction of significative terms to the gbm cross-validation optimisation. 
s <- summary(job_train.tc5.lr005)
rownames(s) <- NULL
#We only retain those variables that have a positive relative influence.
s <- s[s$rel.inf>0,]
fit.gbm.coefficients <- s
s <- NULL

job_train <- get.standard.record(
  columnNames = fit.gbm.coefficients$var
  ,job_train
)

job_test <- get.standard.record(
  columnNames = fit.gbm.coefficients$var
  ,job_test
)

job_train.f <- cbind(jobs_raw_train$is_job_offer,job_train)
```

And the model is redone with the reduced columns, adding a bit more trees to it to compare if any notable improvement is achieved, also increasing the tree complexity to test it:

```{r}
> job_train.tc5.lr003 <- gbm.step(
+ data=job_train.f, gbm.x = 2:ncol(job_train.f), gbm.y = 1,
+ family = "bernoulli", tree.complexity = 8,
+ learning.rate = 0.003, bag.fraction = 0.5)

 GBM STEP - version 2.9 
 
Performing cross-validation optimisation of a boosted regression tree model 
for jobs_raw_train$is_job_offer and using a family of bernoulli 
Using 2250 observations and 53 predictors 
creating 10 initial models of 50 trees 

 folds are stratified by prevalence 
total mean deviance =  0.7719 
tolerance is fixed at  8e-04 
ntrees resid. dev. 
50    0.7132 
now adding trees... 
100   0.6741 
150   0.6452 
200   0.6223 
...
...
7100   0.4522 
fitting final gbm model with a fixed number of 7100 trees for jobs_raw_train$is_job_offer
mean total deviance = 0.772 
mean residual deviance = 0.387 
 
estimated cv deviance = 0.452 ; se = 0.017 
 
training data correlation = 0.733 
cv correlation =  0.66 ; se = 0.019 
 
training data AUC score = 0.914 
cv AUC score = 0.897 ; se = 0.008 
 
elapsed time -  0.25 minutes 
```
![Tree complexity gbm selection](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/gbm_number_trees_8complexity_003lr.png)

The system selects a total of 7,100 trees. And the confusion matrix shows a positive accuracy of 84%, two points better than the previous one, looks like this:
```
     0   1
  0 602  70
  1  11  67
```

As it has been demonstrated, the _dismo_ package proves to be very helpful to help improving the testing results. The simplify method of this package is another way to improve performance by recommending feature reduction. It can be tested by executing the next sentences:

```{r}
variablesToDrop <- 5
job_train.simplified <- gbm.simplify(job_train.tc5.lr003, n.drops = variablesToDrop)
```
Up to 5 variables will be dropped and the model retested for each in the previous case. Since it takes a long time to complete it is better to start with a few drops and increase them maybe exponentially in further steps. In previous executions the system suggested only two drops, but for this case it won't be executed because the improvement is not expected to be important. And then to train the model again with the variables selected by the _gmb.simplify_ method the next commands will do, being `gbm.x = job_train.simplified$pred.list[[1]] ` the key parameter:

```{r}
job_train.simplified.gbm <- gbm.step(
  data=job_train.f, gbm.x = job_train.simplified$pred.list[[1]] , gbm.y = 1,
  family = "bernoulli", tree.complexity = 8,
  learning.rate = 0.003, bag.fraction = 0.5)
```

## Term Frequency – Inverse Document Frequency Approach
The frequency analysis strategy leads to interesting results, more than eigth over each ten outputs are correctly classified. Such accuracy would be surely good enough for the purposes of this amateur exercise. By the way, TF-IDF is a more advanced approach for natural language analysis, and its main difference is that the scores given to each term are relative instead of absolute frequencies. Being relative the preparation analysis shown that even if the data set balance was not influencing the results, the term sparsity and the term complexity had a strong impact on the document term matrices generated using TF-IDF. The list below shows the rebalancing ratio and the corresponding confusion matrix of the preliminary tests:

```
#0.6
#0   1
#0 539  37
#1  74 100

#1
#0   1
#0 519  26
#1  94 111

#0.01 / remo sparse 0.99
#0   1
#0 594  58
#1  19  79
#0.2405063
#Unbalanced data still provides better results.

#0.01 / remo sparse 0.98
#0   1
#0 604  77
#1   9  60
#Sparsity removal offers more balanced results.
```
For this step, the rebalancing function is included again with some minor changes to make it more flexible. As per the results from the initial analysis, the previous _ANOVA_ term selection is replaced by the sparsity reduction functionality of the _tm_ package through the _Document Term Matrix_ class methods. The rebalancing factor is set to 0.01, meaning that the data won't be actually rebalanced.

```{r}
#REBALANCING
#No rebalancing
#Factor -> jobs/nojobs
RebalancingFactor = 0.01 

#Which messages for training are jobs offers and which are not.
indexj1 <- which (jobs_raw_train$is_job_offer==1)
indexj0 <- which (jobs_raw_train$is_job_offer==0)
j1 <- jobs_raw_train[indexj1]

#Number of rows to get:
RowsToInclude <- min(nrow(jobs_raw_train),nrow(j1)/RebalancingFactor)
set.seed(12345)
if (RowsToInclude>=nrow(jobs_raw_train)){
  j0 <- jobs_raw_train
}else{
  j0 <- jobs_raw_train[sample(indexj0, RowsToInclude)]
}

set.seed(12345)
#Tweet and other Twitter objects collection:
job_train.tfidf <- sample(rbind (j1,j0))

#Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)

#Document term  matrix
#Now an additional DTM is created containing the TF-IDF scores instead of term frequencies.
#Most sparse terms are also discarded.
job_train.tfidf.corpus  <- Corpus(VectorSource(job_train.tfidf$textProcessed))
job_train.tfidf.dtm <- getTfidffromCorpus(job_train.tfidf.corpus)
job_train.tfidf.dtm.df <- as.data.frame(as.matrix(job_train.tfidf.dtm))
job_train.tfidf.dtm.df <- as.data.table(job_train.tfidf.dtm.df)
job_train.tfidf.dtm.nonsparse  <- removeSparseTerms(job_train.tfidf.dtm,0.98)
job_train.tfidf.dtm.nonsparse.dt <- as.data.table(as.data.frame(as.matrix(job_train.tfidf.dtm.nonsparse)))

job_test.tfidf.corpus  <- Corpus(VectorSource(jobs_raw_test$textProcessed))
job_test.tfidf.dtm <- getTfidffromCorpus(job_test.tfidf.corpus)
job_test.tfidf.dtm.df <- as.data.frame(as.matrix(job_test.tfidf.dtm))
job_test.tfidf.dtm.df <- as.data.table(job_test.tfidf.dtm.df)
job_test.tfidf.dtm.df <- get.standard.record(colnames(job_train.tfidf.dtm.df),job_test.tfidf.dtm.df)
job_test.tfidf.dtm.nonsparse.dt <- get.standard.record(colnames(job_train.tfidf.dtm.nonsparse.dt),job_test.tfidf.dtm.df)

#The fit lm is a generic way to test the predictive potential of the data...
fit.lm <- lm(job_train.tfidf$is_job_offer ~ . ,data=job_train.tfidf.dtm.nonsparse.dt)
p <- predict(fit.lm,job_test.tfidf.dtm.nonsparse.dt)
table(ifelse(p>=0.5,1,0),jobs_raw_test$is_job_offer)
```

With the new TF-IDF objects, the dimensionality reduction needs to be done before the document term matrix is created. As foresaid, the sample rebalancing did not offer a good approach, while sparsity reduction prior to calculate the terms TF-IDF scores lead to much better preliminary _lm_ predictions. For that reason the predictive potential of the data prepared in this manner is the next step the project will examine.

The source code for this section is here:
https://github.com/gonzsanc/kschool_data_science_master_project/blob/master/04_Twitter_Data_Science/Twitter_006_004_Model_Optimization_I.R