### Leaflet source code modification to support upper case parameters for WMS Request ###
The current Humboldt GeoVisor application uses MapServer 6.1, it only accepts request using upper case url parameters.

Leaflet always send WMS URL requests using lower case parameters.

Users of Mapser 6.1 must modify leaflet source code to support upper case parameters.

These are the changes that must be implemented to get it working:

File: `layer/tile/TileLayer.WMS.js` changed from:

	return url + L.Util.getParamString(this.wmsParams, url) + "&bbox=" + bbox;

to

	return url + L.Util.getParamString(this.wmsParams, url) + "&BBOX=" + bbox;

And file: `core/Util.js` from:

	for (var i in obj) {
		if (obj.hasOwnProperty(i)) {
			params.push(encodeURIComponent(i) + '=' + encodeURIComponent(obj[i]));
		}
	}

to

	for (var i in obj) {
		if (obj.hasOwnProperty(i)) {
			k=i.toUpperCase();
			params.push(encodeURIComponent(k) + '=' + encodeURIComponent(obj[i]));
		}
	}