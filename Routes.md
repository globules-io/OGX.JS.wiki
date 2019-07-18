> _OGX.JS_ provides a routing system that is also linked to the browser history. In _OGX.JS_, a route defines a set of [[OML|OML]] nodes to be instanced into a stage.

> Routes have similarities with back-end routes using Mod Rewrite, that you might be familiar with if you use Apache or IIS. They use regular expression to direct the request to the proper node.

### Format

> The format for a route is the following

     {"stage/url":[OML Node]}

### Static Route

> Let's write a very simple route without worrying about the OML part for now

     {"stage1/home":[OML Node]}

> This route will redirect the end user to the _home_ node of the application. You can of course have depth in your url, such as

     {"stage1/home/promo":[OML Node]}

### Dynamic Route  

> You can also generate data from a route, using a dynamic route and and OML node. If the following example, the possible elements of node receive "id":[capture id]
 
     {"stage1/users/([0-9]+)/profile":{
          "properties:Route":["id"],
           ...
     }

### Navigation

> Navigating is done by calling

     app.goto(route);

> A practical example

     app.goto("stage1/users/123456/profile", {additional:'data'});



     





# OBSOLETE BELOW - REWRITE IN PROGRESS - V1.0
## Simple static application with one main view

> Let's pretend we want to build a very simple app that has 2 screens and each screen will take the entire screen. We first display one view and on click on a button in that view, we display the 2nd screen/view. Our very basic app stack would look like this

![OGX.JS simple stage](https://drive.google.com/uc?id=11SrzdL8BuepARTJGba_oCl7PdDHwQ7fL)

For something as simple as this, adding a routing would actually be more lines of code than not using it at all. In this case you would simply load a view into an HTML element of the stage (from the Stage itself), in our case, the element _#view_ and from the view itself, handle the click and the loading on the other view in place, such as

     //add view View1 into #view element
     app.addToStage({container:'#view', name:'View1', html:'<div id="view1"></div>});	

> Then from the View1 itself, replace View1 by View2

     $('#my_button').on('click', function(){
          app.addToStage({container:'#view', name:'View2', html:'<div id="view2"></div>});
          //....	

> In this case, we bypass the routing by coding in directly into the view what screen/view we load where and it is perfectly fine. This also means using this method, you are more likely, from this view, to display a loading animation, load and display HTML and data without using any external mechanism.

## Simple dynamic view

> Now let's pretend that our 2nd view is a "dynamic view", meaning that the information that will be displayed in it is influenced by an action. Let's keep the same example, but this time, we're going to use a template to display the 2nd screen, still without using the routing system

     //add view People into #view element
     app.addToStage({container:'#view', name:'People', html:'<div id="list"></div>});	

> Then from the People view itself, replace People by Profile using a template

     $('#my_button').on('click', function(){
          //load a template (or hardcode it here)
          let template = OGX.Templater.getTemplate('user');
          //here we can imagine that the click happened on an element of a list, holding data, such as a list of items
          //hardcoded for this example but here you would fetch the data and get that response
          let data = {id:'13245', name:'Tom', age:12};
          let html = OGX.Templater.templatize(data, template);
          //replace the view with our dynamic data
          app.addToStage({container:'#view', name:Profile', html:html, data:data});

> Now we could achieve the same result using the routing system. 

## Routes

>Let's define our routes first for the whole app. We need 2 routes, one to display the user list and one to display a user profile.

     let routing = {
          "stage1/people":{
               "views":{
                     "#view":{name:"People", html:"<div id="list"></div>"},
                }      
          },
          "stage1/people/([0-9]+)":{
                "views":{
                     "#view":{"name":"Profile"},
                },
                "properties":["id"]  
          }
     };

> Our first route _stage1/people_ will be used to display our user list into the element #view and our 2nd route to display the view _Profile_.

> The routing must respect the following format:

     _STAGE_/_ROUTE_

> Where _STAGE_ is the target stage, route is the virtual url (regex), to be used to display a view onto a stage such as

     app.goto('_STAGE_/_ROUTE_', _ADD_TO_HISTORY_BOOLEAN_, _CUSTOM_DATA_);

> in our case 

     app.goto('stage1/people');

> Which basically pushes to history 'index.html#stage1/people'. At this point the app will check in the routes for a matching route and handle that route, will find the matching 'stage1/people'

      "stage1/people":{
               "views":{
                     "#view":{"name":"People", "html":"<div id='list'></div>"},
                }      
         }

> and will instantiate the view People (_view.People.js_) into the #view element of _stage1_. This route replaced this line of code

     app.addToStage({container:'#view', name:'People', html:'<div id="list"></div>});

> Well that didn't save too many lines of code... for now. 

> Let's pretend that from the _People_ view, we fetch from a server a list of users that we then display in this view. On click of a user (id:123456), we display the _Profile_ view for that user.

     app.goto('stage1/People/12345');

> Which is going to find the route

     "stage1/people/([0-9]+)":{
                "views":{
                     "#view":{"name":"Profile"},
                },
                "properties":["id"]   
          }

> and capture the id using the regular expression and maps the 1st group ([0-9]+) to the 1st variable in the vars array ('id') into an object ({id:12345});

> Since no template is used for this view, the view is instanced without any markup. It's up to the view to display a loading animation, load/fetch data and render its HTML markup into its own HTML element ('#list'). It is perfectly fine to opt for this method as it keeps things very simple and readable as each and every view is OOP and independent, for smaller projects.

> Note, we could also have used

    app.goto('stage1/people', true, {id:12345});

> In this case, the data object would be passed in the constructor of the view instead. It's up to you to use what you prefer at this point.

> You can also pass a reference to a globally declared variable, in this case we pass an entire user object

   app.goto('stage1/people', true, '@user');


## Controllers

> Now let's change things a bit and pretend that the user profile is so small that it doesn't require its own full screen view and that both the list and the profile could displayed in the same screen.

![OGX.JS adv stage](https://drive.google.com/uc?id=1gfLlKAwjQmMJi0eSYgbzPlGmYql16MZn)

> For that we will need to change our Stage markup to have 2 elements where we can instantiate views. If our Stage markup is never going to change, we can just pass it when we instantiate the stage.

      app.addStage('stage1', 'Stage', {scope:['public'], routing:routing, observe:false, html:'<div id="viewA"></div><div id="viewB"></div>'});  

> If we ever wanted our stage to have dynamic markup, then we would instead pass the markup in the routing such as

      "stage1/people":{
                "views":{
                     "#viewA":{"name":"People"},
                     "#viewB":{"name":"Profile"},
                },
                "stage":{
                     "html":"<div id='viewA'></div><div id='viewB'></div>"
                } 
          }

> If we ever wanted instead to use templates for the stage too, then we would do

         "stage1/people":{
               "views":{
                     "#viewA":{"name":"People"},
                     "#viewB":{"name":"Profile"},
                },
                "stage":{
                     "template":"DualView"
                } 
          }

> Now we have 2 views that are both instantiated on _stage1_. Again, we can keep things really simple and pretend that one of the 2 views will be the main controller for the duo.

> For instance, we could say that we won't use a waypoint and our _People_ view will take care of loading the data and render the profile when we select a user in the list. If the app never changes, there is no reason to complicate things and we could keep it that way. But we might change our mind on how we want to architect this app and change our layout.

> If we do decide that later on we would like to change our layout without rewriting the part where we load and render our data, we should put that mechanism in a separate object. And we should as well put there the mechanism that orchestrate both views. So we are going to use a controller.

> If you are using the CLI, you can create a controller skeleton by doing
     
     ogx create controller People

> If you are not, you can create the controller by hand

     OGX.Controllers.People = function(){
         'use strict';
         OGX.BaseController.call(this);
         this.constructor = function(){
    
         };
    
         this.ux = function(){
    
         };
    
         this.destroy = function(){
    
         };
    
     };

> which resemble a lot of the view object. We are going to use this to capture events between view.

> Now let's put our data loading mechanism in the controller, set the data to the list view when it's ready

     OGX.Controllers.People = function(){
         'use strict';
         OGX.BaseController.call(this);

         this.constructor = function(){
              api.call('getUsers', {}, onUsers);
         };

         /* ... */

         function onUsers(__response){
              if(__response.success){
                     app.getView('#viewA').setData(__response.users);
              }
         }   
     };

> Now we would want to listen to the user interaction and display the profile of a user when he clicks one in the list. Let's now consider the People view

     OGX.Views.People = function(){
          'use strict'; 
           OGX.BaseView.call(this);
           var list;
    
          this.constructor = function(){	
               this.observe(false); 
               this.showLoading(true, {width:80, height:50});        
               list = new OGX.MobileList({container:'#list', key:'id', template:OGX.Templater.getTemplate('User')}); 
          };     
    
          this.destroy = function(){
             list.destroy();
          };

          this.setData = function(__array){
              this.showLoading(false);
              list.getList().val(__array);
          };
     };

> Pretty simple view, we instantiate a scrolling dynamic list and added a setData method to pass the users array to the list.

> Now we can listen to the user interaction on the list and display the profile in the second view. Let's modify the controller.

      OGX.Controllers.People = function(){
         'use strict';
         OGX.BaseController.call(this);
         this.constructor = function(){
              api.call('getUsers', {}, onUsers);
              this.ux(true);
         };

         this.ux = function(__bool){
              if(__bool){
                   $('#viewA').on(OGX.DynamicList.SELECT, function(__event, __data){
                        api.call('getUser', {id:__data.id}, onUser);
                   };
              }else{
                   $('#viewA').off(OGX.DynamicList.SELECT);
              }
         };

         function onUsers(__response){
              if(__response.success){
                     app.getView('#viewA').setData(__response.users);
              }
         } 

         function onUser(__response){
               if(__response.success){
                    app.getView('#viewB').setData(__response.user);
                     
              }
         }  
     };

> We've used the _ux_ method of the controller to listen to the user interaction on the list, called our API to get the use data and passed it to the seconds view _#viewB_ where it would load the user template and templatize the data it receives and renders the HTML into itself.


  