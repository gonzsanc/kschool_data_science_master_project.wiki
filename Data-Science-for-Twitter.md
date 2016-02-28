When working with data from a company's accounting department, if the data analyzed proceeds from the shop's checkout. In these cases, of course the data must be adapted to a format compatible with the system used to analyze, and more generally manage that data. But, with Twitter, the approach changes a little as the data scientist does not own neither the data nor control and predetermine its origins and contents. Twitter is a constant data flow randomly generated, without any predefined purpose other than serving as a, precisely, communication channel for everyone willing to publish.

Twitter is not unique at this, consider the energy flow coming from the Sun, the atmospheric cycles, population and forest growths. Countless cases exists where we can only act as passive subject or humbly making questions at best, expecting some kind of useful response. Conversely, man-made objects are symetric, systems are regular and predictable, often as accessible as possible by other humans. But as the research starts to row away from the surface, reality becomes suddenly complex and the limits that define each system simply appear blurred.

**Machine Learning** methodologies are good to handle, analyze, describe and predict very complex data. Machine Learning sometimes explains the data, offering an interpretation of the inputs. Other times Machine Learning only answers a question but refuses to share its opinion on it. Data scientists believe in the response because they know the algorithms that lie behind, they trust in its effectiveness. _Information retrieval_ constitutes per se a complete methodology. One of the challenges when studying Twitter is how to tackle thousands of different features to analyze, because each single word becomes a variable to analyze. Obtaining an acceptable performance implies adding to the the tool set _dimensionality reduction_ techniques, feature selection, strong data cleansing processes and continuous refinements.

## Signal vs Noise & Jobs vs Works ##

![Twitter wordcloud - Jobs vs Noise](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/jobs_noise_wordclouds.png)

**Overfitting** means that for a statistical model it only predicts data from the sample used within the study but that it is not able to predict nor describe other data, in particular, test data and any other new data. The boundaries betweem two different ideal universes become, again, difused in the reality. The two worldclouds above show the most frequent words (stemmed) used in messages offering job postitions (left) and messages not offering job  (right) respectively. A job may not always imply a work and vice versa.

The _signal_ is the set of studied tweets that are job offers whilst the _noise_ is comprised of tweets not offering job positions. The model's target is to learn from the _signal_ and ignore the _noise_, ideally discarding each message that is _noise_, that does not communicate a job opening. When the prediction or classification models learn from the _noise_ in the training data set, they are beginning to overfit. Data scientists expect that _signals_ have sufficient constant own singular features distinct from the _noise_ that will allow them to obtain an acceptable accuracy in identifying their target topic.

In the previous sections statistically significant differences among non-textual Twitter features became clear after evaluating separately those messages marked as job offers and the rest. Looking at the wordclouds on this page prima facie similarities and inquealities may be observed between the two dimensions. The most spread inference technique worldwide is linear regression. But again, reality is not usualy euclidean, distances are not straight, changes are not linear, even means it has been demonstrated in the preceding section that are not really descriptive of many Twitter features. One advantage of linear regression models is that they are fast and easy to understand. They also explain well the factors processed. Let's take a first look to the data under the scope of linear regression and simple ensemble models. They will provide relevant information regarding the importance of the features that will be used afterwards to delimit the factors (words) and decrease the data dimensionality as possible. That should be the objective to achieve acceptable performance and to incorporate more advanced machine learning alogirthms.

## Linear and Ensemble Models

**Linear models** describe data through lines between two axis. Linear regression draws a line that represents the average values of a variable depending upon the values that other variables take. Logistic regression produces lines representing probabilities that a variable is affected by other, and in which degree and sense. **Ensemble models** are not based on lines. One of them are decision trees which nodes describe hierarchical dependencies among the variables to also describe the relationships linking them.

When working with data from a company's accounting department, if the data analyzed proceeds from the shop's checkout. In these cases, of course the data must be adapted to a format compatible with the system used to analyze, and more generally manage that data. But, with Twitter, the approach changes a little as the data scientist does not own neither the data nor control and predetermine its origins and contents. Twitter is a constant data flow randomly generated, without any predefined purpose other than serving as a, precisely, communication channel for everyone willing to publish.

Twitter is not unique at this, consider the energy flow coming from the Sun, the atmospheric cycles, population and forest growths. Countless cases exists where we can only act as passive subject or humbly making questions at best, expecting some kind of useful response. Conversely, man-made objects are symetric, systems are regular and predictable, often as accessible as possible by other humans. But as the research starts to row away from the surface, reality becomes suddenly complex and the limits that define each system simply appear blurred.

