The comparison of manual dips to logged depths is carried out to determine if an offset exists, indicating further investigation is required, and possibly correction.
The primary output of the processing is a table called "DippedQC.csv"

This table has a line for each APP bore listed in the latest download monitoring spreadsheet.
The table lists:
* the time and depth of the manual dips at the start of the download period,
* the time and depth of the logged depth that occurred at the nearest time to the manual dip
* the difference in time and depth between the manual and logged values at the start of the download period

* the time and depth of the manual dips at the end of the download period,
* the time and depth of the logged depth that occurred at the nearest time to the manual dip
* the difference in time and depth between the manual and logged values at the end of the download period

* The change in the manual-logged offset between the beginning and end.

The difference in the logged and dipped levels at the end of the data provide an indication that an offset may exist.
If a similar difference existed at the beginning of the period, then the offset did not occur during the latest data download period. So the change in dip difference provides an indication if an offset occurred during the latest data period, or whether it was pre-existing.

For example:  
A site may have an offset of  10 cm at the end of the download period, but it also had an offset of 10 cm at the start, so the offset was pre-existing.  
Alternatively an offset of 10 cm at the end, and an offset of 0 cm at the start, indicates an issue during the current download period.  
In some cases, logged data are not available at the same time as the manual dip. This is indicated by the time difference data. For example, a dip may have occurred on Friday, but for whatever reason the logged data was downloaded on the previous Monday. So the manual to logger comparison is probably not valid.   
If no manual dip is available, then NA values are returned.

## Code details
The comparison is carried out by a code chunk in the "Allprocessing.RMD" script.  
This code is quite custom, as the input data and file locations are likely to vary from download to download.  
With time, and repeated use, this will (hopefully) get better defined.

## Manual dip data
Manual dip data is retrieved from the fieldsheet spreadsheets that are compiled during the downloading.
Note that consistency in the date time formats used in those sheets makes processing a lot more straight forward.  
The logged data needs to be barometrically and sensor-offset corrected, and preferably concatenated with previous old data.

