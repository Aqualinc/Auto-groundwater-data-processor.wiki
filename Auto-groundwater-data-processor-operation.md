# Speedway
1. Get all the downloaded data under the same main directory. These should be the "*.xle" or the "*.csv" files, and should include at least one file with the letters "baro" in its filename, which is the air pressure data. At the time of writing there were three.
2. Using "R" open the AllProcessing.Rmd script
3. Edit the DataDirectory parameter to point to where all the data is.
4. Edit the OutputDataDirectory parameter to point to a directory where you want the output files to be written to.
5. Run the script. This will barometrically correct the data and convert it from submergence depth to height above measuring point. The output will be a csv file for each logger with date (dd/mm/YYYY), time (hh:mm:ss), height above measuring point (m), temperature (oc). The csv file will be named APP8888_YYYYMMDD-YYYYMMDD.csv where the 8888 is the APP number left padded with 0's. The first date is the day of the start of the processed series, and the second date is the last day of the processed series.
# Scenic way
1. As above except

4.1 Ensure there is a metadata file called "AppMetadata.csv" in the directory pointed to by the AutoProcessingDirectory parameter. This file has four columns: The APP number (an integer), the Zone number (an integer, from 1 to 3), The address, the Sensor Depth (in metres). The column names need to be: "APPNo","Zone","Adress","SensorDepth". These data are needed to convert the raw data from submergence depth to height above measuring point.


