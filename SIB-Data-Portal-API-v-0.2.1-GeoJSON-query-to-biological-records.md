The goal of the API to query REST of SIB Colombia's data portal is return the occurrences of the biological records in GeoJSON format so they can be consumed by viewers and geospatial mapping tools.  

The system solves REST requests with protocol GET requesting a JSON object and receives like an answer the set of occurrences in GeoJson format (international standard for mapping data)

###Request URL###
Syntax:

**http://maps.sibcolombia.net/rest/occurrences/<`action`>?<`parameter list`>**

Where *http://maps.sibcolombia.net* corresponds to the URL where is installed the SIB Colombia's data portal that is going to be consumed and */rest/occurrences/* is the web services route that provides the geographic points for biological records.

###Actions###

- mappoints: Returns a biological records list like points (longitude, latitude).

###Mappoints options###

Syntax:

**http://maps.sibcolombia.net/rest/occurrences/mappoints?<`parameter list`>**

where parameter list is a set of coded URL like code - value that including any of the following keys:

- **scientificname:** Returns the biological records whose scientific name corresponds to the requested.

- **commonname:** Returns the biological records whose common name corresponds to the requested.

- **taxonname:** Returns biological records whose taxonomic name corresponds to the requested.
<br>**Example:**
`http://maps.sibcolombia.net/rest/occurrences/mappoints?taxonname=animalia`

- **basisofrecord:** Returns biological records whose basis of record name corresponds to the requested.
<br>**Some valid names for basis of records:** espécimen preservado, espécimen fosilizado, espécimen vivo, observación humana, observación con máquina, imagen fija, imagen en movimiento, grabación de sonido, otro espécimen, desconocido.
<br>**Example:**
`http://maps.sibcolombia.net/rest/occurrences/mappoints?basisofrecord=observación+humana`

- **departmentname:** Returns biological records whose department name corresponds to request.
<br>**Example:**
`http://maps.sibcolombia.net/rest/occurrences/mappoints?departmentname=antioquia`

- **locality:** Returns biological records whose geographical locality (municipio) name corresponds to request.
<br>**Example:**
`http://maps.sibcolombia.net/rest/occurrences/mappoints?locality=garagoa`

- **taxonconceptkey:** Returns the biological records whose taxonomic key corresponds to the requested.

- **dataproviderkey:** Returns the biological records whose data provider corresponds to the requested key. 

- **dataresourcekey:** Returns the biological records whose data resource corresponds to the requested key.

- **institutioncode:** Returns the biological records with the same code of the institution requested.

- **collectioncode:** Returns the biological records with the same code of the collection requested.

- **catalognumber:** Returns the biological records with the same code of catalog number requested.

- **minlatitude:** Returns the biological records located within the minimum latitude requested.

- **maxlatitude:** Returns the biological records located within the maximum latitude requested.

- **minlongitude:** Returns the biological records located within the minimum longitude requested.

- **maxlongitude:** Returns the biological records located within the maximum longitude requested.

- **mindepth:** Returns the biological records located within the minimum depth requested.

- **maxdepth:** Returns the biological records located within the maximum depth requested.

- **cellid:** A cell identifier of one degree ( numbered from 0 for the cell with -180,-90 of the corner left lower to 64.799 for the cell with 180, 90 for the corner right upper, iterates over all longitudes for each latitude before to start the next latitude highest). The use of a cellid is more effective that use a bounding box for the same cell. The cellid parameter can be repeated within a single request - in the results are including the records of any of the specified cells.

- **centicellid:** A cell identifier of 0.1 degree inside a one degree cell ( numbered from 0 for the cell of the corner left lower, to 99 for the cell for the corner right upper, iterates over all longitudes for each latitude before to start the next latitude highest). The centicellid parameter can be repeated within a single request - in the results are including the records of any of the specified cells.

