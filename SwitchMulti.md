# SwitchMulti

>OGX.SwitchMulti is similar to the other Switch object except that it can has more positions than _on/off_.

## Instantiate

     let config = {
          container:_SELECTOR_,
          enabled:true|false,
          use_icons:true|false,
          use_labels:true|false,
          mode:_MODE_, //OGX.SwitchMulti.MODE_TOGGLE (default) | OGX.SwitchMulti.MODE_TARGET
          speed:_INT_, /Animation speed, defaults to 250ms
          data:_ARRAY_          
     };
     let swt = new OGX.SwitchMulti(config);

## Get/Set

>Set value and animate to it

     swt.val(_VALUE_);

>Get selected value

     swt.val();

## Enable/Disable

     swt.enable();
     swt.disable();

## Listen

     swt.el.on(OGX.SwitchMulti.CHANGE, function(__event, __data){
     });

     swt.el.off(OGX.SwitchMulti.CHANGE);
          

## Destroy

     swt.destroy();