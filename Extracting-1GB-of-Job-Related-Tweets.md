The previous data set was a generic search of people requests, needs and desires. If we want to create a machine able to extract job-related tweets we need to train it in order to separate fairly a wide range of distinct types of messages. A new Twitter search is performed to also retrieve more specific data so that the data set is optimized for that particular topic.

At this stage I have been working with less RAM and Processor and due to it I had to split and cut down all the outputs for be handled. The data is got from the rda files (tweets.dt object backup) saved in the previous section. Once in memory it is cleaned, removing mentions, URLs, special characters, etc. Then the message vector is transformed in a _corpus_ object, a special object type designed for text mining. Extracting from the corpus a _term document matrix_ the global frequencies per term are evaluated to determine the most relevant words within all the messages.

The size of the extracted files is visually controlled. For each chunk R is stopped and restarted since R is suffering many memory issues.

```{r}

```