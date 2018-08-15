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
     
> where _SELECTOR_ is the HTML element where a view has been created



