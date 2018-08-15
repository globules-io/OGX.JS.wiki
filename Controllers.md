> In _OGX.JS_, controllers are objects that are used to handle the interactions between views. If you app becomes too big to have the Stage act as the only controller, you can use additional controllers.

> In the same fashion than views, controllers must respect a certain format, such as

     OGX.Controllers.NAME_OF_YOUR_CONTROLLER = function(){
         'use strict';
          OGX.BaseController.call(this);
           
          this.constructor = function(){
          };
     };

> A Controller, by the time its constructor is called, can access the views it is controlling by calling the _this.views_ method, such as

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

> Where the called route equals to "Stage1/MyControllerTest" (at start - default route for the stage in use in this case), a controller of class MyController is created. Since the _html_ property is declared for that controller, the stage's HTML markup will be updated.

      "html":{"#view":"<div id='viewA'></div><div id='viewB'></div>"}

> In other words, the HTML element _#view_ of the stage will get 2 DIV's appended to it (_#viewA_ and _#viewB_). Then 2 views using the _MyView_ class will get instanced, one over _#viewA_ and one over _#viewB_, as defined by

      "views":{
            "#viewA":{"name":"MyView", "html":"<span>View A</span>", "observe":false, "data":456},
            "#viewB":{"name":"MyView", "html":"<span>View B</span>", "observe":false, "data":123}
       }, 

> At this point, you can, from the Controller, interact with both views which are both instances of the same class MyView, such as

      this.views('#viewA').someMethod();
      let somevar = this.views('#viewB').someOtherMethod();

> And you can (and should) also listen to view events occurring on those views by using the _ux_ method of the controller, such as

      this.ux = function(__bool){
           if(__bool){
                 this.view('#viewA').el.on(OGX.Views.MyView.SOME_EVENT, function(event, data){
                 });
           }else{
                this.view('#viewA').el.off(OGX.Views.MyView.SOME_EVENT);
           }
      };

> Note that it is important to use the built-in method _ux_ across the whole framework (also found in the Stage, View, Window classes) for better memory management.


