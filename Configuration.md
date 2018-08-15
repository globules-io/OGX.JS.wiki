> OGX.JS works with a JSON configuration file _app.json_ that is located in the www folder of your project. This file is used to define the Routing system, Stages, Views, Controllers but also default configuration for Windows and Popups, and Templates, sounds and images to be preloaded.

> Its default structure is as follow:
`{
    "routing":{
        "Stage1/Dummy":{
            "views":{
                "#view":{"name":"Dummy", "html":"<span class='button btdata'>Dummy</span>", "observe":false}
            }
        },
        "Stage1/Dummy/([0-9]+)":{
            "views":{
                "#view":{"name":"Dummy", "html":"<span class='button btdata'>Dummy</span><span class='button btpop'>Popup</span>", "observe":false}
            },
            "properties":["id"]
        },
        "Stage1/Controllers":{            
            "controllers":{
                "TestController":{
                    "views":{
                        "#viewA":{"name":"Dummy", "html":"<span>View A</span>", "observe":false, "data":456},
                        "#viewB":{"name":"Dummy", "html":"<span>View B</span>", "observe":false}
                    }, 
                    "data":{},
                    "html":{"#view":"<div id='viewA'></div><div id='viewB'></div>"}
                }               
            }
        }  
    },
    "stages":{
        "Stage1":{"template":"Stage1", "observe":false, "use":true, "home":"Stage1/Dummy"},
        "Stage2":{"html":"<div id='menu'></div>", "observe":false, "use":false, "home":"Stage2/Dummy"}
    },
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
        "icons":["img/logo.svg"],
        "fade":false,
        "scroll":false
    },
    "overlays":{
        "delay":30
    },
    "templates":{
        "path":"/ogx/dev/html/templates/",
        "files":{
            "Stage1":"template.Stage1.html"
        }
    }, 
    "preload":{
        "images":{
            "path":"/ogx/dev/img/",
            "files":["shirt.png", "shirt2.png", "loading.svg"]
        },
        "sounds":{
            "path":"/ogx/dev/snd/",
            "files":{
                "click":"click.mp3",
                "checkin":"coin.mp3",
                "cash":"coin2.mp3",
                "error":"error.mp3",
                "msg":"msg.mp3"
            }
        }
    },    
    "scope":["public"]    
}`