# Roulette

>OGX.Roulette is a component used to display a list in an infinite way like a casino slot machine cylinder where fruits and symbols are displayed. Mobile is not specified in its name because it belongs to the SHARED elements of the framework between web and mobile. It is more suitable for mobile though.

## Instanciate
   
     let config = {
          container:_SELECTOR_,
          enabled:true|false, //default to true

     };
     let roulette = new OGX.Roulette(config);

## Enable/Disable

     roulette.disable();
     roulette.enable();

## Get/Set

>Get the current value

     let value = roulette.val();

>Set the current value

     roulette.val(_VALUE_);
