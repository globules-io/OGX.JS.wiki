> OGX.JS works with a JSON configuration file _app.json_ that is located in the www folder of your project. This file is used to define the Routing system, Stages, Views, Controllers but also default configuration for Windows and Popups, and Templates, sounds, images, fonts and _json_ to be preloaded.

> Out of fonts, images, json and sounds, only json and sounds are retrieve-able through the core (or you app). Images and fonts are preload to be put in the cache, so templates with images and fonts render directly properly. Check out [[this page|Core]] to know more about using sounds or json.

> Its default structure is as follow:

     {
          "routing":{},
          "stages":{},
          "views":{
               "delay":30
          },
          "popups":{
               "width":300,
               "height":400,
               "anim":"OGX.Popup.ANIM_FADE",
               "overlay":true,
               "listen_overlay":false
           },
           "windows":{
                "style":"OGX.Window.STYLE_BACK",
                "width":"100%",
                "icons":["/img/logo.svg"],
                "fade":false,
                "scroll":false
            }, 
            "overlays":{
                 "delay":30
            },
            "templates":{
                 "path":"/html/templates",
                 "files":{}
            },
            "preload":{
                 "images":{
                      "path":"/img/",
                      "files":[]
                 },
                 "sounds":{
                      "path":"/snd/",
                      "files":[]
                 },
                 "fonts":{
                      "path":"/fonts/",
                      "files":[]
                 },
                 "json":{
                      "path":"/json/",
                      "files":[]
                 }
            },
            "scope":["public"] 
     }

> You can also list the files inside the www/img folder as a JSON array if you are using the CLI by doing

     ogx images

