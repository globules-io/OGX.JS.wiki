# OGX.SwitchMulti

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

>There are 2 different behaviors (_MODE_) for this component. _OGX.SwitchMulti.MODE_TOGGLE_ cycles from one value to the other on a tap, while OGX.SwitchMulti.MODE_TARGET moves to the closest location of a tap and takes the value of the corresponding item.

>To create a SwitchMulti component that has 3 positions, data would be

     data:[{label:_STRING_, value:*, icon:_STRING_}, {label:_STRING_, value:*, icon:_STRING_}, {label:_STRING_, value:*, icon:_STRING_}]

>Icons are positioned under the location of each value, while labels are positioned on top.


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