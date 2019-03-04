# OGX.GeoTools

> OGX.JS comes with a helper object _OGX.GeoTools_ to use when it comes to dealing with Google Maps Javascript API + Places API. It provides a bunch of methods as shortcuts to acquire or transform locations information. To use this component you have to enable Google Maps and Places APIs and add the necessary links to Google resources in your index page.

     <script type="text/javascript" src="https://maps.googleapis.com/maps/api/js?key=_YOUR_KEY_&libraries=places"></script>

## Instantiate

     var geotools = OGX.GeoTools();

> to do : document map obj methods

## Events

> To check if the map is ready to use, do

      $(document).on(OGX.GeoTools.MAP_LOADED, function(){
           //map ready
      });
      geotools.setMap(map);

> to do : document other events

## Geo Methods

> Get distance in meters between two locations

     geotools.getDistance(__lat0, __lng0, __lat1, __lng1);

> Retrieve latitude and longitude given a partial or complete address

     geotools.addressToLatLng(
          __address, //String, partial or complete address
          __callback, //Function, return callback
          __params, //Object, optional, optional obj that will be returned in the callback 
     ) 

> Retrieve address given location object

     geotools.latLngToAddress(
          __loc, //Object, such as {lat:_NUMBER_, lng:_NUMBER_}
          __cb, //Function, return callback
          __params //Object, optional, optional obj that will be returned in the callback 
     );

> Retrieve location object given zip/postal code

     geotools.zipToLatLng(
          __zip, //String, zip or postal code
          __cb, //Function, return callback
          __params //Object, optional, optional obj that will be returned in the callback 
     );


> Convert zip/postal code to address

     geotools.zipToAddress(
          __zip, //String, zip or postal code
          __callback, //Function, return callback
          __params, //Object, optional, optional obj that will be returned in the callback  
     );


> Retrieve the geo boundaries of a city

    geotools.getCityBoundaries = function(
          __city, //String, city
          __state, //String, state or province
          __country, //String, usa or canada
          __cb, //Function, return callback
          __params //Object, optional, optional obj that will be returned in the callback 
    );

> Convert a location object (latitude + longitude) into zip/postal code

     geotools.latLngToZip(
          __loc, //Object, such as {lat:_NUMBER_, lng:_NUMBER_}
          __cb, //Function, return callback
          __params //Object, optional, optional obj that will be returned in the callback 
     );

> Convert a location object (latitude + longitude) into a country, state, city object

     geotools.latLngToCountryStateCity(
          __loc, //Object, such as {lat:_NUMBER_, lng:_NUMBER_}
          __cb, //Function, return callback
          __params //Object, optional, optional obj that will be returned in the callback 
     );

> Attempt to convert a partial address into a country, state, city object

     geotools.partialAddressToCountryStateCity(
          __address, //String, partial or complete address
          __callback, //Function, return callback
          __params, //Object, optional, optional obj that will be returned in the callback 
     );

> The returned object to the callback is an object with the following format

     {country:_2_letter_code_, state:_string_, city:_string_, zip:_string_, number:_string_, lat:_number_, lng:_number_}

> To clean an address object and keep certain properties only (_city_, _state_ in this example), do

     let address = geotools.clean(address, ['city', 'state']);


