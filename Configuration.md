> OGX.JS works with a JSON configuration file _app.json_ that is located in the www folder of your project. This file is used to define the Routing system, Stages, Views, Controllers but also default configuration for Windows and Popups, and Templates, sounds and images to be preloaded.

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
                 }
            },
            "scope":["public"] 
     }