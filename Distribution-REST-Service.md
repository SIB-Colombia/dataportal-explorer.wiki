## Summary ##
The distribution web service provides access to records distribution data with different degree precision.

This service can be used to list distribution of georeferenced species.

## Distribution list ##

### Distribution with one degree density ###
This service list the distribution of georeferenced species with density one degree for which SIB Colombia has data.

Syntax: [http://maps.sibcolombia.net/rest/distribution/onedegree/list](http://maps.sibcolombia.net/rest/distribution/onedegree/list "http://maps.sibcolombia.net/rest/distribution/onedegree/list")

### Distribution with point five degree density ###
This service list the distribution of georeferenced species with density point five degree for which SIB Colombia has data.

Syntax: [http://maps.sibcolombia.net/rest/distribution/pointfivedegree/list](http://maps.sibcolombia.net/rest/distribution/pointfivedegree/list "http://maps.sibcolombia.net/rest/distribution/pointfivedegree/list")

### Distribution with point two degree density ###
This service list the distribution of georeferenced species with density point two degree for which SIB Colombia has data.

Syntax: [http://maps.sibcolombia.net/rest/distribution/pointfivedegree/list](http://maps.sibcolombia.net/rest/distribution/pointtwodegree/list "http://maps.sibcolombia.net/rest/distribution/pointtwodegree/list")

### Distribution with point one degree density ###
This service list the distribution of georeferenced species with density point one degree for which SIB Colombia has data.

Syntax: [http://maps.sibcolombia.net/rest/distribution/pointfivedegree/list](http://maps.sibcolombia.net/rest/distribution/centidegree/list "http://maps.sibcolombia.net/rest/distribution/centidegree/list")

## Distribution resume info ##
This service shows resume information for cells of distribution. The system show resume information for _canonical_ (scientificname), taxons (_kingdom_, _phylum_, _class_, _order_, _family_, _genus_, _species_), _data_provider_name_, _data_provider_id_, _data_resource_name_, and _data_resource_id_

Syntax:

	http://maps.sibcolombia.net/rest/distribution/onedegree/stats/__ cellid __
Where `__ cellid __` is the cell (one degree) id which you wanna show resume info.

Syntax:

	http://maps.sibcolombia.net/rest/distribution/pointfivedegree/stats/__ cellid __/__ pointfivecellid __
Where `__ cellid __` is the cell (one degree) id and `__ pointfivecellid __` is the cell (point five degree) id which you wanna show resume info.

Syntax:

	http://maps.sibcolombia.net/rest/distribution/pointtwodegree/stats/__ cellid __/__ pointtwocellid __
Where `__ cellid __` is the cell (one degree) id and `__ pointtwocellid __` is the cell (point two degree) id which you wanna show resume info.

Syntax:

	http://maps.sibcolombia.net/rest/distribution/centidegree/stats/__ cellid __/__ centicellid __
Where `__ cellid __` is the cell (one degree) id and `__ centicellid __` is the cell (point one degree) id which you wanna show resume info.