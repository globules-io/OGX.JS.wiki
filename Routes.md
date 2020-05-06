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

#### version 1.5

> In version 1.5, `data:Route` is gone and replaced by

     "stage1/users/(id:[0-9]+)/profile":{
           ...,
           "data:OSE":"{{crumb id}}
      }

> For instance, to load a json document based on the id based on the crumb

      "data:OSE":"{{json crumb id}}

#### version 1.0
 
     {"stage1/users/([0-9]+)/profile":{
          "data:Route":["id"],
           ...
     }

> Then you can pass that data back to the destination object, such as
 
     {"stage1/users/([0-9]+)/profile":{
          "data:Route":["id"],
          "#somediv:Views.MyView":{
                "myvar:Route.Data":"{{$id}}
           }
     }

> In this case, the config object for the view `MyView` will end up having a new property `myvar`, which will have for value the capture.

> Important thing to remember here. If you choose the name your property `data` for the captured data, then any templating done over the view will use that data object.

     {"stage1/users/([0-9]+)/profile":{
          "data:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Data":"{{$id}}.json"
           }
     }

> If you use `.json` as extension in your `Route.Data` value, then OGX will load and set the value of the property to the loaded json dataset.

> You can also link to a global variable, in our case `users`

     {"stage1/users/([0-9]+)/profile":{
          "data:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Data":"#users[{{$id}}]"
           }
     }

> And to pass as data the entire captured object, in our case `{id:123}`, set your value to `true`:


     {"stage1/users/([0-9]+)/profile":{
          "data:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Data":true
           }
     }

     

### Navigation

> Navigating is done by calling

     app.goto(url, {history:true}, {optional:'data'});

> A practical example

     app.goto("stage1/users/123456/profile", {history:true}, {stuff:'some additional data'});

#### Options

> Available options are `history` and `reload`. If you don't pass any options, it defaults to

     {history:true, reload:false}

> `reload` is only considered when the target url is the same as the current url. By default, the application will ignore going to the same route unless `reload` is set to `true`
