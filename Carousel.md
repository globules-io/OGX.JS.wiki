> _OGX.JS_ provides another swipe component, _OGX.Carousel_. Unlike [[OGX.GridSwiper|GridSwiper]], _OGX.Carousel_ expects a limited number of panels (or views) and is only swipeable horizontally. 

<p align="center"><img src="https://drive.google.com/uc?id=1KW_SC86boFZ_-WTxOB2UAXdCwdvR0gTs" style="display:inline-block; margin:auto;"/><p>
<p align="center"><i>Carousel + Dots</i></p>

## Stack

> Extends

     Uxi, Touch

## OML

> Format

     "selector:Carousel":OBJECT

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

## Create

> _Carousel_ can also be instantiated on the fly, during runtime.

     let config = {
          container: _STRING_, //Required, the HTML element
          views: _ARRAY_, //Requited, an array,
          core: _OGX.App_ //(Required if intent to addToStage), the instance of OGX.App (your app),
          blur:_BOOL_ //Optional, defaults to true, if the component should blur views out of display
     };

> If the object you are instantiating from is not extending [[Uxi|Uxi]], you can still create the object and add it later to a node.

     let carousel = OGX.Object.create('Carousel', config);
     //do something else
     this.add(carousel);

> If you are instantiating from an object extending [[Uxi|Uxi]], which should most likely be the case, the you can use a shortcut method to create then add

      let carousel = this.create('Carousel', config);

> In this case, the Carousel is already added to the nodes on the creating object. It will inherit of state (focused, blurred) of the creating object.

> For instance, we could use this component for a home view, which would display 3 sub views, such as Login, Register and Recover. In this case, we would do

    let config = {
         container:'#home',
         core:app,
         views:[
              {name:'Login', template:'Login', observe:false},
              {name:'Register', template:'Register', observe:false},
              {name:'Recover', template:'Recover', observe:false}
         ]
    };

    let carousel = OGX.Object.create('Carousel', config);

> Note that the views instantiated within this component will receive a blur/focus call when the user swipes.

> If you simply want to render HTML content instead of adding views, simply pass the content as string.

     let config = {..., views:['<span>View A</span>', '<span>View B</span>', '<span>view C</span>']};

> And if you stored your templates in the templater, then do instead
  
     let config = {..., views:[OGX.Templater.getTemplate('myTemplateA'), OGX.Templater.getTemplate('myTemplateB'), OGX.Templater.getTemplate('myTemplateC')]};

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

