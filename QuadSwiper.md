# OGX.QuadSwiper

>OGX.QuadSwiper is an infinite swiper (left/right) over multiple rows, with a limited depth (up/down). You can use it to create an horizontal infinite swiper, that can also swipe up/down to another infinite row if you want to but can be as simple one row only. You can also render more complicated objects such as [[OGX.Calendar|Calendar]] which uses this component.

>OGX.QuadSwiper is built around the idea to always reuse HTML element and never empty/recreate elements, for performance purposes.

## Instantiate

     let config = {
          container:_SELECTOR_, //Required, the HTML element
          depth:_INT_, //Required, the number of rows
          row:_INT_, //Required, the current row
     };
     let swiper = new OGX.QuadSwiper(config);

## Enable/Disable

     swiper.enable();
     swiper.disable();

