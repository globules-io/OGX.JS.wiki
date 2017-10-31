# MobileViewSwiper

>OGX.MobileViewSwiper is a container containing more than one view and displaying only one view at a time. It allows the end user to swipe (_LEFT|RIGHT_) from one view to the other. There is (virtually) no limit to the number of views/containers this object can hold.

>OGX.MobileViewSwiper can be bound to [[OGX.MobileTabs|MobileTabs]] to automatically handle a tab change on a swipe, and a swipe/animation on tab tap.

## Instantiate

     let config = {
          container:_SELECTOR_,
          views:_ARRAY_OF_VIEWS_,
          current:_INT_POSITION_IN_ARRAY_          
     };
     let swiper = new OGX.MobileViewSwiper(config);

## Get/Set

>To set and show the view to display

     swiper.showView(_INT_POSITION_IN_ARRAY_);

## Listen

     swiper.el.on(
          OGX.MobileViewSwiper.READY | //Triggered when the component is ready
          OGX.MobileViewSwiper.SWIPE |  //Triggered when the user swipes
          OGX.MobileViewSwiper.RESTORE , //Triggered when the user swipe didn't complete and the view was restored
          function(__event, __object){

     });

     swiper.el.off(
          OGX.MobileViewSwiper.READY |
          OGX.MobileViewSwiper.SWIPE |
          OGX.MobileViewSwiper.RESTORE
     );   

## Destroy

     swiper.destroy();

>Destroying this object also executes the destroy methods of all views used within it.