> _Color_ is an helper object to deal with colors. It doesn't need to be instantiated, it is built as a static class.

## Methods

     let rgb = OGX.Color.hexToRgb(__hex); //Converts HEX to RGB
     let hex = OGX.Color.rgbToHex(__r, __g, __b); //Converts RGB to HEX
     let hsl = OGX.Color.rgbToHsl(__rgb); //Converts RBG to HSL
     let rgb = OGX.Color.hslToRgb(__h, __s, __l); //Converts HSL to RGB

### rgbToHsl

> Converts RGB to HSL. Expect either an array of RGB values, an object of format {r:0, g:0, b0}, or any string with 3 separated values

     OGX.Color.rgbToHsl([10,20,30]);
     OGX.Color.rgbToHsl({r:10, g:20, b:30});
     OGX.Color.rgbToHsl('10, 20, 30');
     OGX.Color.rgbToHsl('rgb(10, 20, 30)');

### hslToRgb

> Convert HSL to RGB. Expect either an array of RGB values, an object of format {r:0, g:0, b0}, or any string with 3 separated values

    OGX.Color.hslToRgb([0.1,0.2,0.3]);
    OGX.Color.hslToRgb({h:0.1, s:0.2, l:0.3});
    OGX.Color.hslToRgb('0.1, 0.2, 0.3');
    OGX.Color.hslToRgb('hsl(0.1, 0.2, 0.3)');


