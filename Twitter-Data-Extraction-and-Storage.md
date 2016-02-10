*StreamR* library provides a way to extract tweets using the Twitter API and convert them into either json or *data.frame* objects. The scope of this section is extracting some gigabytes of tweets and store them in R format (rda) as the materials that will be used for data mining.

First, the **tweets are extracted**. I recommend to limit the files size to 500MB for 4Gbs of RAM and to 1Gb for 8Gbs. For each lot the script must be run once.

```{r}
#Load streamR library to capture Stream tweets from Twitter API.
library(streamR)

#Get authentication file.
load("my_oauth_twitter.Rdata")

#Capture tweets based upon multiple keywords.
#Save input as JSON file.
#Wait 4 hours before closing connection.
filterStream(file.name = "imported_tweets.json", # Save tweets in a json file
             track = c("recommend","advice","recommended","adviced","needed",
                       "search","I search","we search","we're searching","we need"
                       ,"where can I","were can","where is there","do you know","does anybody know"
                       ,"where can we","give advice","advice requested","please", "can't find"
                       ,"compare","comparing", "I don't find","how to find","which is better"
                       ,"we wish","help","info","information", "inform","helping","you help"
                       ,"urgent","do you know","does anybody know","could you tell me",
                       "looking for","I am looking for","we look for","we are looking for",
                       "require","required","know of","wanted","necessity"
                       ), 
             language = c("en")
             ,timeout = 60*60*4, 
             oauth = my_oauth)

#Remark. Using 4Gb's RAM the computer hardly was able to handle files larger than 500Mbs.
#        With 8Gbs 1Gb size files were handled easily, and 3Gb's seemed to make R crash.
#        For this reason, it is adviced to monitor the size of the output file and cancel
#        the extraction once the critical size is reached and create a new file if more 
#        data is required.
```
Secondly we're going to **convert** the extracted JSON files, that in this case had a size of 4Gbs for the ones I extracted to work on this project, into R object files which size and loading times are much more faster.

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

#A counter to assign as a suffix to each output rda file generated.
i=1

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

```
The generated output files by both scripts have been uploaded and are available on Microsoft OneDrive. Click on the link below to get them. On the [code section](https://github.com/gonzsanc/kschool_data_science_master_project/tree/master/data/twitter) of this Github project there is additional information.

<https://onedrive.live.com/?authkey=!AChjCRt0imXujR8&id=E6AE5490ACB22C0A!15608&cid=E6AE5490ACB22C0A>