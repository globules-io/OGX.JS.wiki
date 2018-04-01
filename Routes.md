> OGX.JS provides a routing system that is also linked to the browser history. A route in OGX.JS is a combination of a URL, a HTML template and some data.

> The routing must respect the following format:

     _STAGE_|_CLASS_|_PARAMS_

> To be used to display a view onto a stage

     app.go(_STAGE_|_CLASS_|_PARAMS_);

> At this point the app will check in the routes for a matching route and handle that route. But we must first tell our app the routing configuration. 

> Consider the following routing configuration

     let routing = {
          'stage1|People':{view:'#view', class:'People', template:'People'},
          'stage1|People|id:[0-9]+':{view:'#view', class:'Profile', template:'Profile', router:'Profile'}
     };

> The route _stage1|People_ represents a GET to display the view/class People onto stage 1. Since this route has no router, the app will simply initialize a view instance of class _People_ will use the HTML template _People_ (that would have been loaded and stored into OGX.Templater).

> So to display our _People_ view into the _stage1_ stage into the HTML element _#view_, we would do

     app.go('stage1|People');

