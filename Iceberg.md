# OGX.Iceberg

>OGX.Iceberg represents a single container containing 2 or 3 views. The concept of iceberg comes from the fact that one part of the container is visible but there is more to it like the bloc of ice floating in the sea. Swiping left or right slides the main view to reveal an "hidden" part of it (via another view).

>A practical example would be: you have a view that takes the whole screen and swiping LEFT could reveal a menu on the right side of the screen. The right side of the screen doesn't have to be of the same size as the main view, hence the term iceberg. The main view is still partially visible on the screen, but now a previously hidden right view/menu is displayed. Swiping RIGHT hides the menu and the main view take the entirety of the screen again.

## Instantiate
     let config = {
          container:_SELECTOR_, 
          left:_WIDTH_, //in % or px
          right:_WIDTH_ //in % or px
     };
     let iceberg = new OGX.Iceberg(config);

> You can use _left_ or _right_ or both. If the _WIDTH_ is in pixels, the expected value is an int/number. If you wish to use percentage, you have to pass the % symbol and the expected value is a string, such as "30%".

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
