> In _OGX.JS_, controllers are objects that are used to handle the interactions between views. If you app becomes too big to have the Stage act as the only controller, you can use additional controllers.

> In the same fashion than views, controllers must respect a certain format, such as

     OGX.Controllers.NAME_OF_YOUR_CONTROLLER = function(){
         'use strict';
          OGX.BaseController.call(this);
           
          this.constructor = function(){
          };
     };

> A Controller, by the time its constructor is called, can access the views it is controlling by calling the _this.views_, such as

          this.constructor = function(){
               let view = this.views('_SELECTOR_');
          };
     
> where _SELECTOR_ is the HTML element where a view has been created. To put things into perspective here, please consider the following app.json configuration:

     ...,
     "routing":{
          "Stage1/MyControllerTest":{            
                "controllers":{
                     "MyController":{
                          "views":{
                               "#viewA":{"name":"MyView", "html":"<span>View A</span>", "observe":false, "data":456},
                               "#viewB":{"name":"MyView", "html":"<span>View B</span>", "observe":false, "data":123}
                           }, 
                           "data":{},
                           "html":{"#view":"<div id='viewA'></div><div id='viewB'></div>"}
                      }               
                }
            }
     },
     "stages":{
          "Stage1":{"html":"<div id='menu'></div><div id='view'></div>", "observe":false, "use":true, "home":"Stage1/MyControllerTest"}
     },
     ...

> Where the called route equals to "Stage1/MyControllerTest" (at start - default route for the stage in use), a controller of class MyController is created. Since the _html_ property is declared for that controller, the stage's HTML markup will be updated.

      "html":{"#view":"<div id='viewA'></div><div id='viewB'></div>"}

> In other words, the HTML element _#view_ will get 2 DIV's appended to it. Then 2 views using the _MyView_ class will get instanced, one over _#viewA_ and one over _#viewB_

