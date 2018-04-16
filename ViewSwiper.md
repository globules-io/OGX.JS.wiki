> _OGX.JS_ provides another swipe component, _OGX.ViewSwiper_. Unlike [[OGX.QuadSwiper|QuadSwiper]], _OGX.ViewSwiper_ expects a limited number of panels (or views) and is only swipeable horrizontally. 

## Instantiate

     let config = {
          container: _STRING_, //Required, the HTML element
          views: _ARRAY_, //Requited, an array of unique names
     };
     let swiper = new OGX.ViewSwiper(config);