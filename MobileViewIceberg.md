**renaming pending**
# OGX.MobileViewIceberg

>OGX.MobileViewIceberg represents a single container containing 2 or 3 views. The concept of iceberg comes from the fact that one part of the container is visible but there is more to it like the bloc of ice floating in the sea. Swiping left or right slides the main view to reveal an "hidden" part of it (via another view).

>A practical example would be: you have a view that takes the whole screen and swiping LEFT could reveal a menu on the right side of the screen. The right side of the screen doesn't have to be of the same size as the main view, hence the term iceberg. The main view is still partially visible on the screen, but now a previously hidden right view/menu is displayed. Swiping RIGHT hides the menu and the main view take the entirety of the screen again.

## Instantiate
     let config = {
          container:_SELECTOR_, 
          left:_WIDTH_, //in % or px
          right:_WIDTH_ //in % or px
     };
     let iceberg = new OGX.MobileViewIceberg(config);

>You can use _left_ or _right_ or both.

## Listen
     iceberg.el.on(
          OGX.MobileViewIceberg.READY |
          OGX.MobileViewIceberg.SWIPE |
          OGX.MobileViewIceberg.SWIPE_LEFT |
          OGX.MobileViewIceberg.SWIPE_RIGHT, 
          function(__event, __data){
     });

     iceberg.el.off(
          OGX.MobileViewIceberg.READY |
          OGX.MobileViewIceberg.SWIPE |
          OGX.MobileViewIceberg.SWIPE_LEFT |
          OGX.MobileViewIceberg.SWIPE_RIGHT
    );

## Destroy

     iceberg.destroy();
