This test checks whether downloading the data affected the logged data.  
The primary output is a table called StepChangeOnDownloadQC.csv.  
The table lists:  
* the date-time of the first logged reading of the latest downloaded data
* the logged level of the first logged reading of the latest downloaded data
* the date-time of the second logged reading of the latest downloaded data
* the logged level of the second logged reading of the latest downloaded data
* the date-time of the last logged reading of the previous downloaded data
* the logged level of the last logged reading of the previous downloaded data
* the difference in levels of the last logged reading of the previous download and the second logged reading of the latest download.

This table may be used to decide whether further manual checks need to be carried out.

## Code details
The comparison is carried out by a code chunk in the "Allprocessing.RMD" script.  
This code is quite custom, as the input data and file locations are likely to vary from download to download.  
With time, and repeated use, this will (hopefully) get better defined.
