The las chapter models reached a TP hit rate of 84% and an even higher rate of TN predictions close to 90%. It is a good accuracy level and it was achieved by using term frequency as the topic information driver, and reducing dimensionality selecting variables which linear regression's p-value was lower than 0.05.

At the end of the chapter, the TF-IDF (term frequency - inverse document frequency) technique has been introduced to be used in this chapter. The initial idea is to run more different machine learning models instead of testing different data sizes and tuning the data structure over and over. Only the minimum preparation processes have been carried out, using _logistic regression_ `fit.glm <- glm(f ,data = job_train.tfidf.dtm.nonsparse.dt, family = "binomial")`in this case to iterate over the sparsity rate and find an acceptable true positive rate. Some of the results are shown in the next table:

```
       TPRatio sparsity  TN  FP  FN TP
1    0.9000000    0.900 610   3 107 30
..   .........    .........   . ... ...
55   0.9000000    0.954 610   3 107 30
56   0.8333333    0.955 607   6 101 36
..   .........    .........   . ... ...
71   0.8636364    0.970 607   6  93 44
..   .........    .........   . ... ...
81   0.8474576    0.980 604   9  78 59
..   .........    .........   . ... ...
84   0.8305085    0.983 603  10  78 59
..   .........    .........   . ... ...
97   0.5679012    0.996 578  35  56 81
98   0.3188406    0.997 566  47  68 69
99   0.1388889    0.998 551  62  65 72
100 -0.9047619    0.999 493 120  74 63
```
The sparsity coefficient chosen is 0.98, that even if the TP hit ratio is a bit lower than the 0.970 one, the TP absolute number is higher than it by over 35%.

## Decision Trees

### Classification with Oblique Classification Tree
An alternative to traditional decision tress are oblique classification trees which partitions are not necessarily binary, but oblique to the axis instead.

```{r}
library(oblique.tree)
N=nrow(job_train.tfidf)
fit.oblique.tree <-oblique.tree ( as.factor(is_job_offer) ~., data = job_train.tfidf.dtm.nonsparse.dt.f
                                ,oblique.splits = "only",
                                control = tree.control (nobs =N ,mincut =60) , 
                                split.impurity ="deviance")
```

And the decision tree returns the following output distinguishing between 1 and 0:
```  
1) 1.94-0.63appli-0.15design+2.6doctor+0.25don-0.02driver-0.39engin+0.39good+0.09great-0.31hire-0.86job-  0.31manag+0.17offic-0.34sale+0.38student+0.07teacher-0.02time+0.21today+0.26will+0.51work<0 --> 1 
0) 1.94-0.63appli-0.15design+2.6doctor+0.25don-0.02driver-0.39engin+0.39good+0.09great-0.31hire-0.86job-0.31manag+0.17offic-0.34sale+0.38student+0.07teacher-0.02time+0.21today+0.26will+0.51work>=0 --> 0
```
The confusion matrix shows a low hit ratio with more false positives than true ones. This model is not suitable for the problem of classifying job offer tweets:
```{r}
pred <-predict (fit.oblique.tree , newdata = job_test.tfidf.dtm.nonsparse.dt.f,type ="class")
table(job_test.tfidf.dtm.nonsparse.dt.f$is_job_offer,pred , dnn =c("Observed Class","Predicted Class" ))

#The classification tree is not influenced by the sparsity.
#               Predicted Class
#Observed Class   0   1
#             0 597  16
#             1  76  61
```

The results above are not quite different from the basic conditional inference trees (that will be omitted by its similarity), and a different approach is found desiderable to reach higher accuracy levels. The graph below shows the results coming from a regular conditional inference tree.

![Conditional Inference Tree](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/ctree_jobs.png)

Full size image: [here](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/ctree_jobs.png)

### Evolutionary Learning Trees
While the common classification trees focus on local forward stepwise inference, evolutionary classification and regression trees algorithms work on more nodes than the next one, offering global inference features such as linear regression models, and even more interesting because the tree predictions may not be linear if required.

The R package _evtree_ provides a set of methods to produce both classification and regression trees. The next example shows the results of a tree model that obviously has a quite higher prediction power (71% of true positives). The drawdown of evolutionary trees is the processing and time requirements which are high, in contrast with the almost instant response of regular conditional trees.

