There are two datasets, the original that was extracted the first time to research what is important for people publishing on Twitter and the second dataset which contents are related to jobs. Before we go deeper in the data let's take a look to its surface and basic characteristics.

**Differences Between Data Sets**
***
The distribution of the Twitter features are far of being normally distributed, therefore average values are not really representative, they may not be even near the center of the data. The next table shows the average values of several of those features, comparing the jobs dataset versus the original dataset:

|                    |Jobs Dataset |Original Dataset|Jobs Vs Original|
|---------------------|:----------:|:----------:|:----------:|
|**number_observations**| 376,242.00|    1,190,689.00|           0.32|

|                    |Jobs Average|Original Average|Jobs Vs Original|
|---------------------|:----------:|:----------:|:----------:|
|**statuses_count**|       54,223.86|      44,248.72|           1.23|
|**retweet_count**|          232.80|        696.51|           0.33|
|**followers_count**|       5,998.41|       7,970.54|           0.75|
|**friends_count**|         1,815.57|       1,848.78|           0.98|
|**geo_enabled**|              0.36|          0.36|           1.00|
|**verified**|                 0.01|          0.02|           0.62|
|**favourites_count**|      3,951.17|       4,821.29|           0.82|

Across the 300,000+ jobs data set samples the next features seem quite different:
- _Statuses count_: Number of total tweets made by the author since the account was created.
- _Retweet count_: Number of times that the specific tweet has been retweeted.
- _Verified_: Wether the user is a verified account or not.
- _Followers count_: Number of followers the account has.

These instead seem more similar:
- _Friends count_: number of friends the user has.
- _Geo Enabled_: Wether the geolocation is enabled for the account.

And finally, _Favourites count_ it is a bit unclear if it is different. The **Mann-Whitney-Wilcoxon Test** is adequate to determine if two different samples come from different populations that may not be normally distributed necessarily. The results when comparing _Favourites count_ between the original and jobs data sets are:
```
Wilcoxon rank sum test with continuity correction
data:  as.numeric(tweets.dt$favourites_count) by tweets.dt$dataset
W = 2.03e+11, p-value < 2.2e-16
alternative hypothesis: true location shift is not equal to 0
```
According to the reults (_p-value_ is lower than 0.05), the null hypothesis can be rejected and the populations assumed to be different between the two data sets at the 95 percent confidence interval. Therefore, we assume that jobs and original data sets are different on this feature. 

**DATA DISTRIBUTION**
***
Again, why using Wilcoxon rank? Public stats are usually based on averages, such as average income, average salary, average cost of living, average housing prices, and so on. But means are representative essentialy for normal distributions. Salaries, for instance are not ditributed normally, meaning that averages are neither representative to describe them nor appropriate. Besides, proportions should be calculated as a compound attribute when used for comparison purposes, something that it is often ignored when publishing rate comparisons among different populations. So, instead of using simple means, distributions and other graphs like boxplots offer a better explanation summarizing the data:

![Boxplot Twitter Features, Original Vs Jobs](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/03_Twitter_Message_Mining/img/boxplots_attributes_comparison_jobs_original_twitter.png)

The above graphs display values transformed to base 10 logarithms. I prefer those because it is easier calculating mentally their exponent than natural logarithms. 

Returning to the preceding study, a visual check reveals that within the _Retweets_ and _Statuses_count_ features different populations exist and confirms that they are not normally distributed.

