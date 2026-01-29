## Stack

> From any `Uxi`, or object that extends the `Overlay` class

config_default = {
        anim: OGX.Overlay.FADE,
        display:{css:'', html:' '},       
        index:false,
        close_on_click:false
    };

## Adding
    
    const conf = {
        anim: _ANIMATION_, 
        display: _DISPLAY_OBJ_,
        close_on_click: true|false
    };

    this.addOverlay(conf);

## Display

> Add a custom display

     const conf = {       
        display: {css: 'my_css', html:'<span>some text</span>'},
        close_on_click: false
    };

    this.addOverlay(conf);   

## Removing

     this.removeOverlay(_ANIMATION_, _CALL_BACK_);

> Removing a popup without passing an animation will use the animation used when the popup was created. Passing an animation overrides it.
