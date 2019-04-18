>OGX.NestedList is as its name indicates, a nested list component that can shrink or expend its nodes to show their content. It is also scope sensitive, meaning that it can display different containers based on its current scope (see _scoping_ at the bottom).

>OGX.NestedList requires [[OGX.Templater|Templater]] and also requires [[OGX.DynamicList|DynamicList]] if used in _Dynamic Mode_

## Instantiate

     let config = {
          container:_SELECTOR_, //requited, the HTML element where to instantiate this component
          enabled:true|false, //optional, defaults to true
          mode:OGX.NestedList.MODE_DYNAMIC|OGX.NestedList.MODE_STATIC, //optional, defaults to MODE_STATIC
          scopes:_ARRAY_, //optional, defaults to ['public']  
          list:_ARRAY_ //Array of items to display, depends on mode,
          core:_APP_ //Optional, instance of OGX.App
     };
     let list = new OGX.NestedList(config);

#### Data Format

> OGX.NestedList expects as data, an array of objects following this format in static mode (MODE_STATIC). Use this mode if you intent to render HTML content.

     {title:_STRING_, body:_HTML_STRING_, scopes:_ARRAY_, open:_BOOL_}

> If the component is used in dynamic mode (MODE_DYNAMIC), a [[OGX.DynamicList|DynamicList]] instance will be created inside each and every nested item. This is the mode [[OGX.GroupedList|GroupedList]] uses to group, display and handle the selection of dynamic items. In this case, the data format is as follow:

     {title:_STRING_, body:_HTML_STRING_, scopes:_ARRAY_, open:_BOOL_, items:_ARRAY_}

>Note that, since it will use OGX.DynamicList to handle items, some additional properties belonging to OGX.DynamicList are needed in the config of this component, such as

     display:_DISPLAY_OBJECT_, key:_STRING_, list_mode:_DYNAMIC_LIST_SELECTION_MODE_

## Views

> If _OGX.NestedList_ is used within an OGX.App, you can pass a reference to the later by specifying a _core_ property in the config, such as

     let config = {core:myApp, ...}

> In this case, you can pass views as content of a nest. Keep in mind that a nest needs content to calculate the animation when it is initiated. For that reason, any views passed as content need to have a _template_ or _html_ property set, such as

     {
          title:_STRING_, 
          body:_HTML_STRING_, 
          scopes:_ARRAY_, 
          open:_BOOL_, 
          view:{
            name:_STRING_,
            display:_DISPLAY_OBJECT_
            data:_OBJECT_,
            ...
         }
    }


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
     list.setScopes(_ARRAY_); //Change the current scope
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

The component can display different containers based on scopes. To use scoping, you must set the current scopes of the component in its config

     scopes:['admin', 'finance']

meaning the component will display all containers that match the _admin_ OR _finance_ scope. If a node or container does not possess any of the scopes, it won't display. You can of course update the scopes of the component on the fly using _setScopes_

## Example
Here is an example of a configuration for the component.

     let config = {
          container:'#mydiv', 
          scopes:['admin', 'finance'],
          data:[
               {title:'Permissions', body:'some html', scopes:['admin'], open:false},
               {title:'Details', body:'some html', scopes:['admin', 'hr'], open:true},
               {title:'Profile', body:'some html', scopes:['admin', 'hr'], open:true}, 
               {title:'Rate', body:'some html', scopes:['admin', 'finance'], open:true},              
               {title:'Stats', body:'some html', scopes:['admin', 'hr'], open:true}, 
               {title:'Notes', body:'some html', scopes:['admoin', 'hr'], open:false}
          ]
      }

      let nested = new OGX.NestedList(config);
	