- **pointtocellid:** A cell identifier of 0.2 degree inside a one degree cell. The pointtocellid parameter can be repeated within a single request - in the results are including the records of any of the specified cells.

- **pointfilecellid:** A cell identifier of 0.5 degree inside a one degree cell. The pointfilecellid parameter can be repeated within a single request - in the results are including the records of any of the specified cells.

- **originisocountrycode:** Returns the biological records located within the country requested through iso code. 

- **originisodepartmentcode:** Returns the biological records located within the department requested through iso code.

- **originisocountycode:** Returns the biological records located within the county requested through iso code.

- **originparamocode:** Returns the biological records located within the "paramo" requested.

- **originmarinezonecode:** Returns the biological records located within the marine zone requested.

- **stardate:** Returns the biological records embedded after the date provided, (format YYYY-MM-DD, ex, 2013-09-24).

- **enddate:** Returns the biological records embedded before the date provided, (format YYYY-MM-DD, ex, 2013-09-24).

- **startyear:** Returns the biological records embedded after the year provided, (format YYYY).

- **endyear:** Returns the biological records embedded before the year provided, (format YYYY).

- **year:** Returns the biological records embedded in the year provided, (format YYYY).

- **modifiedsince:** Returns the biological records embedded or modified after the date provided, (format YYYY-MM-DD, ex, 2013-09-24).

- **startindex:** Returns the subset of matching rows strarting at the index supplied (zero-based index). If not supplied, the response includes records starting with the first matching record (equivalent to startindex=0).

- **maxresults:** Returns the maximum number of desired biological records in the query (If the value of maxresults is greater than 1000, the system only shows the first 1000 biological records).

**Please take in count that the parameter list values must be written in lowercase and you only can use the same parameter one time in all the query.**

###Examples###

- **http://maps.sibcolombia.net/rest/occurrences/mappoints?originisocountrycode=CO&maxresults=10**

This query returns the first 100 biological records that are located in Colombia (CO).

- **http://maps.sibcolombia.net/rest/occurrences/mappoints?originisocountrycode=CO&scientificname=Euterpe+precatoria&maxresults=10**

This query returns the first 10 biological records that are located in Colombia (CO), whse scientific name is: "Euterpe precatoria".

The response received as GeoJSON to make this request is:

    {
        "hostUrl": "http://maps.sibcolombia.net/rest/occurrences/mappoints",
        "query": {
            "originisocountrycode": "CO",
            "scientificname": "Euterpe precatoria",
            "maxresults": "10"
        },
        "count": "10",
        "start": 0,
        "totalMatched": 4579,
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "properties": {
                    "taxonName": "Euterpe precatoria",
                    "key": 795053
                },
                "geometry": {
                    "type": "GeometryCollection",
                    "geometries": [
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 795053
                            },
                            "coordinates": [
                                "-77.03",
                                "3.92"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 795072
                            },
                            "coordinates": [
                                "-74.65",
                                "5.88"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 595829
                            },
                            "coordinates": [
                                "-73.83",
                                "3.83"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 597604
                            },
                            "coordinates": [
                                "-71.12",
                                "2.65"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 587822
                            },
                            "coordinates": [
                                "-72.05",
                                "-0.74"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 584251
                            },
                            "coordinates": [
                                "-68.32",
                                "3.99"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 584259
                            },
                            "coordinates": [
                                "-71.89",
                                "-0.77"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 584540
                            },
                            "coordinates": [
                                "-71.89",
                                "-0.75"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 582992
                            },
                            "coordinates": [
                                "-70.9",
                                "-1.41"
                            ]
                        },
                        {
                            "type": "Point",
                            "properties": {
                                "occurrenceID": 583225
                            },
                            "coordinates": [
                                "-71.03",
                                "-1.16"
                            ]
                        }
                    ]
                }
            }
        ]
    }

For more information about the structure of the GeoJSON format, please see:

[http://www.geojson.org/geojson-spec.html](http://www.geojson.org/geojson-spec.html)