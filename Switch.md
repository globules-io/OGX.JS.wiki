# OGX.Switch

>OGX.Switch is a simple switch that toggles between two values.

## Instantiate

     let config = {
          container:_SELECTOR_, //Required, selector
          data:[{label:_STRING_, value:*}, {label:_STRING_, value:*}],  //Defaults to [{label:'OFF', value:0}, {label:'ON', value:1}] //Optional
          enabled:true|false, //Optional, defaults to true
          name:_STRING_, //Optional
          value:*, //The current value
          speed:_INT_ //Optional, animation speed, defaults to 250ms          
     };
     let switch = new OGX.Switch(config);

## Toggle

     switch.toggle();

## Enable/Disable

     switch.enable();
     switch.disable();

## Listen

     switch.el.on(OGX.Switch.TOGGLE, function(__event, __value){
     });

     switch.el.off(OGX.Switch.TOGGLE);

## Get/Set

     switch.val(); //Retrieve value
     switch.val(__value); //Set value
     

## Destroy

     switch.destroy();