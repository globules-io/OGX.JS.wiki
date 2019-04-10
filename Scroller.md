>OGX.Scroller is basically a vertical scroll pane with a slider/button that works both on iOS and Android webviews.

## Instantiate
     
     let config = {
          container:_SELECTOR_,
          auto_scroll:true|false  //defaults to true,
          zindex:_INT_, //defaults to 9999
          observe:_BOOL_, //defaults to true,
          trigger:_BOOL_ //defaults to true
     };
     let scroller = new OGX.Scroller(config);


>In many cases, you'd want to wait for the component to be ready before you can add content to it. This component as an embedded process that fires an event when it is ready to run. Unfortunately, you cannot listen to the HTML element of this component before it is created, and listening to it after its creation might miss the event. Instead you should listen for that event from within the view and not the component element.

>In short **DO NOT DO** (it might miss the READY event on faster devices)

    scroller = new OGX.Scroller(...
    scroller.el.on(OGX.Scroller.READY, function(...

>but **DO** (from within a view)

    this.el.on(OGX.Scroller.READY, function(__e, __data){
        that.el.off(OGX.Scroller.READY);  //Turn it off right away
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

## Muting

> If _trigger_ is set to _true_ in the _config_, you can temporarily mute the component (no triggering of events) without changing _config.trigger_ to false, by calling the _mute_ method. Then restore it by using the _vocal_ method

     scroller.mute();
     scroller.val();

## Listening

     scroller.el.on(
          OGX.Scroller.READY |
          OGX.Scroller.TOP  |
          OGX.Scroller.BOTTOM |
          OGX.Scroller.SCROLL, function(__event, __data){
     });

     scroller.el.off(
          OGX.Scroller.READY |
          OGX.Scroller.TOP  |
          OGX.Scroller.BOTTOM |
          OGX.Scroller.SCROLL
     );
          

## Scrolling

>Scroll to the top/bottom

     scroller.top();
     scroller.bottom();

