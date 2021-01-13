## Preload

> OGX.JS provides a mechanism to preload and store sounds. Add references to the sounds to be preload in the _app.json_ configuration such as

     {...,
          preload:{              
               "/snd":["click.mp3", "msg.mp3"]
               
          }, ...
     }

> Note that you can have as many paths as you want to preload sounds. The engine will automatically cache `mp3`, `wav` and `ogg` files.

## Get
     
> To make sure the sounds are preloaded before using them, listen for the READY event, such as

     $(document).on(OGX.App.READY, function(){
          //everything has been preloaded, you can play a sound

           OGX.Audio.play('click');           

     });

> All sounds are played via the [Audio](https://github.com/globules-io/OGX.JS/wiki/Audio) class using Howler.js