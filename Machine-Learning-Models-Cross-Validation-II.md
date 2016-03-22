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
