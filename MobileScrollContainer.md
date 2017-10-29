# MobileScrollContainer

>OGX.MobileScrollContainer is basically a scrollpane with a slider/button that works both on iOS and Android webviews. Its exotic name comes from the fact that this framework was at some point only a few sparse components sometimes fighting to take over one another. Along the development, OGX.Scroller which wasn't as good as OGX.MobileScrollContainer lost the war and OGX.MobileScrollContainer stuck. The name was never changed and since many components rely on it, it was decided to keep its name as is. So it is what it is, at least for now.

## Instantiate
     
     let config = {
          container:_SELECTOR_,
          natural_scroll:true|false  //defaults to true
     };
     let scroller = new OGX.MobileScrollContainer(config);

>In most case, it is recommended to use the _natural_scroll_ option, which provides a smoother scrolling. On iOS webview, depending on the z ordering and positioning, in some race cases, the _natural_scroll_ might not work. To prevent this issue, you can turn off _natural_scroll_ and use the built in simulated scroll/throw.

## Get/Set

>Retrieve the HTML elements representing the content (inner) and the scroller object (outer)

     scroller.getInner();
     scroller.getOuter();

## Updating/Redrawing

>In order to update/force the redraw of the scroller (for isntance, once its content has been updated) you can use the following:

     scroller.update();

## Listening

     scroller.el.on(
          OGX.MobileScrollContainer.READY |
          OGX.MobileScrollContainer.TOP  |
          OGX.MobileScrollContainer.BOTTOM |
          OGX.MobileScrollContainer.SCROLL, function(__event, __data){
     });

     scroller.el.off(
          OGX.MobileScrollContainer.READY |
          OGX.MobileScrollContainer.TOP  |
          OGX.MobileScrollContainer.BOTTOM |
          OGX.MobileScrollContainer.SCROLL
     );
          

## Scrolling

>Scroll to the top/bottom

     scroller.top();
     scroller.bottom();

