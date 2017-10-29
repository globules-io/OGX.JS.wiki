# MobileTabs

>OGX.MobileTabs is a simple component to display a list tabs. It is bindable with other components of the OGX.JS framework.

## Instantiate

     let config = {
          container:_SELECTOR_,
          tabs:_ARRAY_,
          enabled:true|false, //Defaults to true
     };
     let tabs = new OGX.MobileTabs(config);

## Get/Set

     tabs.selectTab(_TAB_NAME_);
     tabs.selectIndex(_TAB_INDEX_);

## Listen

     tabs.el.on(OGX.MobileTabs.SELECT, function(__event, __data){
     });
     tabs.el.off(OGX.MobileTabs.SELECT);

## Bind

## Destoy
     
     tabs.destroy();