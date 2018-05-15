> _OGX.JS_ provides another swipe component, _OGX.ViewSwiper_. Unlike [[OGX.QuadSwiper|QuadSwiper]], _OGX.ViewSwiper_ expects a limited number of panels (or views) and is only swipeable horrizontally. 

## Instantiate

> _OGX.ViewSwiper_ can be used in different manners. It can be used to automatically add to the stage the views declared in the view array. In this case, _ARRAY_ is an array of view configuration objects. It expects the same object as you would use by adding to the stage using _app.AddToStage()_ method. You must also pass the instance of _OGX.App_ (your app) so it can use its addToStage method to create the views.

     let config = {
          container: _STRING_, //Required, the HTML element
          views: _ARRAY_, //Requited, an array,
          core: _OGX.App_ //(Required if intent to addToStage), the instance of OGX.App (your app)
     };
     let swiper = new OGX.ViewSwiper(config);

> For instance, we could use this component for a home view, which would display 3 sub views, such as Login, Register and Recover. In this case, we would do

    let config = {
         container:'#home',
         core:app,
         views:[
              {view:'Login', template:'Login', observe:false},
              {view:'Register', template:'Register', observe:false},
              {view:'Recover', template:'Recover', observe:false}
         ]
    };
    let swiper = new OGX.ViewSwiper(config);

> If you simply want to create the swiper and its (empty) views and deal with the content on your own, just instantiate the components with an array of string. The component will detect that you are not trying to add views to the stage and will simply create empty views instead.

     let config = {..., views:['A', 'B', 'C']};

## Methods

> To show/slide to a view, pass its position

     swiper.showView(_INT_);

## Listen

> You can listen to user interactions over this component by doing

     swiper.el.on(
          OGX.ViewSwiper.READY | //Fires when the component is ready
          OGX.ViewSwiper.SWIPE | //Fires when the user has swiped
          OGX.ViewSwiper.DRAG  | //Fires when the user starts a drag (before it is transformed to a swipe)
          OGX.ViewSwiper.RESTORE, //Fires if DRAG isn't converted to SWIPE and restores the positions
          function(__event, __data){
          }
      );

> To stop listening

    swiper.el.off(
          OGX.ViewSwiper.READY | //Fires when the component is ready
          OGX.ViewSwiper.SWIPE | //Fires when the user has swiped
          OGX.ViewSwiper.DRAG  | //Fires when the user starts a drag (before it is transformed to a swipe)
          OGX.ViewSwiper.RESTORE //Fires if DRAG isn't converted to SWIPE and restores the positions
      );

## Destroy

> To destroy this component, do

     swiper.destroy();

> Note that calling destroy will also remove/destroy any view from the app if the component was used to instantiate views.

