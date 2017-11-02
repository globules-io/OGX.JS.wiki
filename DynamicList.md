(WIP)
# DynamicList
>OGX.DynamicList as its name indicates, is an object to manipulate and  display a list of objects based on a template.

>OGX.DynamicList requires [[OGX.Templater|Templater]] and [[OGX.List|List]].

## Instantiate
    let config = {
        container:_SELECTOR_,  //mandatory
        template:_TEMPLATE_,  //mandatory, HTML string
        mode:'single|multi|toggle',  //optional, defaults to 'single'
        trigger:true|false,  //optional, triggers on rendering, defaults to false
        key:'_UNIQUE_OBJ_KEY_'  //optional but recommended,
        list:_ARRAY_, //optional , the data as array as objects,
        css:_STRING_ //optional, a css class to add to each item
    };
    let list = new OGX.DynamicList(config);

>The _mode_ option defines the selection mode. _'single'_ stands for only one item selected at a time, _'multi'_ for multiple selection and _'toggle'_ to only have one item at a time that you can unselect as well.

>You should provide a _key_ every time your objects have a unique value (such as an id), which speeds up A LOT sorting and filtering of the list as the list relies on this property to compare objects. Otherwise, the list has to compare the entire objects to one another, which makes things slower. This works as an index and it is recommended to use it whenever possible.

>For instance, if your list of objects is a list of users with unique property _id_, you should set your list this way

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

## Templating
>OGX.DynamicList uses [[OGX.Templater|Templater]] to _templatize_ the items of the list. It is recommended you check it out now if you haven't done so yet.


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
    list.findDelete(_PROPERTY_, _VALUE_, _LIMIT_); //Find and delete items
    list.replace(_PROPERTY_, _VALUE_, _NEW_OBJECT_, _RENDER_); //Finds and replace first match
    list.update(_PROPERTY_, _VALUE_, _NEW_OBJECT_, _STRICT_, _RENDER_); //Finds and updates first match with a partial or complete object

>Adding an item at a given position might fail if the list is filtered. This method inserts at . _POSITION_ in the original array which is lost if the list is sorted or filtered.

## Select
    list.select(_PROPERTY_, _VALUE_);
    list.unselect(_PROPERTY_, _VALUE_);
    list.selectIndex(_INDEX_); //In the displayed/filtered list only
    list.unselectIndex(_INDEX_); //In the displayed/filtered list only  
    list.getSelection(); 
    list.resetSelection();

>Matches a property/value pair to select item(s), to select a user based on his id equal to 100, do

    list.select('id', 100);

>Get selected item(s) 

    list.getSelection(); //Return an OGX.list

>Reset the selection of this list (unselect all)

    list.resetSelection();

## Rendering

    list.render(); //Renders the whole list
    list.refresh(); //Re-renders the current selected item (single mode only)

>To update a selected object in the list from a partial object and without rendering the entire list, do

    list.update('id', 1, {name:'Chaddy'});
    list.refresh();

>Which is the same as (in single selection mode)

    list.getSelection()[0].name = 'Chaddy';
    list.refresh();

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

    list.bind(_OBJECT_, _PROPERTY_, _OPTION_, _MODE_);
    list.unbind(_PROPERTY_, _OPTION_);

>In this example, we filter our list by matching the common property _first_name_ via an _input[type=text]_. Every time the user inputs in this field, the list is going to be filtered and rendered

    list.bind('#my_input', 'first_name', null, 'in');

>In this example, we filter our list by matching the common property _price_ via an _input[type=range]_ using the option 'lt' (lesser than) as a price limit

    list.bind('#my_input', 'price', null, 'lt');

>OGX.DynamicList can be bound to another instance of OGX.DynamicList. The second list doesn't have to have the same properties as they can be mapped as follow:

    list.bind(_LIST_, _LOCAL_PROPERTY_, _REMOTE_PROPERTY_, _MODE_);

>In other words, if I want to filter out the objects of _list_1_ by their common property _sex_ by tapping on _list_2_ an object with the matched property _gender_

    list_1.bind(list_2, 'sex', 'gender', 'eq');

>__MODE__ is the comparison mode or the filtering mode. To check out the supported modes, please refer to [[OGX.List|List]] under _Filtering modes_.

## Listening
    list.el.on(
         OGX.DynamicList.SELECT |
         OGX.DynamicList.UNSELECT |
         OGX.DynamicList.RENDER, //Triggered when the list has rendered. Can also be used to track filtering actions
         function(__event, __data){
                //__data is the object if the event is SELECT
    });
 
    list.el.off(
         OGX.DynamicList.SELECT |
         OGX.DynamicList.UNSELECT |
         OGX.DynamicList.RENDER
    );

## Destroying
    list.destroy();
