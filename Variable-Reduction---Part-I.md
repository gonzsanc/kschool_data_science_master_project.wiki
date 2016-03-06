In the [previous section](https://github.com/gonzsanc/kschool_data_science_master_project/wiki/Data-Science-for-Twitter) it has been achieved an acceptable AUC of over 78% for the logistic regression, and a 64% accuracy with the Naive Bayes Classificator. To do that only word frequencies within message texts have been used ignoring the rest of variables gathered from Twitter and the weight that each word may have over each topic. The outpus generated in that section have been put [here](https://onedrive.live.com/redir?resid=E6AE5490ACB22C0A!16237&authkey=!AOgj0venz69SDvU&ithint=folder%2crda) in _rda_ format. Those will be used in this section.

## Irrelevant variable removal

Removing irrelevant features improves the system's accuracy because it does not support anymore the effects that those variables produce on the model. This way the model will learn only from the components belonging to the signal the model is meant to be based upon. 

The current sample has a total of 3,000 analyzed tweets having a total of 6,324 different stemmed terms throughout them.

```
<<DocumentTermMatrix (documents: 3000, terms: 6324)>>
Non-/sparse entries: 20433/18951567
Sparsity           : 100%
Maximal term length: 26
```

There are twice as many terms than documents. In other words, the number of variables is twice the number of available samples. There is no doubt that a significative reduction of variables will likely improve the model consistency. Looking at the previous section ANOVA table is a quite straightforward method to select relevant items and discard others without apprently significant influence on the decision model.

```
Analysis of Variance Table

Response: jobs_raw_train$is_job_offer
           Df  Sum Sq Mean Sq  F value    Pr(>F)    
appli       1 18.9570 18.9570 354.5494 < 2.2e-16 ***
alert       1 14.4723 14.4723 270.6718 < 2.2e-16 ***
job         1 10.7402 10.7402 200.8727 < 2.2e-16 ***
administr   1  6.0988  6.0988 114.0644 < 2.2e-16 ***
recruit     1  5.8491  5.8491 109.3938 < 2.2e-16 ***
develop     1  4.3088  4.3088  80.5872 < 2.2e-16 ***
advisor     1  3.7613  3.7613  70.3470 < 2.2e-16 ***
assist      1  2.6992  2.6992  50.4827 1.814e-12 ***
engin       1  2.6007  2.6007  48.6409 4.508e-12 ***
area        1  2.4478  2.4478  45.7804 1.859e-11 ***
locat       1  2.3612  2.3612  44.1618 4.152e-11 ***
center      1  2.3349  2.3349  43.6697 5.303e-11 ***
exp         1  2.2854  2.2854  42.7426 8.411e-11 ***
opportun    1  2.1334  2.1334  39.9004 3.469e-10 ***
jobsearch   1  2.1201  2.1201  39.6517 3.927e-10 ***
execut      1  2.0349  2.0349  38.0581 8.712e-10 ***
hire        1  2.0049  2.0049  37.4970 1.154e-09 ***
freelanc    1  1.9228  1.9228  35.9623 2.490e-09 ***
latest      1  1.8506  1.8506  34.6108 4.908e-09 ***
manag       1  1.8052  1.8052  33.7629 7.519e-09 ***
vacanc      1  1.6885  1.6885  31.5805 2.259e-08 ***
custom      1  1.6602  1.6602  31.0495 2.953e-08 ***
analyst     1  1.5221  1.5221  28.4673 1.092e-07 ***
design      1  1.4153  1.4153  26.4692 3.013e-07 ***
central     1  1.4084  1.4084  26.3406 3.217e-07 ***
cdl         1  1.3359  1.3359  24.9850 6.422e-07 ***
agent       1  1.1405  1.1405  21.3310 4.178e-06 ***
corpor      1  1.0940  1.0940  20.4609 6.542e-06 ***
consult     1  1.0059  1.0059  18.8124 1.534e-05 ***
account     1  1.0022  1.0022  18.7438 1.589e-05 ***
skill       1  0.9935  0.9935  18.5808 1.729e-05 ***
full        1  0.9136  0.9136  17.0867 3.759e-05 ***
dalla       1  0.8158  0.8158  15.2571 9.779e-05 ***
associ      1  0.8124  0.8124  15.1941 0.0001011 ***
view        1  0.8061  0.8061  15.0768 0.0001075 ***
cashier     1  0.7869  0.7869  14.7170 0.0001298 ***
technician  1  0.7499  0.7499  14.0250 0.0001869 ***
tech        1  0.6558  0.6558  12.2658 0.0004742 ***
hospit      1  0.6245  0.6245  11.6803 0.0006477 ***
healthcar   1  0.6205  0.6205  11.6060 0.0006739 ***
specialist  1  0.6181  0.6181  11.5599 0.0006907 ***
fit         1  0.6103  0.6103  11.4141 0.0007467 ***
commerci    1  0.6048  0.6048  11.3109 0.0007890 ***
compani     1  0.6036  0.6036  11.2886 0.0007985 ***
join        1  0.6020  0.6020  11.2582 0.0008115 ***
manufactur  1  0.5875  0.5875  10.9872 0.0009383 ***
posit       1  0.5757  0.5757  10.7663 0.0010563 ** 
want        1  0.5688  0.5688  10.6381 0.0011315 ** 
london      1  0.5668  0.5668  10.6014 0.0011540 ** 
properti    1  0.5651  0.5651  10.5691 0.0011742 ** 
secur       1  0.5586  0.5586  10.4478 0.0012533 ** 
repres      1  0.5506  0.5506  10.2977 0.0013587 ** 
gift        1  0.5271  0.5271   9.8581 0.0017222 ** 
right       1  0.5264  0.5264   9.8449 0.0017345 ** 
descript    1  0.5118  0.5118   9.5721 0.0020102 ** 
unit        1  0.4947  0.4947   9.2522 0.0023909 ** 
staff       1  0.4770  0.4770   8.9208 0.0028629 ** 
product     1  0.4578  0.4578   8.5618 0.0034820 ** 
architect   1  0.4474  0.4474   8.3670 0.0038734 ** 
need        1  0.4292  0.4292   8.0271 0.0046670 ** 
NA                                                  
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```

From more than 6,000 stemmed terms now the sample will only work with 60 of them. With this simple step the elements to study have been reduced by two orders taking only those which p-value is lower than 0.01.

Another existing problem is that each tweet has a specific group of terms, not necessarily shared with the other tweets. In particular, it is not guaranteed that between two randomly selected sets the terms contained within will be the same. This is a problem because in this model the terms are the variables and for this reason it is expected that the same variables must exist in each of the samples to study. To solve this issue, all the samples will be transformed into a standard record, a table which columns will be a fixed set of terms. The terms will be those selected from the ANOVA table above to ensure no irrelevant features creep in. For that purpose the next functions will be used.

```{r}
#Generates a standard record
#This function takes a dataframe and a list of columns
#Only those columns of the dataframe matching the list are preserved, the rest are removed.
#The columns from the list missing in the dataframe are dynamically added with value equal to zero.
get.standard.record <- function(columnNames,dataFrame){
  
  dataFrame <- as.data.frame(dataFrame)
  #print (dataFrame)

  cols <- !(names(dataFrame) %in% columnNames)
  for(i in names(dataFrame)[cols]) {
    dataFrame[,i] <- NULL
  }

  cols <- jobs_signficative_terms[!(columnNames %in% names(dataFrame))]
  for(i in cols) {
    dataFrame[,i] <- 0
  }
  
  dataFrame <- dataFrame[,order(names(dataFrame))]
  
  return (dataFrame)
}
```

The precedent function could be improved to handle those term document matrices not containing any of the provided terms. For the purpose of this study it is not needed. Now with the previous function equal structure data sets are always assured solving in this way any variable difference related warning and error that could be caused by data sets with different features processed in predicitve models. Notice also that the column names are sorted ascending to prevent issues related to misplaced columns. To take one example, the _job_test_ object is a lisft from a tem documen matrix that has several thousand columns, but it does not has the "NA" one which is included in the ANOVA list of relevant terms, corresponding to the variable _jobs_signficative_terms_. In order to convert the _job_test_ list into the standard record structure and extract its column names, it is only needed to write the next line:

```{r}
> colnames(get.standard.record(jobs_signficative_terms,job_test))

[1] "account"    "administr"  "advisor"    "agent"      "alert"      "analyst"   
[7] "appli"      "architect"  "area"       "assist"     "associ"     "cashier"   
[13] "cdl"        "center"     "central"    "commerci"   "compani"    "consult"   
[19] "corpor"     "custom"     "dalla"      "descript"   "design"     "develop"   
[25] "engin"      "execut"     "exp"        "fit"        "freelanc"   "full"      
[31] "gift"       "healthcar"  "hire"       "hospit"     "job"        "jobsearch" 
[37] "join"       "latest"     "locat"      "london"     "manag"      "manufactur"
[43] "NA"         "need"       "opportun"   "posit"      "product"    "properti"  
[49] "recruit"    "repres"     "right"      "secur"      "skill"      "specialist"
[55] "staff"      "tech"       "technician" "unit"       "vacanc"     "view"      
[61] "want"      
```

## Logistic Regression
The sample has been divided in two parts. The first one is to train the model and has a total of 2,250 rows. The second one is intended to test and verify the model and has 750 rows. Both samples have been generated using a random selection of the complete set of extracted tweets.

The model tries to predict whether a message is a job offer or not. The only variables used to predict are term frequencies so far. It would be interesting to include additional generic features that trascend the specific captured tweets, also balancing the sample and verifying how transformed data will respond to various models. The first step has been to reduce the dimensionality by taking only those terms(columns in our dataset) that appeared on the ANOVA table, causing any degree of variability on the data and p-value under 0,01.

After reducing the features to the selected terms from the ANOVA table, the prediction accuracy is improved and the main accuracy reaches an precision of 88.93%. However the positive precision accuracy rate is still good but not impressive(71,05%). The ROC's AUC is now 87.31%. All the calculus have been done on a different data set not used during the training process.

```{r}
Call:
glm(formula = jobs_raw_train$is_job_offer ~ ., family = binomial(link = "logit"), 
    data = as.data.frame(job_train))

> confusionMatrix(jobs.fitted.results,jobs_raw_test$is_job_offer,positive = "1" )$table
        Reference
Prediction   0   1
         0 591  61
         1  22  76
```
ROC curve and AUC level in red.
![ROC curve AUC](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/roc_logistic_02.png)