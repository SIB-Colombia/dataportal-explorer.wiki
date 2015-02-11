The goal of the API to query REST of SIB Colombia's data portal is return of the occurrences of the biological records in GeoJSON format so they can be consumed by viewers and geospatial mapping tools.  

The system get REST requests with protocol GET requesting a JSON object and receives like a answer the set of occurrences in GeoJson format (international standard for mapping data)

###Consultation URL###
Syntax:

**http://maps.sibcolombia.net/rest/occurrences/<`action`>?<`parameter list`>**

Where *http://maps.sibcolombia.net* corresponds to URL where is installed the SIB Colombia's data portal that is to be consumed and */rest/occurrences/* is the web services route that provides the geographic points for biological records.

###Action###

- mappoints: returns a biological records list like points (longitude, latitude).

###Mappoints action###

Syntax:

**http://maps.sibcolombia.net/rest/occurrences/mappoints?<`parameter list`>**

where parameter list is a set of coded URL like code - value that including any of the following keys:

- **scientificname:** Returns the biological records whose scientific name corresponds to the requested.

- **commonname:** Returns the biological records whose common name corresponds to the requested.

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

- **originparamocode:** Returns the biological records located within the "paramo" requested through iso code.

- **originmarinezonecode:** Returns the biological records located within the marine zone requested through iso code.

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

- **http://maps.sibcolombia.net/rest/occurrences/mappoints?originisocountrycode=CO&maxresults=100**

This query returns the first 100 biological records that are located in Colombia (CO).

- **http://maps.sibcolombia.net/rest/occurrences/mappoints?originisocountrycode=CO&scientificname=Euterpe+precatoria&maxresults=100**

This query returns the first 100 biological records that are located in Colombia (CO), whse scientific name is: "Euterpe precatoria".

The response received as GeoJSON to make this request is:


    "hostUrl": "http://maps.sibcolombia.net/rest/occurrences/mappoints",
    "query": {
        "originisocountrycode": "CO",
        "scientificname": "Euterpe precatoria",
        "maxresults": "100"
    },
    "count": "100",
    "start": 0,
    "totalMatched": 6324,
    "type": "FeatureCollection",
    "features": [
        {
            "taxonName": "Euterpe precatoria",
            "type": "Feature",
            "key": "674240",
            "geometry": {
                "type": "GeometryCollection",
                "geometries": [
                    {
                        "occurrenceID": "674240",
                        "type": "Point",
                        "coordinates": [
                            "-77.9019",
                            "2.60194"
                        ]
                    },
                    {
                        "occurrenceID": "674336",
                        "type": "Point",
                        "coordinates": [
                            "-66.8575",
                            "1.22978"
                        ]
                    },
                    {
                        "occurrenceID": "377950",
                        "type": "Point",
                        "coordinates": [
                            "-77.5",
                            "5.56667"
                        ]
                    },
                    {
                        "occurrenceID": "377957",
                        "type": "Point",
                        "coordinates": [
                            "-73.385",
                            "4.58583"
                        ]
                    },
                    {
                        "occurrenceID": "795061",
                        "type": "Point",
                        "coordinates": [
                            "-77.03",
                            "3.92"
                        ]
                    },
                    {
                        "occurrenceID": "934019",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "940099",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941311",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "936360",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "936365",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "936672",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "935495",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "935539",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "935827",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "931600",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "932128",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "932854",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "932894",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "932912",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "931943",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931944",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "932333",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "932409",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "938231",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "941115",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "934983",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "935753",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "936236",
                        "type": "Point",
                        "coordinates": [
                            "-76.72",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "939835",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "940105",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "940681",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941254",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941233",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941238",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941496",
                        "type": "Point",
                        "coordinates": [
                            "-76.76",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "942848",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "941777",
                        "type": "Point",
                        "coordinates": [
                            "-76.75",
                            "5.43"
                        ]
                    },
                    {
                        "occurrenceID": "943547",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "942415",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "943950",
                        "type": "Point",
                        "coordinates": [
                            "-76.71",
                            "5.38"
                        ]
                    },
                    {
                        "occurrenceID": "944620",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.41"
                        ]
                    },
                    {
                        "occurrenceID": "944658",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.41"
                        ]
                    },
                    {
                        "occurrenceID": "944714",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.41"
                        ]
                    },
                    {
                        "occurrenceID": "944770",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.41"
                        ]
                    },
                    {
                        "occurrenceID": "934068",
                        "type": "Point",
                        "coordinates": [
                            "-76.7",
                            "5.39"
                        ]
                    },
                    {
                        "occurrenceID": "931404",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931406",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931435",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931197",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "929881",
                        "type": "Point",
                        "coordinates": [
                            "-77.25",
                            "3.97"
                        ]
                    },
                    {
                        "occurrenceID": "929906",
                        "type": "Point",
                        "coordinates": [
                            "-77.25",
                            "3.97"
                        ]
                    },
                    {
                        "occurrenceID": "929979",
                        "type": "Point",
                        "coordinates": [
                            "-77.25",
                            "3.97"
                        ]
                    },
                    {
                        "occurrenceID": "930413",
                        "type": "Point",
                        "coordinates": [
                            "-77.19",
                            "4.03"
                        ]
                    },
                    {
                        "occurrenceID": "931337",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931544",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "931736",
                        "type": "Point",
                        "coordinates": [
                            "-77.21",
                            "3.99"
                        ]
                    },
                    {
                        "occurrenceID": "795074",
                        "type": "Point",
                        "coordinates": [
                            "-77",
                            "3.92"
                        ]
                    },
                    {
                        "occurrenceID": "897018",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897038",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897043",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897096",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897101",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897103",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897126",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897132",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897153",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897166",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897171",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897391",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897402",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897428",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897446",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897508",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897716",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897722",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897703",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897778",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897838",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897843",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897856",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897867",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897937",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897942",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897948",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897961",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "897973",
                        "type": "Point",
                        "coordinates": [
                            "-68.66",
                            "3.81"
                        ]
                    },
                    {
                        "occurrenceID": "898708",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "898752",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "898776",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "898853",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "899196",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "899222",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "899228",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "899248",
                        "type": "Point",
                        "coordinates": [
                            "-68.82",
                            "3.74"
                        ]
                    },
                    {
                        "occurrenceID": "894492",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    },
                    {
                        "occurrenceID": "894502",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    },
                    {
                        "occurrenceID": "894486",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    },
                    {
                        "occurrenceID": "894508",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    },
                    {
                        "occurrenceID": "894528",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    },
                    {
                        "occurrenceID": "894533",
                        "type": "Point",
                        "coordinates": [
                            "-68.38",
                            "3.86"
                        ]
                    }
                ]
            }
        }
    ]

For more information about the structure of the GeoJSON format, please see:

[http://www.geojson.org/geojson-spec.html](http://www.geojson.org/geojson-spec.html)