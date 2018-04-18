>In _OGX.JS_, windows are draggable sliding panels. If you wish to create a window like you would see in an operating system environment, you should use a [[popup|Popups]].

>Windows are parts of the core, can have static or relative sizes, a main icon, a toolbar with icons, a title, a head bar and a view.

>For the following documentation consider _app_ being an instance of [[OGX.Core|Core]]

## Instantiate 
     let config = {
        name:_STRING_, //Required        
        width: _WIDTH_% | _WIDTH_px, //Required
        scroll: true|false, //Optional, defaults to false,
        natural_scroll: true|false //Optional, defaults to true,
        html: _STRING_, //Optional, HTML string to append to the view of the window
        template: _STRING_, //Optional, HTML template to append to the view of the window
        css: _CUSTOM_CSS_CLASS_,
        style: OGX.Window.STYLE_NONE |
               OGX.Window.STYLE_CLOSE |
               OGX.Window.STYLE_BACK, //Optional, defaults to OGX.Window.STYLE_NONE
        anim: OGX.Window.ANIM_LEFT | 
                   OGX.Window.ANIM_RIGHT | 
                   OGX.Window.ANIM_TOP | 
                   OGX.Window.ANIM_BOTTOM, //Optional, default to 
        zindex: _INT_ ///Optional
     }; 
     let win = app.addWindow(config);

>Example - create a window of 50% screen width, with no head and without showing it:

     let config = {
        name: 'MyWindow',
        style: OGX.Window.STYLE_NONE,
        width: '50%'       
     };  
     let win = app.addWindow(config);

>Example - create a window of 300px width with a scrollable body and a 'BACK' head style and show it right away animating it (slide) coming FROM the LEFT

    let config = {
        name: 'MyWindow',
        style: OGX.Window.STYLE_BACK,
        width: '300px',
        anim: OGX.MobileWindow.ANIM_LEFT,
        scroll:true     
    };
    let win = app.addWindow(config);

### Scrolling
>If the _scroll_ property is set to true, a [[OGX.Scroller|Scroller]] is automatically created in the window, taking the full height of the window. If this case, to render some HTML within the view added to the window, do not use _this.render(_HTML_)_ (from within the view) but do:

      let win = app.getWindow(_WINDOW_NAME_);
      let container = win.getContainer();
      container.html(_HTML_);

>This insert your _HTML_ content inside the scroller. Using _this.render(_HTML_)_ would overwrite the scroller internal elements and thus destroy it partially. 

>There are two scrolling modes available in this component. In most cases, _naturalScroll_ is the better choice and should be used whenever possible. While the problem doesn't happen on Android Webview, the stack ordering of iOS Webview breaks the _naturalScroll_ in this particular case (scroll in anime-able window). To prevent this, you can use the _synthetic scroll_ by setting _naturalScroll_ to _false_, which will mimics the unavailable natural scroll.

## Get/Set

    let win = app.getWindow(_WINDOW_NAME); //Get the OGX.Window instance by passing its name   

> To get the OGX.Window instance of a window in another stage, you have to switch stages first 

    app.useStage('Stage2');
    let win = app.getWindow(_WINDOW_NAME_);

> Get the [[OGX.View|views]] instance embedded in a window

    let view = app.getWindowView(_WINDOW_NAME_, _SELECTOR_);

> If no selector is passed, the default view will be used. Remember that you can have a view that holds for instance 4 HTML elements which are themselves views.

> To add a view to a window

    app.addToWindow(
         {
             name: _WINDOW_NAME, //Required, String, name of the window
             view: _VIEW_, //Required, String, name of the view, i.e. OGX.Views.Test = 'Test'
             data: _OBJECT_, //Object, the data object for the view, optional
             container: _SELECTOR_ //String, The container where the view is going to be append to, i.e. '#mydiv'
         }
     );

> To remove a view from a window

    app.removeFromWindow(
        _WINDOW_NAME, //String, name of the window
        _SELECTOR _//String, the selector of the container where the view was append to
     );

> Check if a window exists

    app.windowExists(_WINDOW_NAME_);


## Blur/Focus
    app.blurWindow(_WINDOW_NAME);
    app.focusWindow(_WINDOW_NAME);

> The _blur_ method is automatically called when a window becomes fully hidden. The _focus_ method is called when the window becomes fully shown. You still have access to _blur_ or _focus_ any window at anytime. It is highly recommended to use these methods in the [[OGX.View|views]] that embedded inside a window, since they will be triggered too.

> The idea behind it is to turn off any listeners when the window is blurred to save on memory.

## Snooze/Wake
    app.snoozeWindow(_WINDOW_NAME);
    app.wakeWindow(_WINDOW_NAME);

> Snoozing a window will blur it as well but also detach it (off of the DOM) and becomes fully unavailable programmatically.

> Waking a window will re-attach the window and call focus upon it.

## Open
     //Create and open
     let win = app.addWindow(_CONFIG_);
     
     //Open existing window
     app.showWindow(
          {
               name:_WINDOW_NAME_, //Required, string
               anim:_ANIMATION_, //Optional, string or constant
               cb:_CALLBACK_, //Optional, function to be called once the window is fully shown
               params:_CALLBACK_PARAMS_, //Optional, params to apply to the callback
          }
     );



## Close

     app.hideWindow(
          {
               name:_WINDOW_NAME_, //Required, string
               anim:_ANIMATION_, //Optional, string or constant
               cb:_CALLBACK_, //Optional, function to be called once the window is fully shown
               params:_CALLBACK_PARAMS_, //Optional, params to apply to the callback
          }
     );

> The callback is optional and expect a function to be called once the window is fully hidden. If no animation is passed, the animation used to show the window will be reused.

## Remove
     app.removeWindow(_WINDOW_NAME_);

>Removing (deleting) a window triggers the destroy method of ALL views embedded in the window.