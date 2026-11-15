> In `OGX.JS`, the **Theater** is the  object that manages stages (or virtual apps). If your app has only one [stage](https://github.com/globules-io/OGX.JS/wiki/Stage), there is no need to use the Theater. 

>If you have multiple stages and want to display through an interface a list of stage, where the end user can select and open another stage (virtual app), you should use the Theater. 

> See it as the home screen of your phone OS, but the icons represent stages (virtual apps) and not apps per se.
   

## Methods

     app.theater.show(); //Show the theater
     app.theater.hide(); //Hide the theater

## Constants

     OGX.Theater.SHOW  //TheaterShow, triggered when the theater is shown
     OGX.Theater.HIDE  //TheaterHide, triggered when the theater is hidden
     OGX.Theater.ZOOM  //TheaterZoom

> Stage transitions use `OGX.Stage.SWAP` (`swap`) and `OGX.Stage.FLIP` (`flip`). Those constants are not on `OGX.Theater`. `show` and `hide` take no animation argument.