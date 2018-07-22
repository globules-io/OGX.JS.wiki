> _OGX.JS_ provides a routing system that is also linked to the browser history.

> In _OGX.JS_, a route defines a set a views to be instanced into some elements of a stage and a controller to manage the set of views. But you don't have to use the routing system, it's up to you. In the case of a very simple application, you might not need routing at all.

> If you do decide to use the routing system, you must add it to you app.config in the root of your project

     {"routing":{ ...

> Let's explore the different cases where using the routing would save us time or not.

## Simple static application with one main view

> Let's pretend we want to build a very simple app that has 2 screens and each screen will take the entire screen. We first display one view and on click on a button in that view, we display the 2nd screen/view. Our very basic app stack would look like this

![OGX.JS simple stage](https://drive.google.com/uc?id=11SrzdL8BuepARTJGba_oCl7PdDHwQ7fL)

For something as simple as this, adding a routing would actually be more lines of code than not using it at all. In this case you would simply load a view into an HTML element of the stage (from the Stage itself), in our case, the element _#view_ and from the view itself, handle the click and the loading on the other view in place, such as

     //add view View1 into #view element
     app.addToStage('#view', 'View1', {html:'<div id="view1"></div>});	

> Then from the View1 itself, replace View1 by View2

     $('#my_button').on('click', function(){
          app.addToStage('#view', 'View2', {html:'<div id="view2"></div>});
          //....	

> In this case, we bypass the routing by coding in directly into the view what screen/view we load where and it is perfectly fine. This also means using this method, you are more likely, from this view, to display a loading animation, load and display HTML and data without using any external mechanism.

## Simple dynamic view

> Now let's pretend that our 2nd view is a "dynamic view", meaning that the information that will be displayed in it is influenced by an action. Let's keep the same example, but this time, we're going to use a template to display the 2nd screen, still without using the routing system

     //add view People into #view element
     app.addToStage('#view', 'People', {html:'<div id="list"></div>});	

> Then from the People view itself, replace People by Profile using a template

     $('#my_button').on('click', function(){
          //load a template (or hardcode it here)
          let template = OGX.Templater.getTemplate('user');
          //here we can imagine that the click happened on an element of a list, holding data, such as a list of items
          //hardcoded for this example but here you would fetch the data and get that response
          let data = {id:'13245', name:'Tom', age:12};
          let html = OGX.Templater.templatize(data, template);
          //replace the view with our dynamic data
          app.addToStage('#view', 'Profile', {html:html, data:data});

> Now we could achieve the same result using the routing system. 

## Routes

>Let's define our routes first for the whole app. We need 2 routes, one to display the user list and one to display a user profile.

     let routing = {
          'stage1/people':{
               'views':{
                     '#view':{name:'People', html:'<div id="list"></div>'},
                }      
          },
          'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{name:'Profile', vars:['id']},
                }   
          }
     };

> Our first route _stage1/people_ will be used to display our user list into the element #view and our 2nd route to display the view _Profile_.

> The routing must respect the following format:

     _STAGE_/_ROUTE_

> Where _STAGE_ is the target stage, route is the virtual url (regex), to be used to display a view onto a stage such as

     app.goto('stage1/people');

> Which basically pushes to history 'index.html#stage1/people'. At this point the app will check in the routes for a matching route and handle that route, will find the matching 'stage1/people'

      'stage1/people':{
               'views':{
                     '#view':{name:'People', html:'<div id="list"></div>'},
                }      
         }

> and will instantiate the view People (_view.People.js_) into the #view element of _stage1_. This route replaced this line of code

     app.addToStage('#view', 'People', {html:'<div id="list"></div>});

> Well that didn't save too many lines of code... for now. 

> Let's pretend that from the _People_ view, we fetch from a server a list of users that we then display in this view. On click of a user (id:123456), we display the _Profile_ view for that user.

     app.goto('stage1/People/12345');

> Which is going to find the route

     'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{name:'Profile', vars:['id']},
                }   
          }

> and capture the id using the regular expression and maps the 1st group ([0-9]+) to the 1st variable in the vars array ('id') into an object ({id:12345});

> Since no template is used for this view, the view is instanced without any markup. It's up to the view to display a loading animation, load/fetch data and render its HTML markup into its own HTML element ('#list'). It is perfectly fine to opt for this method as it keeps things very simple and readable as each and every view is OOP and independent, for smaller projects.

> Now let's pretend that we have so many views and templates that can render the same set of data in a different way, we wouldn't want to duplicate all the loading and rendering mechanism for every view. So, for this purpose, we can use a waypoint.

## Waypoints : removed in favor of controller - to do - rewrite this

> A waypoint is a door the request passes through before reaching the state where views are instantiated. It will be used to load the data, and merge the data and the desired template so the view can be instanced with the proper HTML markup right away. For this we need to modify our 2nd route to add a waypoint that we will also name _People_ and we also will use a _Profile_ HTML template, as having hard coded html templates in the routing is not the best for complex markups.

      'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{name:'Profile', vars:['id'], template:'Profile', waypoint:'People'},
                }   
          }

> If you are using the CLI, you can create an empty waypoint and a template file by doing 

      ogx create waypoint People
      ogx create template Profile

> If you are not, here is the skeleton for a waypoint

     OGX.Waypoint.prototype.People = function(){
          'use strict';
          let waypoint = this;
   
          this.constructor = function(__object, __template){  
               //__object the captured object, such as {id:12345}      
          };
     };

> The template template.Profile.html is a totally empty file, if you are not using the CLI, just create it by hand inthe www/html folder.

> Consider the following HTML template for a User Profile. If you want to learn about templating, please check out [[OGX.Templater|Templater]].

     <div class="profile">
          <span class="name">$name</span>
          <span class="name">$age</span>
     </div>

> Now we're going to use our waypoint to load some data and replace the values in the template with our data. Let's modify our waypoint

      OGX.Waypoint.prototype.People = function(){
          'use strict';
          let waypoint = this;
   
          this.constructor = function(__object, __template){ 
               //Here we fetch our data, if you are using our API services you would do something like
               api.call('getUser', __object, onUserData, __template);  
            
          };

          function onUserData(__response, __template){
              if(response.success){
                     let html = OGX.templater.templatize(__response.user, __template);
                     app.routed(waypoint, html, __response.user);
              }
         }
     };

> Our waypoint has called our API and its _onUserData_ function received the data. We then, within that function, templatize the object and tell the app that we are done routing this request and we pass it both the HTML markup and optionally some data.

> A side note on why the data is optional here. If we render the profile and have no controls in this view to change any of the associated data, such as name or age, then we wouldn't really need to pass any data to the view. If the view is just to render the user profile as read only, then rendering the markup would be sufficient. Otherwise, the data is passed into the constructor of the view.

> Now let's get into advanced displays and see how the routing can help us, coupled with controllers.

## Controllers

> Now let's change things a bit and pretend that the user profile is so small that it doesn't require its own full screen view and that both the list and the profile could displayed in the same screen.

![OGX.JS adv stage](https://drive.google.com/uc?id=1gfLlKAwjQmMJi0eSYgbzPlGmYql16MZn)

> For that we will need to change our Stage markup to have 2 elements where we can instantiate views. If our Stage markup is never going to change, we can just pass it when we instantiate the stage.

      app.addStage('stage1', 'Stage', {scopes:['public'], routing:routing, observe:false, html:'<div id="viewA"></div><div id="viewB"></div>'});  

> If we ever wanted our stage to have dynamic markup, then we would instead pass the markup in the routing such as

      'stage1/people':{
                views:{
                     '#viewA':{name:'People'},
                     '#viewB':{name:'Profile'},
                },
                stage:{
                     html:'<div id="viewA"></div><div id="viewB"></div>'
                } 
          }

> If we ever wanted instead to use templates for the stage too, then we would do

         'stage1/people':{
               views:{
                     '#viewA':{name:'People'},
                     '#viewB':{name:'Profile'},
                },
                stage:{
                     template:'DualView'
                } 
          }

> Now we have 2 views that are both instantiated on _stage1_. Again, we can keep things really simple and pretend that one of the 2 views will be the main controller for the duo.

> For instance, we could say that we won't use a waypoint and our _People_ view will take care of loading the data and render the profile when we select a user in the list. If the app never changes, there is no reason to complicate things and we could keep it that way. But we might change our mind on how we want to architect this app and change our layout.

> If we do decide that later on we would like to change our layout without rewriting the part where we load and render our data, we should put that mechanism in a separate object. And we should as well put there the mechanism that orchestrate both views. So we are going to use a controller.

> If you are using the CLI, you can create a controller skeleton by doing
     
     ogx create controller People

> If you are not, you can create the controller by hand

     OGX.Controller.prototype.People = function(){
         'use strict';
         this.constructor = function(){
    
         };
    
         this.ux = function(){
    
         };
    
         this.destroy = function(){
    
         };
    
     };

> which resemble a lot of the view object. We are going to use this to capture events between view.

> Now let's put our data loading mechanism in the controller, set the data to the list view when it's ready

     OGX.Controller.prototype.People = function(){
         'use strict';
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

     OGX.Views.prototype.People = function(){
          'use strict'; 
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

      OGX.Controller.prototype.People = function(){
         'use strict';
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


  