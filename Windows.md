>In _OGX.JS_, windows are draggable sliding panels. If you wish to create a window like you would see in an operating system environment, you should use a [[popup|Popups]].

>Windows are parts of the core, can have static or relative sizes, a main icon, a toolbar with icons, a title, a head bar and a view.

>For the following documentation consider _app_ being an instance of [[OGX.Core|Core]]

## Instantiate 
     let config = {  
        name:_UNIQUE_STRING_, //Required, name of window
        width: _WIDTH_% | _WIDTH_px, //Required
        scroll: true|false, //Optional, defaults to false,       
        blur: true|false, //Optional, defaults to true, if the Window handles views blur/focus
        overlay: true|false, //Optional, if the window has an INNER overlay at start, defaults to false
        html: _STRING_, //Optional, HTML string to append to the view of the window
        template: _STRING_, //Optional, HTML template to append to the view of the window
        view:_OBJECT_, //Optional, the view object to be instanced in the default container of the window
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
        name:'myWindow',
        style: OGX.Window.STYLE_NONE,
        width: '50%'       
     };  
     let win = app.addWindow(config);

>Example - create a window of 300px width with a scrollable body and a 'BACK' head style and show it right away animating it (slide) coming FROM the LEFT

    let config = {
        name:'myWindow',
        style: OGX.Window.STYLE_BACK,
        width: '300px',
        anim: OGX.Window.ANIM_LEFT,
        scroll:true     
    };
    let win = app.addWindow(config);

### Scrolling
>If the _scroll_ property is set to true, a [[OGX.Scroller|Scroller]] is automatically created in the window, taking the full height of the window. If this case, when using _this.render(_HTML_)_, the content will be rendered inside the scroller.

>Tip: When using _scroll_ on iOS with a view that has _touchstart_ on elements, it is recommended to set the _touchstart_ listener at the window element instead of the view element, such as, from inside the view

     let win = app.getWindow(this);
     win.el.on('touchstart', '.button', function(__event){...});

> Otherwise, the iOS touch scroll might take over and render the element untouchable.

## Get/Set

> Get the OGX.Window instance by passing its name

    let win = app.getWindow(_WINDOW_NAME); //Get the OGX.Window instance by passing its name   

> Get an array of names of all existing windows (for the stage in use). You can pass a string or a regular expression to only search for specific names.

    let names = app.getWindows(_SEARCH_); //Search is optional

> Get the OGX.Window instance by passing an instance of a view running in that window. 

    let win = app.getWindow(_VIEW_OBJECT_);

> To get the OGX.Window instance of a window in another stage, you have to switch stages first 

    app.useStage('Stage2');
    let win = app.getWindow(_WINDOW_NAME_|_VIEW_OBJECT_);

> Get the [[OGX.View|views]] instance embedded in a window

    let view = app.getWindowView(_WINDOW_NAME_, _SELECTOR_);

> If no selector is passed, the default view will be used. Remember that you can have a view that holds for instance 4 HTML elements which are themselves views.

> To add a view to a window

    app.addToWindow(_WINDOW_NAME, _VIEW_OBJ_);      
    

> To remove a view from a window

    app.removeFromWindow(
        _WINDOW_NAME, //String, name of the window
        _SELECTOR _//String, the selector of the container where the view was append to
     );

> Check if a window exists

    app.windowExists(_WINDOW_NAME_);

> Check if a window is open

    app.windowOpen(_WINDOW_NAME_);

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

## Drag

> You also can enable or disable dragging of the window on the fly by doing

    let win = app.getWindow('MyWindow');
    win.enableDrag();
    win.disableDrag();

## Open
     //Create and open
     let win = app.addWindow(_CONFIG_);
     
     //Open existing window
     app.showWindow(_WINDOW_NAME_, 
          {               
               anim:_ANIMATION_, //Optional, string or constant
               cb:_CALLBACK_, //Optional, function to be called once the window is fully shown
               params:_CALLBACK_PARAMS_, //Optional, params to apply to the callback
          }
     );



## Close

     app.hideWindow(_WINDOW_NAME_, 
          {              
               anim:_ANIMATION_, //Optional, string or constant
               cb:_CALLBACK_, //Optional, function to be called once the window is fully shown
               params:_CALLBACK_PARAMS_, //Optional, params to apply to the callback
          }
     );

> The callback is optional and expect a function to be called once the window is fully hidden. If no animation is passed, the animation used to show the window will be reused.

> You can also hide a _window_ directly from a _view_ within than _window_ by doing

     app.hideWindow(this);

## Remove

     app.removeWindow(_WINDOW_NAME_);
     app.removeWindows(_ARRAY_OF_WINDOW_NAME_);

>Removing (deleting) a window triggers the destroy method of ALL views embedded in the window.

>You can also remove all windows form a stage

     app.removeAllWindows();

>And also remove all windows but some

     app.removeAllWindows(['myWindow']);

## Swap

     app.swapWindows(_WINDOW_A_, _WINDOW_B_);

>Swaps the z-index between two windows.

## Overlay

> You can also add an INNER overlay, for instance, if you need to display a loading effect.

     let win = app.getWindow('MyWindow');
     win.addOverlay(_FADE_BOOLEAN_); //Defaults to true

>Adds an overlay over the view of the window. Optional Boolean parameter to fade the overlay or not.

     win.removeOverlay();

>Removes the overlay
