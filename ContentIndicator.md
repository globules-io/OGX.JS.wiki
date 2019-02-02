> OGX.ContentIndicator is a very simple object to display the number of slides/panels/views and to indicate which slide/panel/view is currently displayed, and is bindable with some other components.

<p align="center">
![OGX.JS ContentIndicator](https://drive.google.com/uc?id=1KW_SC86boFZ_-WTxOB2UAXdCwdvR0gTs)
</p>

_ContentIndicator bound to Swiper_

## Instantiate 

     let config = {
          container:_STRING_, //selector
          current:_INT_, //the current active light
          total:_INT_, //the total of lights to display
          clickable:_BOOL_ //if the lights are clickable
     };
    
     let indic = new OGX.ContentIndicator(config);

## Set

    indic.select(_INDEX_);

## Bind

     indic.bind(_UNIQUE_NAME_, _COMPONENT_);

> To bind this component and have it change the active light by swiping over a swiper

     indic.bind('whatever', swiper);

## Destroy

     indic.destroy();




