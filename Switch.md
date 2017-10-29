# Switch

>OGX.Switch is a simple switch that toggles between two values.

## Instantiate

     let config = {
          container:_SELECTOR_,
          data:[{label:_STRING_, value:*}, {label:_STRING_, value:*}],
          
     };
     let switch = new OGX.Switch(config);

## Get/Set

## Listen

     switch.el.on(OGX.Switch.TOGGLE, function(__event, __value){
     });

     switch.el.off(OGX.Switch.TOGGLE);
     

## Destroy

     switch.destroy();