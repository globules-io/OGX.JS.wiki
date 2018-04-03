(WIP - not final)

> OGX.JS provides a routing system that is also linked to the browser history.

> In OGX.JS, a route defines a set a views to be instanced into some elements of a stage and a controller to manage the set of views.

> Let's pretend we want to build a 2 screen app, one to display a list of users and one to display the profile of a user when we select him/her in the list. We have 2 HTML templates, one for the screen where the list is displayed, and one where the profile is displayed.

> Now the data flow is going to be different for these 2 pages and this is the important part about the routing system. You have to make a choice between the following available flows: 

> Simple view with no markup

     Request url/route => route has a view but no template or router => the view is instanced and nothing is passed to it

> Simple view with static markup
   
     Request url/route => route has a view and a template, no router => the view is instanced and its element is filled with the template

> Dynamic view

     Request url/route => route has a view, a template and a router => the template is loaded => the router is instanced and passed the template and the data from the routing => the router process some data and the template => the router returns some data and template => the view is instance and its element is filled with the template and is passed the route data in its constructor.
    
The screen where the user list is displayed will handle the data fetching and create the list once it gets the data, for reason such as, loading users per batch, filtering etc. but in the case of the profile, where we reuse the same template and just render it with different data, we

     let routing = {
          'stage1/People':{view:'#view', class:'People', template:'People'},
          'stage1/People/([0-9]+)':{view:'#view', class:'Profile', template:'Profile', router:'Profile', vars:['id']}
     };

> The routing must respect the following format:

     _STAGE_/_ROUTE_

> Where _STAGE_ is the target stage, route is the virtual url

> To be used to display a view onto a stage such as

     app.goto('stage1/people');

> At this point the app will check in the routes for a matching route and handle that route. Please consider the following case for the sake of this tutorial.



> The route _stage1/People_ represents a GET to display the view/class People onto stage 1. Since this route has no router, the app will simply initialize a view instance of class _People_ will use the HTML template _People_ (that would have been loaded and stored into OGX.Templater).

> The route _stage1/People_ can be roughly translated, if this was a server side script in a regular web environment
    
      http://www.mydomain.com/app1/people

> So to display our _People_ view into the _stage1_ stage into the HTML element _#view_, we would do

     app.goto('stage1/People');

> Then from here, we would handle the loading, for instance, of users, and display the users from within the view/class.

> Now from a click on a user from the list, we want to display the profile in the same HTML element (replacing the view People with the view Profile).

     app.goto('stage1/People/123456');

> In this case, the app will look for that route and finds that it has a router. The reason we need a router here, is that the Profile view is a dynamic view (via [[OGX.Templater|Templater]]) that will display the data for one user, just like a server page. So to replace the data placeholder in the template (such as $name, $age...), we first need to load the data for that specific user (id:123456). Again, if this was a regular server environment, it would be translated to

     http://www.mydomain.com/app1/people/123456

> In our case, the display onto the HTML element _#view_ of _stage1_ the view _Profile_ which as _Profile_ as template. But first, we need to replace the values in the template. Consider the following "micro" template (template.Profile.js) that we would have loaded and stored in [[OGX.Templater|Templater]].

     <div class="profile">
          <span class="name">$name</span>
          <span class="name">$age</span>
     </div>

> Before we can send that HTML to our view, we need to load the user data and replace the variables. For that we need a router. Here is the skeleton for a router:

     OGX.Router.prototype.Profile = function(__route, __data){
          'use strict';
          var route = this;
          this.constructor = function(){         
               console.log(__route) //will log 'stage1/people'
               console.log(JSON.stringify(__data)) //Will log '{id:123456}'   
          }; 
     };

> The route of the router is available via _this.route_ and the parameters via _this.data_ (as an Object). Let's modify the router now to fit our need for the People screen.

     OGX.Router.prototype.Profile = function(){
          'use strict';
          var route = this;
          this.constructor = function(__route, __data){         
               console.log(__route) //will log 'stage1/people'
               console.log(JSON.stringify(__data)) //Will log '{id:123456}'   
               //Here we fetch our data, up to you to handle this part if you don't use our API services
               //Basically a GET JSON call here to a remote API
               api.call('getUser', __data, onData);
          };

          function onData(__response){
                if(__response.success){
                     //Now merge the data and the template 
                     let html = OGX.Templater.templatize(__response.user, 'Profile');
                     //Tell the app you're done with modifying stuff and that the HTML is final
                     app.routed(route, html);
                }
          }  
     };

> When we are done manipulating the template, we tell the app the route has been routed by passing it the final HTML to use for the view that has been requested
  
     app.routed(route, html);

> Note that _routed_ also accepts another parameter (Object) to be passed to the view as well, such as

     app.routed(route, html, {some:'data'});

> In this case, the Object will be passed to the constructor of the view.