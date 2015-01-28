This page describes the process for creating a subset snapshot file from the latest VertNet harvest for download from Google Cloud Storage. This example is to create a file of all "fishes" as defined on the page https://github.com/VertNet/bigquery/wiki/Make-Fish-Snapshot-Table.

Prerequisites: Make sure the table vertnet_latest_fishes reflects the latest data from the most recent BigQuery fullDump (e.g., table full_20150120). See https://github.com/VertNet/bigquery/wiki/Make-Fish-Snapshot-Table.

To create a current copy of the data set of Fishes for download, delete the table ```vertnet_latest_fishes_ltd```. 

Select the table vertnet_latest_fishes.

Click on the Show Options button. 

Select the following options:

* Write Preference: Overwrite table
* Results Size: Allow Large Results
* Results Schema: Flatten Results

In the Select Destination Table dialog:
* Project: vertnet-portal
* Dataset: dumps
* Table ID: vertnet_latest_fishes_ltd

Enter the following in the New Query text box and click on Run Query (this is meant to be the same schema across all shared bulk data sets for download):

```
SELECT 
type,
institutioncode,
collectioncode,
catalognumber,
occurrenceid,
associatedmedia,
basisofrecord,
eventdate,
year,
month,
day,
highergeography,
continent,
country,
countrycode,
stateprovince,
county,
locality,
verbatimelevation,
decimallatitude,
decimallongitude,
geodeticdatum,
coordinateuncertaintyinmeters,
georeferencedby,
georeferenceddate,
georeferenceprotocol,
georeferencesources,
scientificname,
order,
family,
genus,
specificepithet,
scientificnameauthorship 
FROM [dumps.vertnet_latest_fishes]
```

Click on the Run Query button.

When the table ```vertnet_latest_fishes_ltd``` is complete (about 10s), it can be exported to Google Cloud Storage for public access. To do so, move the cursor to the ```vertnet_latest_fishes_ltd``` table in the dumps folder. 

Click on the drop-down button and select 'Export table'. Select CSV as the export format, GZIP as the compression format, and ```gs://vertnet-byclass/vertnet_latest_fishes.csv.gz*``` as the Google Cloud Storage URI. The * at the end tells big query to shard the export to avoid the 1GB size limit for the unzipped contents. It will take a few minutes to generate the files on Google Cloud Storage. In the meantime, the BigQuery console will show that a job is in progress. When it is finished, if there are no errors, go to the Google Cloud Storage console at ```https://console.developers.google.com/project/vertnet-portal/storage/browser/vertnet-byclass/``` to confirm that the sharded files are there. 

We want entire subset data sets to be in single files, so we have to join the sharded data sets. This can be done from anywhere that supports shall scripts and has gsutil configured and authorized to talk to VertNet's Google Cloud Storage. The script to process vertnet_latest_fishes_ltd can be found in the fullDump folder as ```process_vertnet_latest_fishes_ltd-GCS.sh```.

When the script is finished, check that the file vertnet_latest_fishes_ltd.csv.gz is in GCS at ```https://console.developers.google.com/project/vertnet-portal/storage/browser/vertnet-byclass/```. If so, remove the sharded files that were used to generate the composite and make the composite public at ```http://storage.googleapis.com/vertnet-byclass/vertnet_latest_fishes_ltd.csv.gz```by clicking on the Shared Publicly check box.