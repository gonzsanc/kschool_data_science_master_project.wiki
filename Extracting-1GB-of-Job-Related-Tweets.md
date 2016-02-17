The previous data set was a generic search of people requests, needs and desires. If we want to create a machine able to extract job-related tweets we need to train it in order to separate fairly a wide range of distinct types of messages. A new Twitter search is performed to also retrieve more specific data so that the data set is optimized for that particular topic.

At this stage I have been working with less RAM and Processor and due to it I had to split and cut down all the outputs for be handled. The data is got from the rda files (tweets.dt object backup) saved in the previous section. Once in memory it is cleaned, removing mentions, URLs, special characters, etc. Then the message vector is transformed in a _corpus_ object, a special object type designed for text mining. Extracting from the corpus a _term document matrix_ the global frequencies per term are evaluated to determine the most relevant words within all the messages.

The size of the extracted files is visually controlled. For each chunk R is stopped and restarted since R is suffering many memory issues.

```{r}
## LOAD LIBRARIES ##
library(streamR)

# Extracts tweets from Twitter Stream and saves them in JSON format.
# Words list taken from http://usefulenglish.ru/vocabulary/jobs-professions-occupations
load("my_oauth_twitter.Rdata")
filterStream(file.name = "job_offers_EN.json", # Save tweets in a json file
             track = c("job","jobs","job offer","jobs offer","vacant position","vacant positions",
                       "hiring","hire","work",
                       "director","deputy director","managing director","financial director","marketing director","general manager"
                       ,"assistant manager","manager","personnel manager","production manager","marketing manager","sales manager"
                       ,"project manager","supervisor","inspector","Office","office clerk","receptionist","secretary","typist"
                       ,"stenographer","banking","banker","bank officer","accountant","bookkeeper","economist","teller","cashier"
                       ,"auditor","doctor","physician","family doctor","general practitioner","eye specialist","ear specialist"
                       ,"throat specialist","heart specialist","cardiologist","surgeon","pediatrician","psychiatrist","dentist"
                       ,"dietician","pharmacist","veterinarian","nurse","paramedic","chef","head cook","cook","maitreheadwaiter"
                       ,"waiter","waitress","bartender","barman","sales representative","sales manager","salesperson","salesman"
                       ,"saleswoman","salesgirl","salesclerk","cashier","seller","buyer","wholesale buyer","wholesaler","retailer"
                       ,"distributor","advertising agent","journalist","reporter","correspondent","photographer","designer"
                       ,"fashion designer","dress designer","interior designer","furniture designer","graphic designer"
                       ,"principal","dean","professor","teacher","student","pupil","schoolteacher","college teacher"
                       ,"university teacher","head teacher","senior teacher","English teacher","history teacher"
                       ,"maths teachermath teachermusic teacher","engineer","technician","mechanic","builder"
                       ,"construction worker","repairer","welder","bricklayer","mason","carpenter","plumber"
                       ,"scientist","scholar","researcher","explorer","mathematician","physicist"
                       ,"chemist","biologist","astronomer","historian","archeologist","traffic officer","detective"
                       ,"guard","bodyguard","expert","specialist","analyst","consultant","adviser","computer programmer"
                       ,"computer operator","systems analyst","software specialist","web developer","web programmer","webmaster"
                       ,"web designer","pilot","flight engineer","flight navigator","flight attendant","stewardess","driver","taxi driver"
                       ,"bus driver","truck driver","car mechanic","firefighter","librarian","farmer","tailor","models","politic sciences"
                       ,"travel agent","hairdresser","hairstylist","barber","beautician","cosmetologist","cleaning lady"
                       ,"cleaning woman","janitor","full-timepart-time","permanent job","temporary job","temporary worker"
                       ,"freelance worker","freelancer","season worker","caretaker"
             ), 
             language = c("en")
             ,timeout = 60*60*24, #(4*60*60), # Keep connection alive for 60 seconds
             oauth = my_oauth) # Use my_oauth file as the OAuth credentials
```

Now the JSON files are exported to native R format. Some of the input files were split. The code used is commented.

```{r}
#This script extracts data from streamR's JSON files and saves them as data.table files.
#The resulting files are easy to load on R.

#streamR to parse JSON tweets into data.frame
library (streamR)
#data.table converts to a more convenient and fast object type the data.fames.
library(data.table)

#1st step: copy the JSON files in a folder, i.e. c:\downloads\
filePath <- "C:/Downloads/"
#Get a list with each file on that folder (not recursively) containing the "json" string.
files <- list.files(filePath, pattern = "json")

#With the second datafile (500MB+) I could not work with a 4GB machine. I divide the file in chunks:
#install.packages("NCmisc")
#require (NCmisc)
#file.split(fn = paste0(filePath,"NAME_OF_FILE"),same.dir = T,size = 70000, suf = "part")

#A counter to assign as a suffix to each output rda file generated.
i <- 1
#Loop over the json files: 
for (f in files){
  #Adding path to file name
  f <- paste0(filePath,f)
  
  #Simple log displayed on Console pane. 
  cat(paste0("Processing ", f))
  
  #parse the json tweet files and convert it into a data.table object
  #This process takes time to complete...
  tmp <- data.table(
    # simplify = FALSE: we want geographic location included.
    parseTweets( f, simplify = FALSE)
  )
  
  #Preliminary data cleansing:
  #Duplicates removal.
  tmp <- unique(tmp)
  #Non-UTF8 messages removal.
  tmp$text <- iconv(tmp$text , "UTF-8", "UTF-8")
  #Empty messages removal.
  tmp <- tmp[!is.na(tmp$text),]
  
  #save data.table converted tweet set object as rda file. 
  save(tmp,file=paste0("image_",as.character(i),".rda"), compress = T)
  
  i=i+1
  #Release back memory resources.
  rm(tmp)
}

#After loading the data it is a good idea saving it in a single file for later use.
#save(tweets.dt,file="alljobtweets.rda", compress = T)
#load("./TwitterData/004_rda/alljobtweets.rda")
tweets.dt<-data.table(tweets.dt)

#Sometimes Twitter delivers incomplete data, not very often, which counts are negative.
#The reason is that partical data is taking too long to be fetched.
# find explanation here -> https://dev.twitter.com/streaming/overview/processing#Missing_counts
head(sort(unique(tweets.dt[tweets.dt$friends_count<0,]$friends_count,decreasing = F)))
#[1] -704  -15   -6   -3

#The number of missing items is low.
nrow(tweets.dt[tweets.dt$friends_count<0,])
#[1] 23

#Removing incomplete tweets:
tweets.dt <- tweets.dt[tweets.dt$friends_count>=0,]

#backup:
save(tweets.dt,file="alljobtweets.rda", compress = T)
```
And now all the data is finally ready for analysis.