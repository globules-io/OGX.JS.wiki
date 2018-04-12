(To be renamed OGX.ScrollList)

# OGX.ScrollList
>OGX.ScrollList is a proxy object, a combination of [[OGX.Scroller|Scroller]] and [[OGX.DynamicList|DynamicList]]. It automatically instantiates both classes within itself. Since _OGX.DynamicList_ requires also [[OGX.Templater|Templater]] and [[OGX.List|List]], they should be added to your project is you intent to use this component.

## Instantiate

     let config = {
          container:_SELECTOR_, 
          natural_scroll:true|false, //OGX.MobileScrollContainer option
          scroller_zindex:_INT_ //OGX.MobileScrollContainer option
          ... //other options inherited from OGX.DynamicList
     }
     let list = new OGX.SCrollList(config);

## Get/Set

     list.getList();
     list.getScroller();

## Destroy
  
     list.destroy();

>Destroying this component also destroys both the list and the scroll components

