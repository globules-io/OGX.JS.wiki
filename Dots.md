> Dots is a very simple object to display the number of slides/panels/views and to indicate which slide/panel/view is currently displayed. It is automatically created as part of a [[Carousel|Carousel]] if the _dots_ parameter is set to _true_

<p align="center"><img src="https://drive.google.com/uc?id=1KW_SC86boFZ_-WTxOB2UAXdCwdvR0gTs" style="display:inline-block; margin:auto;"/><p>
<p align="center"><i>Carousel + Dots</i></p>

_Dots in Carousel_

## Stack

> Extends

     Touch

## Instantiate 

     let config = {
          container:_STRING_, //selector
          current:_INT_, //the current active light
          total:_INT_, //the total of lights to display
          clickable:_BOOL_ //if the lights are clickable
     };
    
     let dots = new OGX.Object.create('Dots', config);

## Methods

     dots.select(_INDEX_);


## Destroy

     dots.destroy();




