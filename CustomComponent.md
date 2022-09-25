> Here is the component skeleton to use to benefit from the framework architecture.

>`MyComponent` is used to define your custom component but it could be anything, just make sure you do not use one of the keywords already declared within the framework (Carousel, View, etc...).

     require('MyComponent', 'Uxi', 'Touch');
     OGX.MyComponent = function(__config){
          construct(this, 'MyComponent');
          'use strict';  

           //here you can override all the method from Uxi such as enable, disable, contruct...    
           this.construct = function(){};  
           this.enable = function(){};
           this.disable = function(){}; 
           this.destroy = function(){};         
           ...           
     };


 