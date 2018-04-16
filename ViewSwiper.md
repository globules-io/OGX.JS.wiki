> _OGX.JS_ provides another swipe component, _OGX.ViewSwiper_. Unlike [[OGX.QuadSwiper|QuadSwiper]], _OGX.ViewSwiper_ expects a limited number of panels (or views) and is only swipeable horrizontally. 

## Instantiate

     let config = {
          container: _STRING_, //Required, the HTML element
          views: _ARRAY_, //Requited, an array
     };
     let swiper = new OGX.ViewSwiper(config);

> _OGX.ViewSwiper_ can be used in different manners. It can be used to automatically add to the stage the views declared in the view array. In this case, _ARRAY_ is an array of view configuration objects. It expects the same object as you would use by adding to the stage using _app.AddToStage()_ method.

> If you simply want to create the swiper and its (empty) views and deal with the content on your own, just instantiate the components with an array of string. The component will detect that you are not trying to add views to the stage and will simply create empty views instead.

     let config = {..., views:['A', 'B', 'C']};
