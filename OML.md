> OML, short for _Organix Markup Language_, is a JSON based markup language to create complex UI interfaces with OGX.JS. OML is like a shadow DOM made with objects, where the objects are linked to HTML elements in the DOM.

> Just as the DOM, you can cycle and find Objects, starting from any node and descending into the tree.

### Nodes
> OML is composed of JSON Nodes identified by a name of format _selector:Class_. A complete node looks like this

     {"someSelector:someClass":{
          [some properties for the class]
          [a possible node]
     }}      

> The selector part of the name of the node is the destination of the node on your page and Class is the Object to be created at that location. For instance, if we wanted to render a simple HTML template in a _DIV_ of id _myDiv_, our _node_ would be

     {"#myDiv:Template":{
          "id":"myTemplate"
     }}    

> Now let's pretend that the HTML template holds other placeholders (other _DIV's_) and that we want to add other templates inside each of them, we could do

     {"#myDiv:Template":{
          "id":"myTemplate",
          "node:OML":[
              {"#top:Template":{
                 "id":"otherTemplate"
              }},
              {"#bottom:Template":{
                 "id":"someTemplate"
              }} 
          ]
     }}

### Selectors 

> Most of the time, a selector is a standard selector such as #myDiv or .myClass but there are also reserved selectors. Some objects do not require a selector, such as Popups and Windows because they are added by default to the object creating them.

Here are some OML selectors you will encounter across the framework
 
      #someDiv:someObject
      .someClass:someObject      
      default:someObject
      someObjectid:someObject
      break:Point
      properties:Route
      origin:Route
      something:Route.Property      
      someString:Data
      node:OML

          

### Placeholders

> Some components will generate placeholders on their own, as they might have their own mechanic to deal with their placement. Let's take the example of a _Popup_. It will generate a single placeholder that is the body of itself. Now it would be very tedious to have to remember and write the name of the default selector per generated object. For this reason, the _default_ selector exists.

> Let's create a Popup OML node first. As popups are added to their parent, they do not require a selector and it is replaced by the id that the Popup will receive.

     {"myPopup:Popup":{
          "width":"50%", "height":"50%", "title":"Popup", "drag":true, "resize":true
     }}

> We just created a blank popup that will have a width of 50% of its parent and 50% height of its parent. Let's now create this time a popup with a HTML template in it, in its default inner location (its body)

     {"myPopup:Popup":{
          "width":"50%", "height":"50%", "title":"Popup", "drag":true, "resize":true,
          "node:OML":[
                 {"default:Template":{"id":"MyTemplate"}}
           ]
     }}

> Popups and Windows only generate 1 placeholder. But it's also possible to have multiple objects in a single location using a Container, to create, for instance, a popup with tabs

     {"myPopup:Popup":{
          "width":"50%", "height":"50%", "title":"Popup", "drag":true, "resize":true,
          "node:OML":[
                 {"default:Container":{
                      "id":"someid", "tabs":true,
                      "node:OML":[
                             {"default:Template":{"id":"MyTemplate"}},
                             {"default:Template":{"id":"MyOtherTemplate"}},
                        ]                     
                 }}
           ]
     }}

> Here we have created a Popup with tabs that holds 2 templates. Clicking each tab will reveal the associated template.

> With OML you can create a virtually unlimited tree of Objects.

### Break Points
> On top of CSS media queries, you can change the allure of your application depending on the resolution. For that purpose, you need to use OML break points. Just like media queries, OML break points are defined by a low and a high value over the width of a parent. To render different OML nodes at different resolutions, set your OML break points this way:


     {"break:Point":{
          "0:400":[OML node],
          "401:720":[OML node]
     }}


### Creation

> OML nodes can be added at anytime! Every UI Object in OGX.JS that extend the [[Uxi|Uxi]] Class can add node to itself. To create a tree of objects from, for instance, a [[View|View]]

      OGX.OML.render(this, [OML node]);

#### Using OML vs Object

> The purpose of OML nodes, is to render a tree of information through different components, where each sub component inherit the status of its parent. If you wish to only create one object that does not have sub-objects (as nodes), then you should use 

     let o = OGX.Object.create(Class, Config);    


> In this case the object will be instantiated but its constructor `construct` will not be fired and the object won't be added to any parent. You can do that manually.

     someObj.add(o);
     o.construct(someData);


> Now, to create, fire `construct` and add to a parent automatically, use (from any `Uxi`)

     this.create(Class, Config);

> If you want to render a tree of objects with OML, where sub nodes can also have sub nodes and are all added to their respective parent and have their constructor `construct` fired, then you have to use

     OGX.OML.render(this, OML);




     

