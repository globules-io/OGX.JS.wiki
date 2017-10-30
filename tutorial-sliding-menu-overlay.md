# Sliding Menu Tutorial (wip)

>A lot of apps use a main/central menu and it is very easy to create one with OGX.JS. A menu after all is a window with a certain size, that holds a certain component that displays our menu choices. 

>Well we already have windows in OGX.JS so let's reuse that to create our menu. But first, let's consider the following stage:

     <div id="top_bar"><span id="menu_button"></span></div>
     <div id="view"></div>

>That we would have created by doing

     app.addStage('stage1', 'Stage1', {scopes:['public'], html:'<div id="top_bar"><span id="menu_button"></span></div><div id="view"></div>'};

>Very simple stage with a top bar, a button in it and a view under it that takes the rest of the space. Now we want to slide a window into the view on tap of the _#menu_button_ element. Let's use the _ux_ method.

     OGX.prototype.Stage1 = function(){
         'use strict';
          var that = this;
         
          this.constructor = function(){
               this.ux(true);	
          };

          this.ux = function(__bool){
               if(__bool){
                   that.el.on('click', '#menu_button', function(){
                        if(app.windowExist('menuWindow')){
                             app.removeWindow('menuWindow');
                        }
                        app.addWindow('menuWindow', 'Menu', {style:OGX.MobileWindow.STYLE_NONE, width:'40%'}, OGX.MobileWindow.ANIM_LEFT);
                   });
               }else{
                   that.el.off('click', '#menu_button');
               }
          };         
      };

>Now we need to take care of the _Menu_ view that will help use display our choices. Let's create this view:

    OGX.Views.prototype.Menu = function(){
	  use strict';
	  var that = this;	
          var list;
	
	  this.constructor = function(){          
	       this.observe(false);	  
               let config = {container:'#menu_list', data:[
                    {label:'Section A', scopes:['public']},
                    {label:'Section B', scopes:['public'], items:[
                         {label:'Section B1', scopes:['public']}       
                    ]},
                    {label:'Section C', scopes:['public']}
               ]};
               list = OGX.StackedTree(config);
	  };            

	  this.destroy = function(){
	       list.destroy();
	  };	
      };	

      OGX.Views.Menu = {scopes:['public']};

>Here we created the _Menu_ view that will be held inside the _MenuWindow_ window. 






