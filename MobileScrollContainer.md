(To be renamed to OGX.Scroller)

# OGX.MobileScrollContainer

>OGX.MobileScrollContainer is basically a scrollpane with a slider/button that works both on iOS and Android webviews. Its exotic name comes from the fact that this framework was at some point only a few sparse components sometimes fighting to take over one another. Along the development, OGX.Scroller which wasn't as good as OGX.MobileScrollContainer lost the war and OGX.MobileScrollContainer stuck. The name was never changed and since many components rely on it, it was decided to keep its name as is. So it is what it is, at least for now.

## Instantiate
     
     let config = {
          container:_SELECTOR_,
          natural_scroll:true|false  //defaults to true,
          zindex:_INT_, //defaults to 9999
          observe:true|false //defaults to true
     };
     let scroller = new OGX.MobileScrollContainer(config);

>In most case, it is recommended to use the _natural_scroll_ option, which provides a smoother scrolling. On iOS webview, depending on the z ordering and positioning, in some race cases, the _natural_scroll_ might not work. To prevent this issue, you can turn off _natural_scroll_ and use the built in simulated scroll/throw.

>In many cases, you'd want to wait for the component to be ready before you can add content to it. This component as an embedded process that fires an event when it is ready to run. Unfortunately, you cannot listen to the HTML element of this component before it is created, and listening to it after its creation might miss the event. Instead you should listen for that event from within the view and not the component element.

>In short **DO NOT DO** (it might miss the READY event on faster devices)

    scroller = new OGX.MobileScrollContainer(...
    scroller.el.on(OGX.MobileScrollContainer.READY, function(...

>but **DO** (from within a view)

    this.el.on(OGX.MobileScrollContainer.READY, function(__e, __data){
        that.el.off(OGX.MobileScrollContainer.READY);  //Turn it off right away
        //now you can add content to scroller.getInner() which is the inner HTML element of the scrollpane
        let inner = scroller.getInner();
        $(inner).append(_SOME_HTML_CONTENT);
    });

>If you instantiate, then call a remote service that will add content the scroller, you might not need to listen to the READY event, as by the time your request comes back, the component should be ready (it's pretty fast). You should only listen to the READY event if you wish to add content to it right away after you created the instance.  

>Remember that scrollers are emebedded in the system, so unless you want to create a scroller yourself on a sub part of a view, you should simply use {scroll:true} when creating a view or window. In that case the scroller will already be ready once the constructor of the view is fired.

>Last note, the height of the target container must be set in pixels or percent.

## Get/Set

>Retrieve the HTML elements representing the content (inner) and the scroller object (outer).

     scroller.getInner();
     scroller.getOuter();

>The inner HTML element is the one to use to add content to your scroller. The outer is the HTML element the component was instantiated in, which is also the mask (visible zone). You must set an height to you div to create an "overflow" for the scroller to work.


## Updating/Redrawing

>In order to update/force the redraw of the scroller (for isntance, once its content has been updated) you can use the following:

     scroller.update();

>By default, via the _observe_ config parameter, the scroller will watch for added or removed elements in its inner container and will redraw the scroll bar accordingly. There is no need to use the update method if _observe_ is set to true.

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

