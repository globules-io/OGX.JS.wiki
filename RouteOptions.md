> You can set the router default behavior in the app.json at the routing node

     "routing":{
          "options":{
               "history":true,
               "bookmark":true
           },
           "errors":{
                "404":"/errorstage/404",
                "403":"/errorstage/403"
           }
           ...
      }
           

### History

> If you want to use the history mode (back button) with your app, set it to true

      "history":true

### Bookmark

> If you want your app to be bookmark-able, set the bookmark property to true. Otherwise every user will be redirected to the home page at every session

      "bookmark":true

### Events

> If no 404 or 403 error redirections are set in the router options, the router will fallback on triggering events

     OGX.Router.FORBIDDEN //404
     OGX.Router.NOT_FOUND //403