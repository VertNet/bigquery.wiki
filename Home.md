This page describes the process for creating a snapshot of the latest Amphibians from VertNet, and a snapshot for AmphibiaWeb from that.

To create a latest snapshot for VertNet Amphibians in BigQuery, make sure that the table vertnet_latest is a copy of the most recent dump (e.g., table full_20150120).

Delete the table vertnet_latest_amphibians. 

Click on the Show Options button. 

Select the following options:

* Write Preference: Overwrite table
* Results Size: Allow Large Results
* Results Schema: Flatten Results

In the Select Destination Table dialog:
* Project: vertnet-portal
* Dataset: dumps
* Table ID: vertnet_latest_amphibians

Enter the following in the New Query text box and click on Run Query:
```
SELECT 
icode,
id,
associatedmedia,
associatedoccurrences,
associatedorganisms,
associatedreferences,
associatedsequences,
associatedtaxa,
bed,
behavior,
catalognumber,
continent,
coordinateprecision,
coordinateuncertaintyinmeters,
country,
countrycode,
county,
dateidentified,
day,
decimallatitude,
decimallongitude,
disposition,
earliestageorloweststage,
earliesteonorlowesteonothem,
earliestepochorlowestseries,
earliesteraorlowesterathem,
earliestperiodorlowestsystem,
enddayofyear,
establishmentmeans,
eventdate,
eventid,
eventremarks,
eventtime,
fieldnotes,
fieldnumber,
footprintspatialfit,
footprintsrs,
footprintwkt,
formation,
geodeticdatum,
geologicalcontextid,
georeferencedby,
georeferenceddate,
georeferenceprotocol,
georeferenceremarks,
georeferencesources,
georeferenceverificationstatus,
group,
habitat,
highergeography,
highergeographyid,
highestbiostratigraphiczone,
identificationid,
identificationqualifier,
identificationreferences,
identificationremarks,
identificationverificationstatus,
identifiedby,
individualcount,
island,
islandgroup,
latestageorhigheststage,
latesteonorhighesteonothem,
latestepochorhighestseries,
latesteraorhighesterathem,
latestperiodorhighestsystem,
lifestage,
lithostratigraphicterms,
locality,
locationaccordingto,
locationid,
locationremarks,
lowestbiostratigraphiczone,
materialsampleid,
maximumdepthinmeters,
maximumdistanceabovesurfaceinmeters,
maximumelevationinmeters,
member,
minimumdepthinmeters,
minimumdistanceabovesurfaceinmeters,
minimumelevationinmeters,
month,
municipality,
occurrenceid,
occurrenceremarks,
occurrencestatus,
organismid,
organismname,
organismremarks,
organismscope,
othercatalognumbers,
pointradiusspatialfit,
preparations,
previousidentifications,
recordedby,
recordnumber,
reproductivecondition,
samplingeffort,
samplingprotocol,
sex,
startdayofyear,
stateprovince,
typestatus,
verbatimcoordinates,
verbatimcoordinatesystem,
verbatimdepth,
verbatimelevation,
verbatimeventdate,
verbatimlatitude,
verbatimlocality,
verbatimlongitude,
verbatimsrs,
waterbody,
year,
type,
modified,
language,
license,
rightsholder,
accessrights,
bibliographiccitation,
dumps.vertnet_latest.references as dc_references,
institutionid,
collectionid,
datasetid,
institutioncode,
collectioncode,
datasetname,
ownerinstitutioncode,
basisofrecord,
informationwithheld,
datageneralizations,
dynamicproperties,
taxonid,
scientificnameid,
acceptednameusageid,
parentnameusageid,
originalnameusageid,
nameaccordingtoid,
namepublishedinid,
taxonconceptid,
scientificname,
acceptednameusage,
parentnameusage,
originalnameusage,
nameaccordingto,
namepublishedin,
namepublishedinyear,
higherclassification,
kingdom,
phylum,
class,
order,
family,
genus,
subgenus,
specificepithet,
infraspecificepithet,
taxonrank,
verbatimtaxonrank,
scientificnameauthorship,
vernacularname,
nomenclaturalcode,
taxonomicstatus,
nomenclaturalstatus,
taxonremarks
FROM [dumps.vertnet_latest] where class='Amphibia'
```

Click on the Save as Table button and save it with the name ```vertnet_latest_amphibians```.

To create a current copy of the data set for AmphibiaWeb, delete the table ```vertnet_latest_amphibiaweb```. 

Click on the Show Options button. 

Select the following options:

* Write Preference: Overwrite table
* Results Size: Allow Large Results
* Results Schema: Flatten Results

In the Select Destination Table dialog:
* Project: vertnet-portal
* Dataset: dumps
* Table ID: vertnet_latest_amphibiaweb

Enter the following in the New Query text box and click on Run Query:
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
FROM [dumps.vertnet_latest_amphibians]
```

When the table ```vertnet_latest_amphibians``` is complete, it can be exported to Google Cloud Storage for public access. To do so, move the cursor to the ```vertnet_latest_amphibians``` table in the dumps folder. click on the drop-down button and select 'Export table'. Select CSV as the export format, GZIP as the compression format, and ```gs://vertnet-byclass/vertnet-latest-amphibiaweb.csv.gzip``` as the Google Cloud Storage URI. It will take a few minutes to generate the file. In the meantime the BigQuery console will show that a job is in progress. When it is finished, if there are no errors, go to the Google Cloud Storage console at ```https://console.developers.google.com/project/vertnet-portal/storage/browser/vertnet-byclass/```. Click on the Shared Publicly check box to make the file openly accessible at ```http://storage.googleapis.com/vertnet-byclass/vertnet-latest-amphibiaweb.csv.gzip```.

 can be made to the vertnet-byclass bucket in Google Cloud Storage.


