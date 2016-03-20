The las chapter models reached a TP hit rate of 84% and an even higher rate of TN predictions close to 90%. It is a good accuracy level and it was achieved by using term frequency as the topic information driver, and reducing dimensionality selecting variables which linear p-value was lower than 0.05.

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