NOTE: This code base has been deprecated in favor of https://github.com/VertNet/post-harvest-processor.

### vn_latest_basisofrecord
SELECT icode, basisofrecord, count(icode) as reps  FROM [dumps.vertnet_latest] group by icode, basisofrecord order by reps desc

### vn_latest_eventdate
SELECT eventdate, count(icode) as reps  FROM [dumps.vertnet_latest] group by eventdate order by reps desc

### vn_latest_geography
SELECT icode, continent, country, stateprovince, county, municipality, waterbody, islandgroup, island, count(icode) as reps FROM [dumps.vertnet_latest] group by icode, continent, country, stateprovince, county, municipality, waterbody, islandgroup, island order by reps desc

### vn_latest_lifestage
SELECT lifestage, count(icode) as reps  FROM [dumps.vertnet_latest] group by lifestage order by reps desc

### vn_latest_preparations
SELECT preparations, count(icode) as reps  FROM [dumps.vertnet_latest] group by preparations order by reps desc

### vn_latest_problems_coords
SELECT icode, collectioncode, catalognumber, decimallatitude, decimallongitude, verbatimcoordinates, verbatimlatitude, verbatimlongitude FROM [dumps.vertnet_latest] where float(decimallatitude)>90 or float(decimallatitude)<-90 or float(decimallongitude)>180 or float(decimallongitude)<-180

### vn_latest_problems_coorduncprec
SELECT icode, collectioncode, catalognumber, coordinateuncertaintyinmeters, coordinateprecision  FROM [dumps.vertnet_latest] where NOT (REGEXP_MATCH(coordinateuncertaintyinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(coordinateprecision,r'[-+]?[0-9]*\.?[0-9]+'))

### vn_latest_problems_daysofyear
SELECT icode, collectioncode, catalognumber, float(enddayofyear) as endday, float(startdayofyear) as startday FROM [dumps.vertnet_latest] where float(enddayofyear)<1 or float(enddayofyear)>366 or float(startdayofyear)<1 or float(startdayofyear)>366

### vn_latest_problems_dmy
SELECT icode, collectioncode, catalognumber, day, month, year  FROM [dumps.vertnet_latest] where NOT (REGEXP_MATCH(day,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(month,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(minimumdepthinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(maximumdepthinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(month,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(minimumdepthinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(year,r'[-+]?[0-9]*\.?[0-9]+'))

### vn_latest_problems_elevdepth
SELECT icode, collectioncode, catalognumber, coordinateuncertaintyinmeters, maximumelevationinmeters, minimumdepthinmeters, maximumdepthinmeters  FROM [dumps.vertnet_latest] where NOT (REGEXP_MATCH(minimumelevationinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(maximumelevationinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(minimumdepthinmeters,r'[-+]?[0-9]*\.?[0-9]+')) OR NOT (REGEXP_MATCH(maximumdepthinmeters,r'[-+]?[0-9]*\.?[0-9]+'))

vn_latest_repro
### SELECT reproductivecondition, count(icode) as reps  FROM [dumps.vertnet_latest] group by reproductivecondition order by reps desc

### vn_latest_sex
SELECT sex, count(icode) as reps  FROM [dumps.vertnet_latest] group by sex order by reps desc

### vn_latest_type
SELECT type, count(icode) as reps  FROM [dumps.vertnet_latest] group by type order by reps desc

### vn_latest_typestatus
SELECT typestatus, count(icode) as reps  FROM [dumps.vertnet_latest] group by typestatus order by reps desc

### vn_scinames_by_dataset
SELECT icode, collectioncode, gbifdatasetid, scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship, migrator, count(*) as reps FROM [dumps.vertnet_latest] group by icode, collectioncode, gbifdatasetid, scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship, migrator

### vn_scinames_from_migrators
SELECT  scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship, sum(reps) as totaloccurrences FROM [dumps.vn_scinames_by_dataset] where migrator like '%-%' group by scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship

### vn_scinamens_from_selfhosted
SELECT  scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship, sum(reps) as totaloccurrences FROM [dumps.vn_scinames_by_dataset] where migrator is null or migrator='no migrator' group by scientificname, genus, subgenus, specificepithet, infraspecificepithet, scientificnameauthorship