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

> Then you can pass that data back to the destination object, such as
 
     {"stage1/users/([0-9]+)/profile":{
          "properties:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Property":["id"]
           }
     }

> In this case, the view MyView will receive a data object of `{id:123}` for a route of `stage1/users/123/profile`. You can also transform the data with the `:Data` property: for instance, if you want to use a stored JSON data file which has for name the id of a user

     {"stage1/users/([0-9]+)/profile":{
          "properties:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Property":["id.json"]
           }
     }

> OGX will not look for `id.json` but the transformed name due to the group capture of the dynamic route, which will be, `123.json` for a route of `stage1/users/123/profile`.
> You can also link to a global variable, in our case `users`

     {"stage1/users/([0-9]+)/profile":{
          "properties:Route":["id"],
          "#somediv:Views.MyView":{
                "data:Route.Property":["#users.id"]
           }
     }



     

### Navigation

> Navigating is done by calling

     app.goto(route);

> A practical example

     app.goto("stage1/users/123456/profile", {data:'some additional data'});
