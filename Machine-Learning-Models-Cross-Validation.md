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

So, for now the current variable _job_train.f_ contains the aforementioned document term matrix set plus an additional column that indicates whether the document is a job vacancy tweet or not. The level 1 corresponds to job offers and the level 0 to other message types. The only data reduction is coming from the _ANOVA_ analysis results consisting on the massive term removal from the _DTM_ dataframe that has left the next terms while omitting the rest:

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