```{r}
#https://cran.r-project.org/web/packages/evtree/vignettes/evtree.pdf
install.packages("evtree")
library(evtree)

#Model parameters definition (increased default maxdepth and ntrees).
evtc <- evtree.control (minbucket = 7L, minsplit = 20L, maxdepth = 5,
                        niterations = 10000L, ntrees = 1000L, alpha = 1)
fit.evtree <- evtree (is_job_offer ~., data = job_train.tfidf.dtm.nonsparse.dt.f,
                control =evtc )

#This process takes over 10 minutes to complete...
save(fit.evtree,file="fit.evtree.rda")
pred <- predict(fit.evtree,job_test.tfidf.dtm.nonsparse.dt)
table(ifelse(pred>=0.5,1,0),jobs_raw_test$is_job_offer)
#0   1
#0 598  79
#1  15  58
plot(fit.evtree)
```

The graph generated is like follows:

![Evolutionary tree graph](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/evtree_graph.png)

After testing three different conditional tree paradigms, only one of them seems to provide an useful resource to this project, even if the processing power required is higher than other models, and the current parameters must be still optimized to attain an accuracy similar to the preceden gradient boosting models. The research will continue with other type of algorithms.

## Support Vector Machines
By using the _kernel trick_, support vector machines offer an unique approach tweaking the data moving it to different dimensions and allowing to ignore the actual dimensionality of the data. The classification hyperplanes cut through the existing dimensions in ways that won't be possible otherwise. Classes that are mixed are taken to dimensions where they are not combined anymore.

For this exercise the C-classification SVM type is used applying a polynomial kernel and the results are show below:

```{r}
require(e1071)
fit.svm <- svm(as.factor(is_job_offer) ~.
               , data = job_train.tfidf.dtm.nonsparse.dt.f, 
               kernel = "polynomial",type="C-classification"
               ,degree=4)

pred <- predict(fit.svm,job_test.tfidf.dtm.nonsparse.dt)
tab <- table(pred,jobs_raw_test$is_job_offer)
tab
#red   0   1
#0 600  77
#1  13  60
#1- tab[2]/tab[4]
#0.7833333 <-- accuracy for positive predictions

summary(fit.svm)
#Parameters:
#  SVM-Type:  C-classification 
#SVM-Kernel:  polynomial 
#cost:  1 
#degree:  4 
#gamma:  0.05263158 
#coef.0:  0 

#Number of Support Vectors:  859
#( 423 436 )
#Number of Classes:  2 

#Levels: 
#  0 1
```
This model predicts TP by 78%, being also a good candidate among the current Machine Learning methods tried so far. SVM allow custom functions as described by the article on http://www.r-bloggers.com/learning-kernels-svm/ for instance. SVM models seem to be really complex to exploit and understand correctly. All the introductory tutorials and books checked have very similar examples that could not outperform the previous example. The many trials performed with other approaches threw worse results and the feeling  that, again, rebalancing the samples could improve the results or that there is missing data. Besides, tuning SVMs appears to be very complex and hard to understand correctly at this stage. Also to stress the website http://svms.org/tutorials/ that has several good papers, tutorials and book references, ranging from apprentice to advanced levels, about support vector machines and their applications. Searching Google one can also find interesting documents covering text and topic classification with SVMs.

As an example, the _kernlab_ library performed worse and returned results probably because the data was not optimal:
```{r}
require (kernlab)
fit.rvm <- rvm (is_job_offer ~ .,
             data = job_train.tfidf.dtm.nonsparse.dt.f,
             kernel =rbfdot ,
             kpar =list( sigma =0.5) ,
             cross =10)

pred <- predict(fit.rvm,job_test.tfidf.dtm.nonsparse.dt)
tab <- table(ifelse(pred>=0.5,1,0),jobs_raw_test$is_job_offer)
tab
#   0   1
#0 613 131
#1   0   6
```

And changing the kernel to polynomial the machine raised and exception probably due to the sample quality:

