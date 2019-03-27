> In OGX.JS, the _theater_ is the  object that manages stages. If your app has only one _stage_, there is no need to use the _theater_. 

>If you have multiple stages and want to display an interface, where the end user can select and open another _stage_ (virtual app), you should use the _theater_

## Instantiate

     let config = {core:app};
     let theater = new OGX.Theater(config);

## Methods

     OGX.Theater.show(); //Show the theater
     OGX.Theater.hide(); //Hide the theater    