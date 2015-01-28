This page describes the process for creating a snapshot of the latest Fishes from VertNet. For an example of using such a snapshot to create a file downloadable from Google Cloud Storage, see the page 'Making Files for Google Cloud Storage download' (https://github.com/VertNet/bigquery/wiki/Making-Files-for-Google-Cloud-Storage-download).

To create a latest snapshot for VertNet Fishes in BigQuery, make sure that the table vertnet_latest is a copy of the most recent dump (e.g., table full_20150120).

Delete the table vertnet_latest_fishes. 

Select the vertnet_latest table.

Click on the Show Options button. 

Select the following options:

* Write Preference: Overwrite table
* Results Size: Allow Large Results
* Results Schema: Flatten Results

In the Select Destination Table dialog:
* Project: vertnet-portal
* Dataset: dumps
* Table ID: vertnet_latest_fishes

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
FROM [dumps.vertnet_latest] 
WHERE
class='Actinopterygii' OR
class='Actinopteri' OR
class='Chondrichthyes' OR
class='Osteichthyes' OR
class='Elasmobranchii' OR
class='Cephalaspidomorphi' OR
class='ACTINOPTERYGII' OR
class='Chondrichthys' OR
class='CHONDRICHTHYES' OR
class='Placodermi' OR
class='Pisces' OR
class='Sarcopterygii' OR
class='Holocephali' OR
class='DIPNOI' OR
class='Myxini' OR
class='Agnatha' OR
class='Osteicththyes' OR
class='PLACODERMI' OR
class='Leptocardii' OR
class='ACTINOPTERYGIAN' OR
class='AGNATHA' OR
class='Acanthodii' OR
class='ACANTHODII' OR
class='CROSSOPTERYGII' OR
class='Cephalopoda' OR
class='SARCOPTERYGIAN' OR
class='CEPHALOPODA'
```

Click on the Run Query button. When the query is complete (about 120s), click on the Save as Table button and save it with the name ```vertnet_latest_fishes```.