```{r}
fit.rvm.poly <- rvm (is_job_offer ~ .,
                data = job_train.tfidf.dtm.nonsparse.dt.f,
                kernel =polydot ,
                kpar =list(degree=3, offset=2, scale=1.5) ,
                cross =2)
save (fit.rvm.poly,file="fit.rvm.poly.rda")
pred <- predict(fit.rvm.poly,job_test.tfidf.dtm.nonsparse.dt)
tab <- table(ifelse(pred>=0.2,1,0),jobs_raw_test$is_job_offer)
tab

#Error in chol.default(crossprod(Kr)/var + diag(1/thetatmp)) : 
#the leading minor of order 4 is not positive definite
```

## Neural Networks

Unlike SVMs, neural networks are more intuitive. The tests performed with them had superior results compared to SVMs, at least, assumming that the model was not overfitting that, on the other hand, at least independent test data was used to verify the model trained previously. The models are very good at predicting negatives which number in the samples are notabily superior. Their capacity for predicting TPs is also outstanding and a new comparison with rebalanced data, or at least with more positive samples would be a good thing, because it seems the proportions between correctly predicted positives and negatives are blanced, meaning that a much higher proportion of positives, which are a minority within the data, are marked as negatives. Nonetheless, the available resources have been used to understand the models and how to tune them in first place.