**Machine Learning** methodologies are good to handle, analyze, describe and predict very complex data. Machine Learning sometimes explains the data, offering an interpretation of the inputs. Other times Machine Learning only answers a question but refuses to share its opinion on it. Data scientists believe in the response because they know the algorithms that lie behind, they trust in its effectiveness. _Information retrieval_ constitutes per se a complete methodology. One of the challenges when studying Twitter is how to tackle thousands of different features to analyze, because each single word becomes a variable to analyze. Obtaining an acceptable performance implies adding to the the tool set _dimensionality reduction_ techniques, feature selection, strong data cleansing processes and continuous refinements.

## Signal vs Noise & Jobs vs Works ##

![Twitter wordcloud - Jobs vs Noise](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/04_Twitter_Data_Science/img/jobs_noise_wordclouds.png)

**Overfitting** means that for a statistical model it only predicts data from the sample used within the study but that it is not able to predict nor describe other data, in particular, test data and any other new data. The boundaries betweem two different ideal universes become, again, difused in the reality. The two worldclouds above show the most frequent words (stemmed) used in messages offering job postitions (left) and messages not offering job  (right) respectively. A job may not always imply a work and vice versa.

The _signal_ is the set of studied tweets that are job offers whilst the _noise_ is comprised of tweets not offering job positions. The model's target is to learn from the _signal_ and ignore the _noise_, ideally discarding each message that is _noise_, that does not communicate a job opening. When the prediction or classification models learn from the _noise_ in the training data set, they are beginning to overfit. Data scientists expect that _signals_ have sufficient constant own singular features distinct from the _noise_ that will allow them to obtain an acceptable accuracy in identifying their target topic.

In the previous sections statistically significant differences among non-textual Twitter features became clear after evaluating separately those messages marked as job offers and the rest. Looking at the wordclouds on this page prima facie similarities and inquealities may be observed between the two dimensions. The most spread inference technique worldwide is linear regression. But again, reality is not usualy euclidean, distances are not straight, changes are not linear, even means it has been demonstrated in the preceding section that are not really descriptive of many Twitter features. One advantage of linear regression models is that they are fast and easy to understand. They also explain well the factors processed. Let's take a first look to the data under the scope of linear regression and simple ensemble models. They will provide relevant information regarding the importance of the features that will be used afterwards to delimit the factors (words) and decrease the data dimensionality as possible. That should be the objective to achieve acceptable performance and to incorporate more advanced machine learning alogirthms.

## Linear and Ensemble Models

**Linear models** describe data through lines between two axis. Linear regression draws a line that represents the average values of a variable depending upon the values that other variables take. Logistic regression produces lines representing probabilities that a variable is affected by other, and in which degree and sense. **Ensemble models** are not based on lines. One of them are decision trees which nodes describe hierarchical dependencies among the variables to also describe the relationships linking them.

Using a simple **linear regression** model, through _ANOVA_ analysis it's quite easy to outline those terms that have an influence on the jobs classification matrix. The summary of the model indicates that about 66.84% of the model variance can be explained by the model, the p-value lower than 2.2e-16 means that the statistical significance is very high.

```
Residual standard error: 0.2312 on 1576 degrees of freedom
Multiple R-squared:  0.6684,	Adjusted R-squared:  0.5268 
F-statistic:  4.72 on 673 and 1576 DF,  p-value: < 2.2e-16
```

The next ANOVA table shows at which degree the term frequencies within each message are influencing its classification as job. Only statistically significative terms are included in the list.

**Analysis of Variance Table**

