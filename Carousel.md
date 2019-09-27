> _OGX.JS_ provides another swipe component, _OGX.Carousel_. Unlike [[OGX.GridSwiper|GridSwiper]], _OGX.Carousel_ expects a limited number of panels (or views) and is only swipeable horizontally. 

<p align="center"><img src="https://drive.google.com/uc?id=1KW_SC86boFZ_-WTxOB2UAXdCwdvR0gTs" style="display:inline-block; margin:auto;"/><p>
<p align="center"><i>Carousel + Dots</i></p>

## Stack

> Extends

     Uxi, Touch

## OML

> Format

     "selector:Carousel":{CONFIG}

> Example

      "#selector:Carousel":{ 
           "id":"someid"             
           "node:OML":[
                {"default:Views.Dummy":{
                     "id":"viewA", 
                      "template":"Dummy", 
                      "data":{"word":"Hello"}}
                },
                {"default:Views.Dummy":{
                      "id":"viewB",
                      "template":"Dummy", 
                      "data":{"word":"Goodbye"}}
                }                        
            ]            
      }  

## Instantiate

     let config = {
          container: _STRING_, //Required, the HTML element
          views: _ARRAY_, //Requited, an array,
          core: _OGX.App_ //(Required if intent to addToStage), the instance of OGX.App (your app),
          blur:_BOOL_ //Optional, defaults to true, if the component should blur views out of display
     };
    
    //from a Uxi
    let carousel = this.create('Carousel', config);

    //With OML from a Uxi
    OGX.Object.render(this, {"#selector:Carousel":{}});

    //from OGX.Object
    let carousel = OGX.Object.create('Carousel', config);   

## Methods

> To show/slide to a view, pass its position

     carousel.showPanel(_INT_);

> To get the current displayed panel

     let current = carousel.getPanel();

> To add a view

     carousel.addView(_OBJECT_OR_STRING);

> To remove a view
 
     carousel.removeView(_INDEX_);

> To get the current view object (if views are OGX.Views)

     let view = carousel.getViewView();

## Events

     OGX.Carousel.READY    //Fires when the component is ready
     OGX.Carousel.SWIPE    //Fires when the user has swiped
     OGX.Carousel.DRAG     //Fires when the user starts a drag (before it is transformed to a swipe)
     OGX.Carousel.RESTORE, //Fires if DRAG isn't converted to SWIPE and restores the positions

## Destroy

> To destroy this component, do

     carousel.destroy();

> Note that calling destroy will also remove/destroy any view from the app if the component was used to instantiate views.

