> GridSwiper is a dual axis infinite (or limited to depthX/depthY) swiper. This component re-uses its 5 grid cells rendered in a star pattern and moves them around depending on the direction of the swipe for performance rendering in mind, just like a tile engine.

> GridSwiper can render content in its virtual grid based on a map (and limited to that map's depth/size), or based on content added every time a swipe has completed.

## Instantiate

     let config = {
          container:_SELECTOR_, //Required, the HTML element
          map:_ARRAY_ //Required,
          depth:_OBJECT_ //Optional
     };
     let swiper = new OGX.Gridswiper(config);

## Enable/Disable

     swiper.enable();
     swiper.disable();

# Destroy
 
     swiper.destroy();




