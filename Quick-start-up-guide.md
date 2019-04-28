Some refactoring is still going on. This guide is also being rewritten. If this message is still up, it is still relevant.

to do : move/merge that to routing page

to do : quick guide with app with 2 screens, 1 window, 1 popup etc to get around the whole thing

> Welcome to this quick start-up guide. Here you will find the base info needed to build your first (basic) app.

# Creating your first app

## Packages

> Go to the [[release page|https://github.com/globules-io/OGX.JS/releases]] and download the latest release. **You only need ogx.min.js**, the rest of the .js files are the components that are already inside ogx.min.js. You will need the css files as well for the components that you will use (at least _ogx.Core.css_). Some components can be used single-handedly out of the framework, hence provided also via their own file.

> Go to [[moment.js|http://momentjs.com]] and download the latest release. Then head over to [[jQuery|https://github.com/jquery/jquery/releases]] and download any of the 3.x releases.

> Inside you root folder (www), create the necessary structure as defined [[here|Structure]]

> Add links to the JavaScript files in the head of your index page and the CSS files that you need.

     <script type="text/javascript" src="js/lib/globules/ogx.min.js"></script>
     <script type="text/javascript" src="js/lib/jquery/jquery.min.js"></script>
     <script type="text/javascript" src="js/lib/momentjs/moment.min.js"></script>

     <link href="css/lib/globules/ogx.Core.css" rel="stylesheet" type="text/css"> 
     <link href="css/lib/globules/ogx.DynamicList.css" rel="stylesheet" type="text/css"> 
     ...

## The app.json configuration file

### Routing 

> The first step in building your app is establishing how many screens you will have and how to navigate between them. The _routing_ is here for that purpose, see it as a simple version of _mod rewrite_ like you'd find on _Apache_ or _IIS_, but with all paths pointing to the same page, your index.html page. All navigation calls pass through the routing module and can be added to the browser history.

> Let's build a very simple app that is going to have 2 screens. Let's start by adding the first url/route, that will be using a view that we are going to name _Dummy_ for now. 
     
     "routing":{
           "Stage1/index":{
                 "views":{
                       "#view":{"name":"Dummy", "html":"<span>My Awesome View</span>", "observe":false}
                 } 
            }
      }

> We'll come back later to this to add more view, because we need to address what a _stage_ is before we go any further.

### Stages

> Stages are the base component onto which views are added. They are virtual apps. For now we're only going to use 1 stage. When we created our first route, we declared that it would be directed towards _Stage1_. So let's create our first stage before we're going to create and add views on it.

     OGX.Stages.Stage1 = function(){
          'use strict';
           OGX.BaseStage.call(this); 

           this.constructor = function(){
           };
     }

> This is the bare minimum we need to have to create a stage. Let's save this into a file _class.Stage1.js_ into the _stages_ folder. We also need to add this stage to our _app.json_ file, under the _stages_ node

     "stages":{
        "Stage1":{"html":"<div id='menu'></div><div id='view'></div>", "observe":false, "use":true, "home":"Stage1/index"}
     }

> We used the _html_ property to have some base HTML for this stage but we also could have used a template instead. Our _app.json_ file now looks like this:

     {
          "routing":{
               "Stage1/index":{
                     "views":{
                          "#view":{"name":"Dummy", "html":"<span>My Awesome View</span>", "observe":false}
                      } 
                }
           },
           "stages":{
                "Stage1":{"html":"<div id='menu'></div><div id='view'></div>", "observe":false, "use":true, "home":"Stage1/index"}
           }
      }

> If you feel this is already getting messy, and wish to not have HTML markup embedded in the routing, create a new file _template.Stage1.html_ in _www/html/templates_ and add the markup in it

     <div id="menu"></div><div id="view"></div>

> Then add that template to be preload when the app starts

     {...,
          "templates":{
          "path":"html/templates/",
          "files":{  
            "Stage1":"template.Stage1.html"
           }  
      }

> Now you can remove the markup from the routing and use the _template_ property instead

     {
          "routing":{
               "Stage1/index":{
                     "views":{
                          "#view":{"name":"Dummy", "html":"<span>My Awesome View</span>", "observe":false}
                      } 
                }
           },
           "stages":{
                "Stage1":{"template":"Stage1", "observe":false, "use":true, "home":"Stage1/index"}
           }
      }

> You can also do the same for any stage or view.


### Views

> So far, we have created a route to a stage and a view. Note that the property _use_ is set to true for our stage _Stage1_, which means upon start, it's going to be the active stage, and that active stage has a _home_ (default route) set to _Stage1/index_, so it will display our _Dummy_ view inside the HTML element _#view_. We still need to create our _Dummy_ view, such as

     OGX.Views.Dummy = function(){
          'use strict';
          OGX.BaseView.call(this);     
    
          this.constructor = function(){

          };
     };

> This is the bare bones for a view. Let's save this inside the _views_ folder as _class.Dummy.js_. For the moment, we won't add any interaction for our view, as we need to learn the basis first. In the beginning of this quick start-up guide, we said that we would have 2 screens. We are going to re-use our _Dummy_ view for now for our second view. We just need to add another route, such as

     "Stage1/whatever":{
          "views":{
               "#view":{"name":"Dummy", "html":"<span>Whatever, dude!</span>", "observe":false}
           } 
      }

> We have added a route to _Stage1/whatever_ and our same _Dummy_ view is going to be instanced inside the HTML element _#view_ just like our first route but this time we have a different HTML markup that will be appended. Our routing now looks like this

     {
          "routing":{
               "Stage1/index":{
                   "views":{
                        "#view":{"name":"Dummy", "html":"<span>My Awesome View</span>", "observe":false}
                    } 
               },
               "Stage1/whatever":{
                    "views":{
                        "#view":{"name":"Dummy", "html":"<span>Whatever, dude!</span>", "observe":false}
                   } 
               }
          },
          "stages":{
               "Stage1":{"template":"Stage1", "observe":false, "use":true, "home":"Stage1/index"}
          }
     }

> Now it would be fun to display some data. Let's change the markup a little bit so it can display data. For now, we're just going to hard-code some data to display within the two routes of our routing. 

     "Stage1/index":{
          "views":{
               "#view":{"name":"Dummy", "html":"<span>My Awesome {{$thing}}</span>", "observe":false, "data": 
                    {"thing":"car"}
                }
           },
     "Stage1/whatever":{
          "views":{
                "#view":{"name":"Dummy", "html":"<span>Whatever, {{$person}}!</span>", "observe":false, "data":
                    {"person":"dude"}
               } 
           }
      }

> We've used the same _View_ and used different HTML markup for each while passing different data for each as well.  Let's now change the _"Stage1/whatever_ route so it can display some dynamic data instead of always displaying _dude_.

     "Stage1/whatever/([a-zA-Z]+)":{
          "views":{
                "#view":{"name":"Dummy", "html":"<span>Whatever, {{$person}}!</span>", "observe":false} 
           },
           "properties":["person"]
      }

> Now the route has changed to capture a string matching ([a-zA-Z]+) and pass it to the _Dummy_ view as 

     {"person":_CAPTURED_STRING_}

> So now to display exactly the same thing, instead of navigating to _Stage1/whatever_, we would go to _Stage1/whatever/dude_ which would pass the captured string as
   
      {"person":"dude"}

> We could also have passed multiple properties, such as

     "Stage1/whatever/([a-zA-Z]+)/([a-zA-Z]+)":{
          "views":{
                "#view":{"name":"Dummy", "html":"<span>Whatever, {{$adj}} {{$person}}!</span>", "observe":false} 
           },
           "properties":["adj", "person"]
      }

> Now we've added the _adj_ property and we can now display

     Whatever, despicable dude! 

> by navigating to 

     Stage1/whatever/despicable/dude

> by doing from any view

     app.goto('Stage1/whatever/despicable/dude');

> Let's do just that, still by reusing the same _Dummy_ view and by adding a property in the routing to index, so we know to only redirect to _Stage1/whatever/despicable/dude_ from _Stage1/index_ and not from _Stage1/whatever/despicable/dude_ otherwise we would create an infinite loop. Our routing should now look like this

     {
          "routing":{
               "Stage1/index":{
                   "views":{
                        "#view":{"name":"Dummy", "html":"<span>My Awesome View</span>", "observe":false, "data":{"redirect_to":"Stage1/whatever/despicable/dude", "timeout":3000}}
                    } 
               },
               "Stage1/whatever/([a-zA-Z]+)/([a-zA-Z]+)":{
                    "views":{
                         "#view":{"name":"Dummy", "html":"<span>Whatever, {{$adj}} {{$person}}!</span>", "observe":false} 
                     },
                     "properties":["adj", "person"]
                }
          },
          "stages":{
               "Stage1":{"template":"Stage1", "observe":false, "use":true, "home":"Stage1/index"}
          }
     }

> Let modify the _Dummy_ view

     OGX.Views.Dummy = function(){
          'use strict';
          OGX.BaseView.call(this);     
    
          this.constructor = function(__data){
               if(__data && __data.hasOwnProperty('redirect_to')){
                   setTimeout(function(){app.goto(__data.redirect_to);}, __data.timeout);
               }
          };
     };

> Now when the app starts, it displays

     My awesome car

> Then after 3 seconds, redirects to display

     Whatever, despicable dude!


*to write:
- pass data as global object (@user)
- nav from index to whatever/dude
- use _id as property and load data from within the view



### Controllers

To write here
- one controller using twice the same view 
- one controller using two or more views

## instantiate

     $(document).on(OGX.App.READY, function(){
          //App is ready!
     });

     let app = new OGX.App();




