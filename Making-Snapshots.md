This page describes the process for creating snapshots of VertNet. New snapshots should be made when a new full dump is created.

Prerequisites: A full dump table with name of the form full_yyyymmdd has been made in BigQuery using the fullDump.py script (see https://github.com/VertNet/bigquery/tree/master/fullDump). 

# Create vertnet_latest Table
This step is unnecessary if the table vertnet_latest is already populated with the latest full dump from the VertNet harvest. 

In the BigQuery console, select the full dump table to use as a source. Click on Query Table. The SQL statement should be something like ```SELECT * FROM [dumps.full_20150120] LIMIT 1000```. Remove the clause ```LIMIT 1000```.

Click on the Show Options button. Click on the Select Table button. Enter vertnet_latest as the Table ID. Click on the OK button.

Select Overwrite Table. Check Allow Large Results. Check Flatten Results. Select Interactive. 

Click on the Run Query Button. When the job is finished running the table vertnet_latest will contain the contents of the source dump table.

# VertNet Complete Snapshot
Prerequisites: The table vertnet_latest is populated with the desired full dump from the VertNet harvest. If not, follow the step "Create vertnet_latest Table".

In the BigQuery console, put the mouse cursor over the vertnet_latest table. An icon will appear that allows you to open a menu. Open the menu and select Export table. Select CSV. Select GZIP. Enter exactly the following for the Google Cloud Storage URI:

```gs://vertnet-byclass/vertnet_lastest.csv.gz*```

This will generate numerous shards of the complete latest VertNet dump on Google Cloud Storage. The job can be monitored in the BigQuery console by selecting Job History. When it is finished the shards on Google Cloud Storage will have to be processed to strip the header row from all but the first shard and concatenate them all into a single file. To do so, run the script ```process_vertnet_latest.sh``` on a machine that is configured with gsutil and authorized to access the VertNet Google Cloud Storage.

```SELECT * FROM [dumps.vertnet_latest] where lower(class) like '%amph%'```