Stemmed Word|Df|SumSq|MeanSq|F-value|Pr(>F)|Importance
---|:---:|:---:|:---:|:---:|:---:|:---:
appli|1|18.9570|18.9570|354.5494|<2.2e-16|\***
alert|1|14.4723|14.4723|270.6718|<2.2e-16|\***
job|1|10.7402|10.7402|200.8727|<2.2e-16|\***
administr|1|6.0988|6.0988|114.0644|<2.2e-16|\***
recruit|1|5.8491|5.8491|109.3938|<2.2e-16|\***
develop|1|4.3088|4.3088|80.5872|<2.2e-16|\***
advisor|1|3.7613|3.7613|70.3470|<2.2e-16|\***
assist|1|2.6992|2.6992|50.4827|1.814e-12|\***
engin|1|2.6007|2.6007|48.6409|4.508e-12|\***
area|1|2.4478|2.4478|45.7804|1.859e-11|\***
locat|1|2.3612|2.3612|44.1618|4.152e-11|\***
center|1|2.3349|2.3349|43.6697|5.303e-11|\***
exp|1|2.2854|2.2854|42.7426|8.411e-11|\***
opportun|1|2.1334|2.1334|39.9004|3.469e-10|\***
jobsearch|1|2.1201|2.1201|39.6517|3.927e-10|\***
execut|1|2.0349|2.0349|38.0581|8.712e-10|\***
hire|1|2.0049|2.0049|37.4970|1.154e-09|\***
freelanc|1|1.9228|1.9228|35.9623|2.490e-09|\***
latest|1|1.8506|1.8506|34.6108|4.908e-09|\***
manag|1|1.8052|1.8052|33.7629|7.519e-09|\***
vacanc|1|1.6885|1.6885|31.5805|2.259e-08|\***
custom|1|1.6602|1.6602|31.0495|2.953e-08|\***
analyst|1|1.5221|1.5221|28.4673|1.092e-07|\***
design|1|1.4153|1.4153|26.4692|3.013e-07|\***
central|1|1.4084|1.4084|26.3406|3.217e-07|\***
cdl|1|1.3359|1.3359|24.9850|6.422e-07|\***
agent|1|1.1405|1.1405|21.3310|4.178e-06|\***
corpor|1|1.0940|1.0940|20.4609|6.542e-06|\***
consult|1|1.0059|1.0059|18.8124|1.534e-05|\***
account|1|1.0022|1.0022|18.7438|1.589e-05|\***
skill|1|0.9935|0.9935|18.5808|1.729e-05|\***
full|1|0.9136|0.9136|17.0867|3.759e-05|\***
dalla|1|0.8158|0.8158|15.2571|9.779e-05|\***
associ|1|0.8124|0.8124|15.1941|0.0001011|\***
view|1|0.8061|0.8061|15.0768|0.0001075|\***
cashier|1|0.7869|0.7869|14.7170|0.0001298|\***
technician|1|0.7499|0.7499|14.0250|0.0001869|\***
tech|1|0.6558|0.6558|12.2658|0.0004742|\***
hospit|1|0.6245|0.6245|11.6803|0.0006477|\***
healthcar|1|0.6205|0.6205|11.6060|0.0006739|\***
specialist|1|0.6181|0.6181|11.5599|0.0006907|\***
fit|1|0.6103|0.6103|11.4141|0.0007467|\***
commerci|1|0.6048|0.6048|11.3109|0.0007890|\***
compani|1|0.6036|0.6036|11.2886|0.0007985|\***
join|1|0.6020|0.6020|11.2582|0.0008115|\***
manufactur|1|0.5875|0.5875|10.9872|0.0009383|\***
posit|1|0.5757|0.5757|10.7663|0.0010563|\**
want|1|0.5688|0.5688|10.6381|0.0011315|\**
london|1|0.5668|0.5668|10.6014|0.0011540|\**
properti|1|0.5651|0.5651|10.5691|0.0011742|\**
secur|1|0.5586|0.5586|10.4478|0.0012533|\**
repres|1|0.5506|0.5506|10.2977|0.0013587|\**
gift|1|0.5271|0.5271|9.8581|0.0017222|\**
right|1|0.5264|0.5264|9.8449|0.0017345|\**
descript|1|0.5118|0.5118|9.5721|0.0020102|\**
unit|1|0.4947|0.4947|9.2522|0.0023909|\**
staff|1|0.4770|0.4770|8.9208|0.0028629|\**
product|1|0.4578|0.4578|8.5618|0.0034820|\**
architect|1|0.4474|0.4474|8.3670|0.0038734|\**
need|1|0.4292|0.4292|8.0271|0.0046670|\**

Work is not among those terms that manifest a linear relationship with the variance in the classification and many others are not. This could be used as a useful recipe to reduce the dimensionality of our data set. However it is also important to determine not only which terms have an influence on the variance but which ones are particular for job offers and not for the rest and which terms are specially frequent on messages not related to job positions but they are significantly not present on the job vacancy messages.

**Logistic regression** is specially well suited to deal with cateogic data, and gives a different view of the variables relationship that instead of being based upon euclidean distances, it is adjusted probabilistcally.


auc <- performance(pr, measure = "auc")
auc <- auc@y.values[[1]]
auc