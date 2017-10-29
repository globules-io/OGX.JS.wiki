# MobileScrollContainer

>OGX.MobileScrollContainer is basically a scrollpane with a slider/button that works both on iOS and Android webviews. Its exotic name comes from the fact that this framework was at some point only a few sparse components sometimes fighting to take over one another. Along the development, OGX.Scroller which wasn't as good as OGX.MobileScrollContainer lost the war and OGX.MobileScrollContainer stuck. The name was never changed and since many components rely on it, it was decided to keep its name as is. So it is what it is, at least for now.

## Instantiate
     
     let config = {
          container:_SELECTOR_,
          natural_scroll:true|false
     };
     let scroller = new OGX.MobileScrollContainer(config);
