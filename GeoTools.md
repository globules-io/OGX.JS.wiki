# GeoTools

> OGX.JS comes with a helper object _OGX.GeoTools_ to use when it comes to dealing with Google Maps Javascript API + Places API. It provides a bunch of methods as shortcuts to acquire or transform locations information. To use this component you have to enable Google Maps and Places APIs and add the necessary links to Google resources in your index page.

## Instantiate

     var geotools = OGX.GeoTools();

## Geo Methods

     geotools.addressToLatLng(
          __address, //String, partial or complete address
          __callback, //Function, return callback
          __params, //Object, optional, optional obj that will be returned in the callback 
     ) 
  


