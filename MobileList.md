# MobileList
>MobileList is a proxy object, a combination of [[MobileScrollContainer|MobileScrollContainer]] and [[DynamicList|DynamicList]]. It automatically instantiates both classes within itself.

## Instantiate

     let config = {
          container:_SELECTOR_, 
          natural_scroll:true|false, //OGX.MobileScrollContainer option
          ... //other options inherited from OGX.DynamicList
     }
     let list = new OGX.MobileList(config);

## Get/Set

     list.getList();
     list.getScroller();

## Destroy
  
     list.destroy();

>Destroying this component also destroys both the list and the scroll components

