>OGX.DynamicList as its name indicates, is an object to manipulate and  display a list of objects based on a template.

>OGX.DynamicList requires [[OGX.Templater|Templater]] and [[OGX.List|List]].

>If you just want to render a list of objects with a template, you should use [[OGX.DisplayList|DisplayList]] instead.

![OGX.JS DynamicList](https://drive.google.com/uc?id=1uLtTFypBY1FyIRnwQB3ZKRs6A-v6EM7r)

<div style="text-align:center"><img src="https://drive.google.com/uc?id=1uLtTFypBY1FyIRnwQB3ZKRs6A-v6EM7r" /></div>

## Instantiate
    let config = {
        container:_SELECTOR_,  //mandatory
        display:_OBJECT_,  //mandatory, the display object to use, see Display Object
        mode:'single|multi|toggle|hit',  //optional, defaults to 'single',
        reorder:_BOOLEAN_, //Optional, if the user can tap-hold-drag an item to change its position, defaults to false
        swipe:_BOOLEAN_, //Optional, if list items are swipe-able, see swipe subsection, defaults to false
        trigger:true|false,  //optional, triggers on rendering, defaults to false
        key:'_UNIQUE_OBJ_KEY_'  //optional but recommended,
        list:_ARRAY_, //optional , the data as array as objects
    };
    let list = new OGX.DynamicList(config);

> The _mode_ option defines the selection mode. _'single'_ stands for only one item selected at a time, _'multi'_ for multiple selection and _'toggle'_ to only have one item at a time that you can unselect as well. _hit_ triggers the event and returns data but never selects the item in the list.

>You should provide a _key_ every time your objects have a unique value (such as an id). If no unique key is not provided, the list auto assigns a unique id that is removed if you retrieve the list. For instance, if your list of objects is a list of users with unique property _id_, you should set your list this way

     key:'id'



>For the rest of the documentation, please consider the following _super array_ (simple array acceptable too)

    let array = new OGX.List(
        {id:1, name:'Chad', age:20, gender:'male', registered:'2017-01-01'},
        {id:2, name:'Sarah', age:30, gender:'female', registered:'2017-01-02'},
        {id:3, name:'Tyrone', age:25, gender:'male',  registered:'2017-01-03'},
        {id:4, name:'Stacy', age:40, gender:'female',  registered:'2017-01-04'}
    );

## Get/Set
    list.val(_ARRAY_);
    let array = list.val();

## Enable/Disable
    list.enable();
    list.disable();

## Display Object
>_OGX.DynamicList_ uses [[OGX.Templater|Templater]] to _templatize_ the items of the list. It is recommended you check it out now if you haven't done so yet. But this component brings a few advantages, such as multiple templates.

>_OGX.DynamicList_ expects a display object that holds the information on how to render each item.

     let display = {
          template:_TEMPLATE_NAME_, //Name of the template stored in the templater OR
          template:{bind:_PROPERTY_}, //Property to bind to link the template name to a property of each item OR
          html:_HTML_STRING_, //A shared HTML template
          css:_CSS_STRING_, //Optional CSS class to add to each item OR
          css:{bind:_PROPERTY_, add:_CSS_STRING_} //Optional, property to bind to link css classes to a property of each item, and additional css class(es) to be applied
     };

>The property _bind_ represents the common property of every object of the list that will hold the template name. In other words, if your list have 2 different types of items to be rendered with 2 different templates, you must set your template object this way:

    //Our list would look like: [{name:'John', type:'templateA'}, {name:'Rachelle', type:'templateB'}, ...]
    let display = {template:{bind:'type'}}};

>In this case, _'type'_ is a common property on every object and this property holds the name of the template to use for this object. It should have a value of _'templateA'_ or _'templateB'_. You can name your templates the way you want. If the property _'type'_ is not found in the object, the object won't have a template and won't render. Note that in this case, templates must be stored in the templater.

