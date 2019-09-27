## Preload

> OGX.JS provides a mechanism to preload and store sounds. Add references to the sounds to be preload in the _app.json_ configuration such as

     {...,
          preload:{
               sounds:{
                    path:"/snd",
                    files:["click.mp3", "msg.mp3"]
               }
          }, ...
     }

## Get
     
> To make sure the sounds are preloaded before using them, listen for the READY event, such as

     $(document).on(OGX.App.READY, function(){
          //everything has been preloaded, you can play a sound

          app.getSound('click.mp3').play();
          //or
          OGX.Audio.playSound('click.mp3');

     });

> Note that browser and webviews do not allow sounds to be play before any user interaction.