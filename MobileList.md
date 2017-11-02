# MobileList
>OGX.MobileList is a proxy object, a combination of [[OGX.MobileScrollContainer|MobileScrollContainer]] and [[OGX.DynamicList|DynamicList]]. It automatically instantiates both classes within itself. Since [[OGX.DynamicList|DynamicList]] requires also [[OGX.Templater|Templater]] and [[OGX.List|List]], they should be added to your project is you intent to use this component.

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