> The css bind works the same way, if we wanted to bind the css class to a property, we would have

    //Our list would look like: [{name:'John', type:'templateA', style:'styleA'}, {name:'Rachelle', type:'templateB', style:'styleB'}, ...]
    let display = {template:{bind:'type'}, css:{bind:'style'}};

> You can also add additional css classes if you use bind with the css, such as

    let display = {template:{bind:'type'}, css:{bind:'style', add:'classA classB'}};

> which results in, for _John_: '_templateA_' as template and '_styleA classA classB_' as css


## Sort
    list.order(_PROPERTY_, _WAY_);

>To sort a list of objects on their common property _first_name_ ascending do

    list.order('fist_name', 1);

>To sort a list of objects on their common property _age_ descending do

    list.order('age', -1);


## Edit
    list.insert(_OBJECT_, _INDEX_); //If index is not specified, the object will be added at the end of the list
    list.delete(_INDEX_); //This is the display index here, must be displayed
    list.deleteSelection(); //Delete the selected items
    list.findDelete(_PROPERTY_, _VALUE_, _LIMIT_); //Find and delete items, returns array of deleted items
    list.replace(_PROPERTY_, _VALUE_, _NEW_OBJECT_); //Finds and replace first match, returns true|false
    list.update(_PROPERTY_, _VALUE_, _NEW_OBJECT_, _STRICT_, _LIMIT_); //Finds and updates first match with a partial or complete object, returns number of updated items    

## Select
    list.select(_PROPERTY_, _VALUE_); //Adds items to selection array and return it (or object if single mode)
    list.unselect(_PROPERTY_, _VALUE_); //Remove from select
    list.selectIndex(_INDEX_); //In the displayed list only
    list.unselectIndex(_INDEX_); //In the displayed list only  
    list.getSelection(_BOOLEAN_);  //Get selected objects. If set to true, get selected elements instead. Default false.
    list.resetSelection();

>Matches a property/value pair to select item(s), to select a user based on his id equal to 100, do

    list.select('id', 100);

>Get selected item(s) 

    list.getSelection(); //Return an OGX.list

>Get selected element(s)

    list.getSelection(true); //Return an array of elements

>Reset the selection of this list (unselect all)

    list.resetSelection();

## Rendering

    list.render(); //Renders the whole list
    list.clear(); //Clears the display

>To update a selected object in the list from a partial object and without rendering the entire list, do

    list.update('id', 1, {name:'Chaddy'});

>This is useful for instance, if the end user edits the value, via a form or another view, of a property of a selected object, and that change should be reflected in the display.

## Filtering
>OGX.DynamicList can be filtered using the same filters as [[OGX.List|List]]. it provides shortcut methods to the internal list.

    list.addFilter(__property, __mode, __value);
    list.removeFilter(__property, __mode, __value);
    list.resetFilters();
    list.getFilters();
    list.filter();
    list.unfilter();

## Binding
>OGX.DynamicList can be bound to other elements that can control the filtering of the list. It is possible to bind a common property of the objects of a list, to another HTML element or OGX.JS component.

    list.bind(_OBJECT_);
    list.unbind(_PROPERTY_);

>The expected object must match the following format

    {property:_STRING_, object:*, mode:_STRING_}

>In this example, we filter our list by matching the common property _first_name_ via an _input[type=text]_. Every time the user inputs in this field, the list is going to be filtered and rendered

    list.bind({property:'first_name', object:'#my_input', mode:'in'});

>If we wanted to only filter once the user has typed at least 3 characters, we can use the _min_length_ property, such as

    list.bind({property:'first_name', object:'#my_input', mode:'in', min_length:3});

>In this example, we filter our list by matching the common property _price_ via an _input[type=range]_ using the option 'lt' (lesser than) as a price limit

    list.bind({property:'price', object:'#my_input', mode'lt'});