![Density Graph - Twitter Retweets and Statuses Count](https://github.com/gonzsanc/kschool_data_science_master_project/blob/master/03_Twitter_Message_Mining/img/density_messages_retweets.png?raw=true)

The Shapiro-Wilk normality test, with a P-value under 0.05 confirms that the data does not come from a normal distribution:
```
***Statuses***
data:  sample(scale(tweets.dt$statuses_count), 5000)
W = 0.29399, p-value < 2.2e-16

**Retweets***
data:  sample(scale(tweets.dt$retweet_count), 5000)
W = 0.050094, p-value < 2.2e-16
```

This is only the surface of the data extracted, something that is obvious, meets the eye; nice to know, convenient as it is a world map to know how the continents are distributed and what are their shapes. This study pursues more ambitious levels of knowledge, layers that are not so obvious nor comprhensible; sometimes hidden from interpretation, methods that won't even render accounts of their conclusions.

**USERS LISTINGS**
***

Now let's examine who are the most active users in this data set. Who has published more tweets, added more friends and selected more favourites?

|Top Statuses|Top Friends|Top Favourites|
|:--------:|:--------:|:--------:|
|Favstar Bot |ultimate purpose|мя gяєєи|
|getitupforme |Cameron Morrissey|DIN Is Noise|
|News Service |Terri Bauman|BINGBING Cocktail|
|sCRiPTz-TEAM.iNFO |ᑭᕼOTOᔕ & ᙖᗩᙅOᑎ|Mirko Masella|
|Latest Top News |Justin Bieber|RMB Investor|
|Securenet / Cirrus |Adamu hassan|DB|
|PulpNews Crime |Jeffrey Levin|DN-2187|
|Cary |Ted Rubin|EnigMaa|
|DC2NET |Stitch Ohana|freddietommo☀️|
|morgansatu |Sparkly Monster|Ella Fraser|
|GET LOLIFIED! |Prod. By Chris Noxx|Cindy (love)|
|BullFax.com Markets|Project Management|Marion Spekker|
|Jackson Pilonetto |Sorcerer Mickey|BINGBING Play|
|ZipRecruiter Jobs |Sorcerer Mouse|BINGBING Fortune|
|INQUISITION NEWS |Burton Brown Sr.|Christian|
|Zprávy |ChaelMontgomery|SG8|
|John Muriango |ExploreTraveler|Sebastian|
|tulio gómez |Juntae DeLane|Brett Camardelle|
|homeshopbuzz |J. Cole|ひろきゅん%臥薪嘗胆@がんばらない|
|Sterling M Holmes |jobvine.co.za|village fetish|
|Jim Sager |RAZR music|RiWired|
|I Love Junk Silver |Kerry Butters|StarlightLive|
|John Caldwell |Rich Simmonds|James Stanhope|
|lover ny |Tim Fargo|@ndiquote|
|Web-2-3-Linkaloo |Divine Promo Kings|danny Mclovin|

Who are more popular because they are either the most followed, the most retweeted and the more frequently included in lists?

|most_followed|most_retweeted|most_listed |
|:--------:|:--------:|:--------:|
|BBC News (World)|Cathia Sánchez.|The Economist|
|UberFacts|nez là|BBC News (World)|
|The Economist|erin|TIME.com|
|TIME.com|Mariana G.|Huffington Post|
|Forbes|diana.|Engadget|
|Arsenal FC|amana ☁️|Forbes|
|Huffington Post|Juulia juu|Harvard Biz Review|
|Anupam Kher|sweetie kitty|The Guardian|
|The Guardian|Stella|Smashing Magazine|
|GMA News|#lovewins|Bloomberg Business|
|ABS-CBN News|4ever a directioner|The Next Web|
|TIMES NOW|Roxa|Forbes Tech News|
|China Xinhua News|emily|USA TODAY|
|DR JAMES CABOT|angie stylinson ♡|Arsenal FC|
|Joseph Barton|.|CNET|
|PINOY QUOTES|Justin|The Daily Beast|
|Hindustan Times|B.O.E|Creative Review|
|Bloomberg Business|Senorita|Human Rights Watch|
|Sky News|el tigre|World Economic Forum|
|ABS-CBN News Channel|Sebbenitro|CNNMoney|
|WWD|Kiedric Adams|UberFacts|
|World Economic Forum|Mrs.Dallas|Sky News|
|Human Rights Watch|Mrs.Horan|The Independent|
|Davina McCall|Léa|Salon.com|
|Harvard Biz Review|#PillowTalk|Southwest Airlines|

Geo-location is a very interesting feature because it allows to locate on a map any user having it enabled. Besides, only relevant account are verified by Twitter. Here is a random sample of 25 users from each group:

|verfied_sample |geo_enabled_sample|
|:--------:|:--------:|
|Jesse Lawson |Fœtus Enrhumé|
|Funding Circle UK |SML-R|
|Don Champion |Patrick J Dorrian|
|ogechukwu osih JP |clackson Vickie|
|Tonya Maxwell |♏|
|nikhil wagle |Harpy Queen Dusk|
|Urban Television |Alix|
|Irwin Mitchell |Iqbal Sugianto|
|USACE Europe |c o a c h|
|Waitrose |John Paul Secor|
|Sustrans |PG Snow|
|Barnet Council |martin bennett|
|Elisabeth Rentschler|VAZ TÊ|
|The Prince's Trust |EarthMatter|
|tom keene |Lord Nav.|
|Beverly White |Elysia Bobbett\u2728|
|Matthew Brooker |AnneTonia|
|FOX 4 NEWS |:) cos u r beautiful|
|Ian Guider |Phil Ashford|
|Darren McCaffrey |PuneethFansTrends|
|The Daily Beast |Jideofor|
|Jihad Dib MP |The Gutter Governor|
|htdw tk 2016 |Quinonostante|
|Tom Standage |Lashell♡.|
|Stichting DierenLot |McClellan|

At this point, some important Twitter features have been described. Hundred of millions active accounts convert this platform in a varied environment with neither average users, nor rules. It is an impressive challenge to any individual willing to locate, filter and classify information from this relatively infinite data source. On average, 500 million tweets are written per day. It would take over 100 years for a single person to read such amount reading 10 tweets each minute non-stop.

**Geo-Location**
***
Only a minority of the Twitter accounts have geo-location enabled and only a few of them are actually sharing their location. From the first data set, just a few thousands can be directly geo-located by their latitude and longitued attributes. The map below shows the sources of the tweets, one plot has been drawn for each location on the data set, densities are not considered:

![Plotted Tweets Source Original Data Set](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/03_Twitter_Message_Mining/img/world_map.png)

Click [**here**](https://raw.githubusercontent.com/gonzsanc/kschool_data_science_master_project/master/03_Twitter_Message_Mining/img/world_map.png) to view the world map full size.