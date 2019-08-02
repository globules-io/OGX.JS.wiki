> _NestedList_ is as its name indicates, a nested list component that can shrink or expend its nodes to show their content. It is also scope sensitive, meaning that it can display different containers based on its current scope (see _scoping_ at the bottom).

## Stack

> Extends

     Uxi

> Requires

     Templater, DynamicList*

> *if used in _Dynamic Mode_

## OML

     "[selector]:DynamicList":OBJECT

## Create

> _NestedList_ can also be created on the fly, at runtime

     let config = {
          container:_SELECTOR_, //requited, the HTML element where to instantiate this component
          enabled:true|false, //optional, defaults to true
          mode:OGX.NestedList.MODE_DYNAMIC|OGX.NestedList.MODE_STATIC, //optional, defaults to MODE_STATIC
          scope:_ARRAY_, //optional, defaults to ['public']  
          list:_ARRAY_ //Array of items to display, depends on mode,
          order:_ARRAY_ //Optional, a partial or complete list for ordering nests,
          core:_APP_ //Optional, instance of OGX.App
     };

> From a [[Uxi|Uxi]] node

     let list = this.create('NestedList', config);

> Independently

     let list = OGX.Object.create('NestedList', config);

### Data Format

#### Simple HTML content

> _OGX.NestedList_ expects as data, an array of objects following this format in static mode (MODE_STATIC). Use this mode if you intent to render HTML content.

     {title:_STRING_, body:_HTML_STRING_, scope:_ARRAY_, open:_BOOL_}

#### View as content

> If _OGX.NestedList_ is used within an OGX.App, you can pass a reference to the later by specifying a _core_ property in the config, such as

     let config = {core:myApp, ...}

> In this case, you can pass views as content of a nest. Keep in mind that a nest needs content to calculate the animation when it is initiated. For that reason, any views passed as content need to have a _template_ or _html_ property set, such as

     {
          title:_STRING_, 
          body:_HTML_STRING_, 
          scope:_ARRAY_, 
          open:_BOOL_, 
          view:{
            name:_STRING_,
            display:_DISPLAY_OBJECT_
            data:_OBJECT_,
            ...
         }
    }

#### List as content

> _OGX.NestedList_ also support displaying list of objects in its nests and to do so it uses _OGX.DynamicList_. To use a nest as a _OGX.DynamicList_, the format must be as follow:

     {title:_STRING_, body:_HTML_STRING_, scope:_ARRAY_, open:_BOOL_, display:_DISPLAY_OBJECT_, list:_ARRAY_ ,... more options as desired for OGX.DynamicList}

### Ordering

> _OGX.NestedList_ support order preference. Despite the fact that you can declare your data as a _OGX.List_ and then sort it the way you want before you pass it to _NestedList_, that order might become broken by adding/removing items to the _NestedList_. So to make sure some _nests_ always appear at the same position, you can enforce that positioning. For instance, if your data looks like this

     [
          {title:'NestA', body:'Some stuff', ...},
          {title:'NestB', body:'Some other stuff', ...}
     ]

> but you want your _NestedList_ to always display _NestsB_ on top, you can set the _order_ flag in the _config_ to

     {..., order:['NestB'], ...}

> So even if you manipulate the list and remove _NestB_ (which makes _NestA_ the top one), then re-add by code a new _NestB_, that _nest_ will always be on top. The _nests_ that aren't defined in the _order_ flag are added to the bottom of the list.

## Enable/Disable

     list.enable();
     list.disable();

## Get/Set

     list.setData(_ARRAY_); //Set data
     list.getData(); //Retrieve data
     list.addItem(_OBJECT_); //Add a nest
     list.addItems(_ARRAY_); //Add nests
     list.replaceItem(_NEST_TITLE_, _NEW_OBJECT_)
     list.removeItem(_NEST_TITLE_); //Remove a nest and destroy its content
     list.updateItemHeight(_NEST_TITLE_); //Recompute the internal height of nest
     list.getView(_NEST_TITLE_); //Returns the OGX.View instantiated in a nest
     list.getList(_NEST_TITLE_); //Returns the OGX.Dynamic instantiated in a nest
     list.setScope(_ARRAY_); //Change the current scope
     list.updateItem(_INDEX_, _HTML_STRING_); //Replace content given index
     list.updateHeight(_INDEX_); //Recalculate the height of a nested item given index

## Listen

     list.el.[on|off](
          OGX.NestedList.OPEN |  //Triggered when the user opens an item
          OGX.NestedList.OPENED |  //Triggered the item is done opening
          OGX.NestedList.CLOSE |  //Triggered when the user closes an item
          OGX.NestedList.CLOSED | //Triggered when the item is done closing
          OGX.NestedList.READY,  //Triggered when the component has rendered
          function(__event, __data){
     });
     
## Destroy

     list.destroy();

## Scoping

The component can display different containers based on scopes. To use scoping, you must set the current scope of the component in its config

     scope:['admin', 'finance']

meaning the component will display all containers that match the _admin_ OR _finance_ scope. If a node or container does not possess any of the scope, it won't display. You can of course update the scope of the component on the fly using _setScope_

## Example
Here is an example of a configuration for the component.

     let config = {
          container:'#mydiv', 
          scope:['admin', 'finance'],
          data:[
               {title:'Permissions', body:'some html', scope:['admin'], open:false},
               {title:'Details', body:'some html', scope:['admin', 'hr'], open:true},
               {title:'Profile', body:'some html', scope:['admin', 'hr'], open:true}, 
               {title:'Rate', body:'some html', scope:['admin', 'finance'], open:true},              
               {title:'Stats', body:'some html', scope:['admin', 'hr'], open:true}, 
               {title:'Notes', body:'some html', scope:['admoin', 'hr'], open:false}
          ]
      }

      let nested = new OGX.NestedList(config);
	