>OGX.DynamicList can be bound to another instance of OGX.DynamicList. The second list doesn't have to have the same properties. For instance, if you bind a OGX.DynamicList to another OGX.DynamicList, you can specify a _remote_property_ property which is the property used in the 2nd list to filter out the first list.

    list_1.bind({property:'sex', object:list_2, remote_property:'gender', mode:'eq'});

>__MODE__ is the comparison mode or the filtering mode. To check out the supported modes, please refer to [[OGX.List|List]] under _Filtering modes_.

## Reorder

> OGX.DynamicList supports reordering. If you set the reorder flag to _true_, the end user will have the possibility to tap and hold an item of the list, to make it float, then drag and drop the item at a new position.

     {...,
          reorder:true,
          hold_time:2000 //Optional
     }

> By default, the _hold_time_ (touching/pressing down time to be elapsed before the item becomes drag-able) is set at 2000ms but you can adjust it as you want.

## Swipe

> This component also supports swipe. You can set the swipe flag to _true_ to allow the end user to swipe-to-delete an item of the list.

     {...,
          swipe:true
     }

### Swipe modes

> There are two swipe modes supported so far: _DELETE_ and _CUSTOM_. The default mode is _DELETE_. Use the _DELETE_ mode if the only result of the swipe action is to delete from the list. You can use the _CUSTOM_ mode, if you wish, for instance, to reveal some icons in the back of the swiped item to allow more controls that just _DELETE_.

>By default, the configuration that will be used when you turn swipe on is:

     {
          mode:OGX.DynamicList.SWIPE_MODE_DELETE,
          template:false,
          html:''
     }

> You can overwrite that configuration by passing an object to swipe instead. In this case, the content of the background item is stored in OGX.Templater

     {...,
          swipe:{
               mode:OGX.DynamicList.SWIPE_MODE_DELETE,
               template:_NAME_OF_YOUR_TEMPLATE_
          }
     }

> You can use a custom HTML instead of using the templater

     {...,
          swipe:{
               mode:OGX.DynamicList.SWIPE_MODE_DELETE,
               html:'<span>This item was deleted</span>'
          }
     }


## Listening
    list.el.on(
         OGX.DynamicList.SELECT |
         OGX.DynamicList.UNSELECT |
         OGX.DynamicList.DELETE |
         OGX.DynamicList.SWIPE_LEFT |
         OGX.DynamicList.SWIPE_RIGHT |
         OGX.DynamicList.HOLD | //Triggered when the end user inits a drag after tap holding an item for 2 sec
         OGX.DynamicList.DROP | //Triggered when the end user ends a drag/reorders the list
         OGX.DynamicList.RENDER | //Triggered when the list has rendered. Can also be used to track filtering actions
         OGX.DynamicList.READY, //Triggered once when the component is ready
         function(__event, __data){
                //__data is the object if the event is SELECT
    });
 
    list.el.off(
         OGX.DynamicList.SELECT |
         OGX.DynamicList.UNSELECT |
         OGX.DynamicList.DELETE |
         OGX.DynamicList.SWIPE_LEFT |
         OGX.DynamicList.SWIPE_RIGHT |
         OGX.DynamicList.HOLD | 
         OGX.DynamicList.DROP | 
         OGX.DynamicList.RENDER |
         OGX.DynamicList.READY

    );

## Reset
    list.reset();   

## Destroy
    list.destroy();

## Example

>In this example, we are displaying the name and the gender of every element of our list, using straight up HTML as template and the _'user'_ css class to style the template, inside a _'#list'_ HTML element of a page. Then we listen for user interactions over an item of the list.

     let dlist = new OGX.DynamicList({
          container:'#list',
          key:'id',
          display:{html:'<span class="name">{{$name}}</span><span class="gender">{{$gender}}</span>', css:'user'},
          list:array       
     });  

     dlist.el.on(OGX.DynamicList.SELECT, function(__event, __data){
          //__data is the complete item of the list that was clicked
     });
