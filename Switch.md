# OGX.Switch

>OGX.Switch is a simple switch that toggles between two values.

## Instantiate

     let config = {
          container:_SELECTOR_,
          data:[{label:_STRING_, value:*}, {label:_STRING_, value:*}],  //Defaults to [{label:'OFF', value:0}, {label:'ON', value:1}]
          enabled:true|false,
          value:*, //The current value
          speed:_INT_ //Animation speed, defaults to 250ms          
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