> OGX.JS provides a routing system that is also linked to the browser history. A route in OGX.JS is a combination of a URL, a HTML template and some data.

> The routing must respect the following format:

     _STAGE_|_CLASS_|_PARAMS_

> To be used by doing

     app.go(_STAGE_|_CLASS_|_PARAMS_);

> At this point the app will check in the routes for a matching route and handle that route. But we must first tell our app the routing configuration. 

> Consider the following routing configuration

     let routing = {
          'stage1|People':{view:'#view', class:'People', template:'People'},
          'stage1|People|id:123456':{view:'#view', class:'Profile', template:'Profile', router:'Profile'}
     };

