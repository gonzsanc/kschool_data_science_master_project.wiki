## Factor Reduction

Several methods have been tried to reduce dimensionality beyond the reduction to the most significant terms of the term document matrix. This significance has been found by applying ANOVA variability analysis to the training sample:

1. PCA (Principal Component Analysis)
2. LSA (Latent Semantic Analysis)
3. Text Mining sparsity filtering
4. Decision trees
5. Linear regression coefficient analysis
6. Sample data set rebalancing to find an optimal ration between positive and negative records.

All of the previos techniques have not improved the results. Probably the data set is still small (3,000 messages in all), and what it would be adivsable is to increase the samples in order to get better fit models. Maybe, one of the more intersting pieces of code wrote is the rebalancing algorithm improvement that is presented next:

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

Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)

j1 <- sample.job.messages.dtm[indexj1,]
set.seed(12345)
j0 <- sample.job.messages.dtm[sample(indexj0,RowsToInclude),]
#Term document matrix with term frequencies per document:
job_train <- do.call(tm:::c.DocumentTermMatrix, list(j0,j1) )
set.seed(12345)
job_train <-job_train [sample(c(seq(1,job_train$nrow))),]

Explicitly: Not using those datasets anymore..
rm(j0)
rm(j1)
#Optionally removing sparsity (a bit improves the results, but it generally makes it worse):
job_train  <- removeSparseTerms(job_train,0.995)
```