The [Stuttgart Neural Network Simulator](http://dicits.ugr.es/software/RSNNS/) package comes with a variety of neural networks model. The first one chosen is the recurrent Elman neural network which special ability is having a sense of memory and time. It incorporates context neurons that retain the state of the previous steps, allowing neurons not to be only activated forward stepwise but in any direction, even in loops, acting more globally than other machine learning models.

```{r}
#https://cran.r-project.org/web/packages/RSNNS/RSNNS.pdf
#install.packages("RSNNS")
require(RSNNS)

#Rule-of-thumb-> 1 layer and neurons = (nbr of dependent + nbr of independent variables)/2.
number_of_layers <- 1
neurons_per_layer <- ceiling(ncol(job_train.tfidf.dtm.nonsparse.dt.f)/1) # 1:1 ratio performed better than 1/2

#In most cases its accuracy ranges between 80 and 90% on out-of-the sample test data positive prediction!!.
fit.elman <- elman(job_train.tfidf.dtm.nonsparse.dt,job_train.tfidf.dtm.nonsparse.dt.f$is_job_offer
               ,size =c(number_of_layers ,neurons_per_layer) ,
               learnFuncParams =c (0.001) ,
               maxit =1000)
pred <- predict(fit.elman,job_test.tfidf.dtm.nonsparse.dt)
tab <- table(ifelse((pred)>0.5,1,0),jobs_raw_test$is_job_offer)
tab
     0   1
  0 601  65
  1  12  72

> 1-tab[2]/tab[4]
[1] 0.8333333
```

```
> summary(elman)

SNNS network definition file V1.4-3D
generated at Tue Mar 22 23:43:52 2016

network name : RSNNS_untitled
source files :
no. of units : 62
no. of connections : 502
no. of unit types : 0
no. of site types : 0

learning function : JE_BP
update function   : JE_Order

unit default section :
act      | bias     | st | subnet | layer | act func     | out func
---------|----------|----|--------|-------|--------------|-------------
 1.00000 |  0.00000 | i  |      0 |     1 | Act_Logistic | Out_Identity 
---------|----------|----|--------|-------|--------------|-------------


unit definition section :

no. | typeName | unitName | act      | bias     | st | position | act func     | out func | sites
----|----------|----------|----------|----------|----|----------|--------------|----------|-------
  1 |          | inp1     |  0.00000 |  0.98637 | i  |  1, 1, 0 | Act_Identity |          | 
  2 |          | inp2     |  0.00000 |  0.29763 | i  |  1, 2, 0 | Act_Identity |          | 
  3 |          | inp3     |  0.00000 | -0.37212 | i  |  1, 3, 0 | Act_Identity |          | 
  4 |          | inp4     |  0.00000 |  0.49183 | i  |  1, 4, 0 | Act_Identity |          | 
  5 |          | inp5     |  0.00000 |  0.65174 | i  |  1, 5, 0 | Act_Identity |          | 
  6 |          | inp6     |  0.00000 | -0.41423 | i  |  1, 6, 0 | Act_Identity |          | 
  7 |          | inp7     |  0.00000 | -0.99913 | i  |  1, 7, 0 | Act_Identity |          | 
  8 |          | inp8     |  0.00000 | -0.89935 | i  |  1, 8, 0 | Act_Identity |          | 
  9 |          | inp9     |  0.00000 |  0.12944 | i  |  1, 9, 0 | Act_Identity |          | 
 10 |          | inp10    |  0.00000 | -0.78321 | i  |  1,10, 0 | Act_Identity |          | 
 11 |          | inp11    |  0.00000 | -0.17448 | i  |  1,11, 0 | Act_Identity |          | 
 12 |          | inp12    |  0.00000 |  0.31233 | i  |  1,12, 0 | Act_Identity |          | 
 13 |          | inp13    |  0.00000 | -0.61908 | i  |  1,13, 0 | Act_Identity |          | 
 14 |          | inp14    |  0.00000 | -0.08338 | i  |  1,14, 0 | Act_Identity |          | 
 15 |          | inp15    |  0.00000 |  0.96836 | i  |  1,15, 0 | Act_Identity |          | 
 16 |          | inp16    |  0.00000 | -0.47535 | i  |  1,16, 0 | Act_Identity |          | 
 17 |          | inp17    |  0.00000 |  0.18482 | i  |  1,17, 0 | Act_Identity |          | 
 18 |          | inp18    |  0.00000 | -0.51514 | i  |  1,18, 0 | Act_Identity |          | 
 19 |          | inp19    |  0.00000 |  0.95434 | i  |  1,19, 0 | Act_Identity |          | 
 20 |          | hid11    |  0.94913 |  0.81021 | h  |  7, 1, 0 |||
 21 |          | hid21    |  0.22716 | -0.43489 | h  | 13, 1, 0 |||
 22 |          | hid22    |  0.62244 |  0.37245 | h  | 13, 2, 0 |||
 23 |          | hid23    |  0.43049 | -0.96311 | h  | 13, 3, 0 |||
 24 |          | hid24    |  0.52775 | -0.71025 | h  | 13, 4, 0 |||
 25 |          | hid25    |  0.57428 |  0.50788 | h  | 13, 5, 0 |||
 26 |          | hid26    |  0.20265 | -0.79577 | h  | 13, 6, 0 |||
 27 |          | hid27    |  0.03475 | -0.03129 | h  | 13, 7, 0 |||
 28 |          | hid28    |  0.32394 | -0.58496 | h  | 13, 8, 0 |||
 29 |          | hid29    |  0.44171 | -0.10715 | h  | 13, 9, 0 |||
 30 |          | hid210   |  0.15107 | -0.85671 | h  | 13,10, 0 |||
 31 |          | hid211   |  0.58790 |  0.09054 | h  | 13,11, 0 |||
 32 |          | hid212   |  0.12997 | -0.86750 | h  | 13,12, 0 |||
 33 |          | hid213   |  0.47628 | -0.09425 | h  | 13,13, 0 |||
 34 |          | hid214   |  0.87217 |  0.81601 | h  | 13,14, 0 |||
 35 |          | hid215   |  0.09241 |  0.91031 | h  | 13,15, 0 |||
 36 |          | hid216   |  0.63864 |  0.96743 | h  | 13,16, 0 |||
 37 |          | hid217   |  0.13827 | -0.17488 | h  | 13,17, 0 |||
 38 |          | hid218   |  0.81027 | -0.37541 | h  | 13,18, 0 |||
 39 |          | hid219   |  0.18180 |  0.01146 | h  | 13,19, 0 |||
 40 |          | hid220   |  0.32218 |  0.04627 | h  | 13,20, 0 |||
 41 |          | out1     |  0.06691 |  1.00484 | o  | 19, 1, 0 | Act_Identity |          | 
 42 |          | con11    |  1.29292 |  0.50000 | sh  |  4,22, 0 | Act_Identity |          | 
 43 |          | con21    |  0.31584 |  0.50000 | sh  | 10,22, 0 | Act_Identity |          | 
 44 |          | con22    |  0.87422 |  0.50000 | sh  | 10,23, 0 | Act_Identity |          | 
 45 |          | con23    |  0.62248 |  0.50000 | sh  | 10,24, 0 | Act_Identity |          | 
 46 |          | con24    |  0.76825 |  0.50000 | sh  | 10,25, 0 | Act_Identity |          | 
 47 |          | con25    |  0.81871 |  0.50000 | sh  | 10,26, 0 | Act_Identity |          | 
 48 |          | con26    |  0.28620 |  0.50000 | sh  | 10,27, 0 | Act_Identity |          | 
 49 |          | con27    |  0.05050 |  0.50000 | sh  | 10,28, 0 | Act_Identity |          | 
 50 |          | con28    |  0.47317 |  0.50000 | sh  | 10,29, 0 | Act_Identity |          | 
 51 |          | con29    |  0.62883 |  0.50000 | sh  | 10,30, 0 | Act_Identity |          | 
 52 |          | con210   |  0.21737 |  0.50000 | sh  | 10,31, 0 | Act_Identity |          | 
 53 |          | con211   |  0.82227 |  0.50000 | sh  | 10,32, 0 | Act_Identity |          | 
 54 |          | con212   |  0.18340 |  0.50000 | sh  | 10,33, 0 | Act_Identity |          | 
 55 |          | con213   |  0.68415 |  0.50000 | sh  | 10,34, 0 | Act_Identity |          | 
 56 |          | con214   |  1.24418 |  0.50000 | sh  | 10,35, 0 | Act_Identity |          | 
 57 |          | con215   |  0.13463 |  0.50000 | sh  | 10,36, 0 | Act_Identity |          | 
 58 |          | con216   |  0.92329 |  0.50000 | sh  | 10,37, 0 | Act_Identity |          | 
 59 |          | con217   |  0.19449 |  0.50000 | sh  | 10,38, 0 | Act_Identity |          | 
 60 |          | con218   |  1.16337 |  0.50000 | sh  | 10,39, 0 | Act_Identity |          | 
 61 |          | con219   |  0.25542 |  0.50000 | sh  | 10,40, 0 | Act_Identity |          | 
 62 |          | con220   |  0.45563 |  0.50000 | sh  | 10,41, 0 | Act_Identity |          | 
----|----------|----------|----------|----------|----|----------|--------------|----------|-------
```

A more generic neural network implementation is the gnrr package, the first one that was actually tried for this exercise, and with a more than decent 75-80% hit ratio achieved.

```{r}
#install.packages ("grnn")
require(grnn)

grnn_fit.basic <- learn (job_train.tfidf.dtm.nonsparse.dt.f)
grnn_fit <- smooth (grnn_fit.basic , sigma = 1.2)

#The predict function does not work for this package, the guess one is used instead...
for (i in 1:nrow(job_test.tfidf.dtm.nonsparse.dt))
{
  pred [i]<-guess(grnn_fit,as.matrix(job_test.tfidf.dtm.nonsparse.dt[i,]))

}
tab <- table(ifelse((pred)>0.5,1,0),jobs_raw_test$is_job_offer)
tab
#0   1
#0 599  78
#1  14  59
#  0.2372881
```
The confusion matrix shows also quite good results, and definitively the neural networks should be added to the toolbox.

## Random Forests

To finish up, random forests are exposed. After working with the library, it seems the equivalent Python's RF library has more predictive power and tuning paramenters. It would be advisable to perform the same test using the mentioned Python library too. However the TP accuracy is over 75% and the overal classification error rate bellow 20%. The rebalancing factor was adjusted and the data sample regenerated to obtain this model `RebalancingFactor = 0.6`.

```{r}
library(randomForest)

> fit.rf <- randomForest(
  as.factor(is_job_offer) ~ ., data = job_train.tfidf.dtm.nonsparse.dt.f
  , importance =T, ntree=500, proximity=T,oob.prox=T
  )

> fit.rf
Call:
 randomForest(formula = as.factor(is_job_offer) ~ ., data = job_train.tfidf.dtm.nonsparse.dt.f,      importance = T, ntree = 500, proximity = T, oob.prox = T) 
               Type of random forest: classification
                     Number of trees: 500
No. of variables tried at each split: 4

        OOB estimate of  error rate: 17.99%
Confusion matrix:
    0   1 class.error
0 421  65   0.1337449
1  75 217   0.2568493
```
With Random Forest is also easy to see the importance of each variable.

![Random Forest Variable Importance](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/randomforest_var_importance.jpeg)

The source code generated for this page is **[here](https://github.com/gonzsanc/kschool_data_science_master_project/blob/master/04_Twitter_Data_Science/Twitter_006_005_Model_Optimization_II.R)**,