(WIP - not final)

> OGX.JS provides a routing system that is also linked to the browser history.

> In OGX.JS, a route defines a set a views to be instanced into some elements of a stage and a controller to manage the set of views. But you don't have to use the routing system, it's up to you. In the case of a very simple application, you might not need routing at all.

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
                     '#view':{view:'People', template:'People'},
                }      
          },
          'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{view:'Profile', vars:['id']},
                }   
          }
     };

> Our first route _stage1/people_ will be used to display our user list into the element #view and our 2nd route to display the view _Profile_ coupled with the User template.

> The routing must respect the following format:

     _STAGE_/_ROUTE_

> Where _STAGE_ is the target stage, route is the virtual url (regex), to be used to display a view onto a stage such as

     app.goto('stage1/people');

> Which basically pushes to history 'index.html#stage1/people'. At this point the app will check in the routes for a matching route and handle that route, will find the matching 'stage1/people'

      'stage1/people':{
               'views':{
                     '#view':{view:'People', template:'People'},
                }      
         }

> and will load the corresponding template (_template.People.html_) and instantiate the view People (_view.People.js_) into the #view element of _stage1_. This route replaced this line of code

     app.addToStage('#view', 'People', {html:'<div id="list"></div>});

> Well that didn't save too many lines of code... for now. Let's pretend that from the UserList view we fetch from a server a list of users that we then display in the view, and on click of a user (id:123456), display the Profile view for that user. We then, instead of loading the template and templatizing the object like we did earlier, call, or go to, our 2nd view by doing

     app.goto('stage1/People/12345');

> Which is going to find the route

     'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{view:'Profile', vars:['id']},
                }   
          }

> and capture the id using the regular expression and maps the 1st group ([0-9]+) to the 1st variable in the vars array ('id').

> Since no template is used for this view, the view is instanced without any markup. It's up to the view to display a loading animation, load/fetch data and render its HTML markup into its own HTML element ('#view'). It is perfectly fine to opt for this method as it keeps things very simple and readable as each and every view is OOP and independent, for smaller projects.

> Now let's pretend that we have so many views and templates that can render the same set of data in a different way, we wouldn't want to duplicate all the loading and rendering mechanism for every view. So, for this purpose, we can use a router.

## Routers

> The router will be used to load the data, and merge the data and the desired template so the view can be instanced with the proper HTML markup right away. For this we need to modify our 2nd route to add a router that we will also name _People_

      'stage1/people/([0-9]+)':{
                'views':{
                     '#view':{view:'Profile', vars:['id'], router:'People'},
                }   
          }

> If you are using the CLI, you can create an empty router file by doing 

      ogx create router People

> If you are not, here is the skeleton for a router

     OGX.Router.prototype.People = function(){
	'use strict';
	 var route = this;
   
	 this.constructor = function(__array, __template){       
	 };
     };









It will then load the User template and pass the template and the captured data to an instance of the view Profile into the element #view. This route puts together the view Profile, the template User and the data {id:12345}

> Consider the following HTML template for a User Profile. If you want to learn about templating, please check out [[OGX.Templater|Templater]].

     <div class="profile">
          <span class="name">$name</span>
          <span class="name">$age</span>
     </div>

> Now there's one issue we need to solve here. So far we only have the id of the user, at this point, we haven't loaded that data. We could keep things very simple and handle the loading from the _Profile_ view (which receives {id:12345} in its constructor) but in this case, we would display the template as it is, then once the data is loaded, we would need to templatize our user object with the template and render it again. A quick workaround would be to set display:none or visibility:hidden or even opacity:0 on the css class "profile" and re-render it then show it, which is also fine.

> If we don't want to double render the display and have to hide and show once the final render is done, we can use a router object to preload the data and handle the template before instantiating the view Profile, so it can be instantiated with its final HTML. 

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