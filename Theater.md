> In OGX.JS, the _Theater_ is the  object that manages stages (or virtual apps). If your app has only one _stage_, there is no need to use the _Theater_. 

>If you have multiple stages and want to display through an interface a list of stage, where the end user can select and open another _stage_ (virtual app), you should use the _Theater_. 

> See it as the home screen of your phone OS, but the icons represent stages (virtual apps) and not apps per se.

> **This component is still Alpha**

## Instantiate

     let config = {core:app};
     let theater = new OGX.Theater(config);

### Options

     let config = {
          core:_APP_INSTANCE_, //Required, your instance of OGX.App
          anim:_CONSTANT_, //Optional, the default animation used for _hide_ and _show_ methods
     };

## Methods

     OGX.Theater.show(_ANIM_); //Show the theater, _ANIM_ is optional
     OGX.Theater.hide(_ANIM_); //Hide the theater, _ANIM_ is optional    

## Constants

     OGX.Theater.ANIM_ZOOM
     OGX.Theater.ANIM_SWAP
     OGX.Theater.ANIM_FLIP