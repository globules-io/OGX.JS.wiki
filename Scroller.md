> OGX.Scroller is basically a vertical scroll pane with a slider/button that works both on iOS and Android webviews.

### Instantiate
     
     let config = {
          el:_SELECTOR_,
          auto_scroll:true|false  //defaults to true, scrolls down when new content is added
          zindex:_INT_,           //defaults to 9999
          observe:_BOOL_,         //defaults to true,
          trigger:_BOOL_          //defaults to true,
          user_scroll:_BOOL_      //defaults to true
     };
     let scroller = new OGX.Scroller(config);

> OGX.JS already handles instantiating _scrollers_ in _views_, _windows_, _popups_ and most of the components that would require a scroll. If for some reason you still need to use a _scroller_ for a part of a view, keep reading. Otherwise, use the _scroll_ flag of the _view/component/etc._.

> Now if you decide to use a _scroller_, in many cases, you'd want to wait for the component to be ready before you can add content to it. This component as an embedded process that fires an event when it is ready to run. 

    $('#myDiv').on(OGX.Scroller.READY, function(__e, __data){
        $('#myDiv').off(OGX.Scroller.READY);  //Turn it off right away
        //now you can add content to scroller.getInner() which is the inner HTML element of the scrollpane
        let inner = scroller.getInner();
        $(inner).append(_SOME_HTML_CONTENT);
    });

> Important note, the height of the target container **must be set** in pixels or percent.

### OML

     {"default:Scroller": { 
           "node:OML": [{...}]
     }}

### Get/Set

>Retrieve the HTML elements representing the content (inner) and the scroller object (outer).

     scroller.getInner();
     scroller.getOuter();

>The inner HTML element is the one to use to add content to your scroller. The outer is the HTML element the component was instantiated in, which is also the mask (visible zone). You must set an height to you div to create an "overflow" for the scroller to work.


### Updating/Redrawing

>In order to update/force the redraw of the _scroller_ (for instance, once its content has been updated) you can use the following:

     scroller.update();

>By default, via the _observe_ config parameter, the _scroller_ will watch for added or removed elements in its inner container and will redraw the scroll bar accordingly. There is no need to use the update method if _observe_ is set to true.

### Muting

> If _trigger_ is set to _true_ in the _config_, you can temporarily mute the component (no triggering of events) without changing _config.trigger_ to false, by calling the _mute_ method. Then restore it by using the _vocal_ method

     scroller.mute();
     scroller.vocal();

### Overflow `1.25.0+`

> You can also control the overflow of the scroller. Turning off the overflow disable the Scroller and display the entire content.

     scroller.overflow(false);

### Overflows `1.42.0+`

> Get the scroller overflowing height in pixels. This method returns `false` if the height of the content of the scroller is less than its container.

    scroller.overflows();

### Percent `1.26.0+`
> To retrieve the current scroll position in percent.

     scroller.percent();

### userScroll `1.58.0+`
> To turn on/off the user scrolling. Note that the scrolling is still available via code if set to off.

     scroller.userScroll(true|false);

### Events

   
     OGX.Scroller.READY |
     OGX.Scroller.TOP  |
     OGX.Scroller.BOTTOM |
     OGX.Scroller.SCROLL |
     OGX.Scroller.START | 
     OGX.Scroller.END

          

## Scrolling

> Scroll to the top/bottom

     scroller.top();
     scroller.bottom();
     scroller.scroll(_INT_); //ie scroller.scroll(150);

