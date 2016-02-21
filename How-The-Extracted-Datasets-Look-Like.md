There are two datasets, the original that was extracted the first time to research what is important for people publishing on Twitter and the second dataset which contents are related to jobs. Before we go deeper in the data let's take a look to its surface and basic characteristics.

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

And finally, _Favourites count_ it is a bit unclear if it is different.