Ideally downloading the data should have no impact on the logged data.  
This assumption is checked. If an offset occurs, then it needs to be manually investigated.  
The primary output is a table called StepChangeOnDownloadQC.csv.  
The table lists:  
* the date-time of the first logged reading of the latest downloaded data
* the logged level of the first logged reading of the latest downloaded data
* the date-time of the second logged reading of the latest downloaded data
* the logged level of the second logged reading of the latest downloaded data
* the date-time of the last logged reading of the previous downloaded data
* the logged level of the last logged reading of the previous downloaded data
* the difference in levels of the last logged reading of the previous download and the second logged reading of the latest download.

This table may be used to decide whether further manual checks need to be carried out to determine if an offset has ocurred.