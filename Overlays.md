# Overlays

>Overlays are parts of the core. For the following documentation consider _app_ being an instance of [[MobileCore|MobileCore]]

## Adding

     app.addOverlay(
          _CLOSE_ON_CLICK_, //Bool, if the overlay hides itself on click/tap
          _ANIMATION_, //The animation to use to show/hide the overlay, 
          _DELAY_, //The timeout/delay defore the animation starts
     );

> Example - Adding an overlay with a fade and expecting it to disappears if the user taps on it
     
     app.addOverlay(true, OGX.MobileCore.POPUP_FADE);

>Example - Adding an overlay with no animation and ignore if the user taps on it
     
     app.addOverlay(false, OGX.MobileCore.POPUP_NOANIM);

> Special note on the _delay_ parameter: if you animate other elements on top of a fading overlay (such as a popup, a menu), depending on the platform (Android or iOS), you might need to adjust the delay so the animation starts a bit after another animation. iOS is very sensitive to this. The value defaults to 350 (ms).


## Removing
     app.removeOverlay(_ANIMATION_);

> Removing a popup without passing an animation will use the animation used when the popup was created. Passing an animation overrides it.
