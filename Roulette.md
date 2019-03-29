> _OGX.Roulette_ is a component used to display a list in an infinite way like a casino slot machine cylinder where fruits and symbols are displayed.

> It requires [[OGX.List|List]] and [[OGX.Templater|Templater]]

## Instantiate
   
     let config = {
          container:_SELECTOR_,
          enabled:true|false, //default to true
          list:_ARRAY_, //Required, an array of strings or objects
          value:_CURRENT_VALUE_ //Required, the value to display at start
          key:_STRING_, //Optional
          display:_DISPLAY_OBJECT_ //Optional          
     };
     let roulette = new OGX.Roulette(config);

## Enable/Disable

     roulette.disable();
     roulette.enable();

## Get/Set

>Get the current value

     let value = roulette.val();

>Set the current value

     roulette.val(_VALUE_, _ANIMATE_); //Animate is a boolean, defaults to true

>Make the component loop x times before displaying (and setting) the new value (like a slot machine)

     roulette.loopval(_LOOPS_, _VAL_);

>Set and render 

     roulette.setData(_OBJECT);

>Previous or next

     roulette.prev();
     roulette.next();

## Listening

     roulette.el.on(OGX.Roulette.CHANGE, function(__event, __value){
     });

     roulette.el.off(OGX.Roulette.CHANGE);
          

## Destroy

     roulette.destroy();

## Example

> To create an infinite looping roulette that display numbers from 1 to 10 and display 5

     let config = {container:'#myDIV', list:[{label:'01', value:1}, {label:'02', value:2}, ...], value:5);
     let roulette = new OGX.Roulette(config);

