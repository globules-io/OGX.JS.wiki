>_OGX.Iceberg_ represents a single container containing 2 or 3 views. The concept of iceberg comes from the fact that one part of the container is visible but there is more to it like the block of ice floating in the sea. Swiping left or right slides the main view to reveal an "hidden" part of it (via another view).

## Instantiate
     let config = {
          container:_SELECTOR_, 
          left:_WIDTH_, //in % or px
          right:_WIDTH_ //in % or px
     };
     let iceberg = new OGX.Iceberg(config);

> You can use _left_ or _right_ or both. If the _WIDTH_ is in pixels, the expected value is an int/number. If you wish to use percentage, you have to pass the % symbol and the expected value is a string, such as "30%". If you are using this component as stand alone, you do not need to pass a _main_ value, since the main view is always created by default.

> If you wish to auto instantiate views within the components, pass the view configuration object for each view instead, such as

     let config = {
          container:_SELECTOR_, 
          left:{width:'50%', name:'MyView', template:'MyTemplate', observe:false},
          main:{name:'SomeView', template:'SomeTemplate', observe:false},
          right:{width:200, name:'MyOtherView', html:'<div class="myclass"></div>', observe:false},
          core:app
     };
     let iceberg = new OGX.Iceberg(config);
     
> Note that in this case you will have to pass the instance of the app/core to the component so the app can instantiate views in it.

## Listen
     iceberg.el.on(
          OGX.Iceberg.READY |
          OGX.Iceberg.SWIPE |
          OGX.Iceberg.SWIPE_LEFT |
          OGX.Iceberg.SWIPE_RIGHT, 
          function(__event, __data){
     });

     iceberg.el.off(
          OGX.Iceberg.READY |
          OGX.Iceberg.SWIPE |
          OGX.Iceberg.SWIPE_LEFT |
          OGX.Iceberg.SWIPE_RIGHT
    );

## Destroy

     iceberg.destroy();

> Note that calling destroy will also remove/destroy any view from the app if the component was used to instantiate views.
