**Renaming pending**

# OGX.MobileTabs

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

>This component is bindable with _OGX.MobileViewSwiper_ using _OGX.MobileViewSwiper_ as main object (wip)

     swiper.bind(tabs);
     swiper.unbind(tabs);


## Destoy
     
     tabs.destroy();