# MobileViewSwiper

>OGX.MobileViewSwiper is a container containing more than one view and displaying only one view at a time. It allows the end user to swipe (_LEFT|RIGHT_) from one view to the other. There is (virtually) no limit to the number of views/containers this object can hold.

>OGX.MobileViewSwiper can be bound to OGX.MobileTabs to automatically handle a tab change on a swipe, and a swipe/animation on tab tap.

## Instantiate

     let config = {
          container:_SELECTOR_,
          views:[
          ]
     };
     let swiper = new OGX.MobileViewSwiper(config);

## Destroy

     swiper.destroy();

>Destroying this object also executes the destroy methods of all views used within it.