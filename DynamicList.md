(WIP)
# DynamicList
>OGX.DynamicList as its name indicates, is an object to display and manipulate lists of objects based on a template.

>OGX.DynamicList requires [[OGX.Templater|Templater]].

## Instantiate
    let config = {
        container:_SELECTOR_,  //mandatory
        template:_TEMPLATE_,  //mandatory
        mode:'single|multi|toggle',  //optional, defaults to 'single'
        trigger:true|false,  //optional, triggers on rendering, defaults to false
        key:'_UNIQUE_OBJ_KEY_'  //optional but recommended
    };
    let list = new OGX.DynamicList(config);

>You should provide a _key_ every time your objects have a unique id, which speeds up A LOT sorting and filtering of the list as the list relies on this property to compare objects. Otherwise, the list has to compare the entire objects to one another, which makes things slower. This works as an index and it is recommended to use it whenever possible.

>For instance, if your list of objects is a list of users with unique property _id_, you should set your list this way

     key:'id'


## Get/Set
    list.setList(_ARRAY_); OR config.list = _ARRAY_
    let array = list.getList();

## Enable/Disable
    list.enable();
    list.disable();

## Templating
### Simple template
    let template = '<span>$name</span><span>$age</span>';

>You must name your local object properties starting with _$_. Parenthesis _$()_ are reserved for operations 

### Template operations

OGX.JS templating system supports operations such as
     
     let template = '<div class="user $(@age>30?@css="grey":@css="blue")$css"><span class="age">$age</span></div>';

>_$(@age>30?@css="grey":@css="blue")_ means if the _age_ property of the object is bigger than 30, set (or create) a property _css_ on my object and give it a value of _"grey"_. Then add the value of the property _css_ inside the class attribute. Which would give, if obj.age = 40, once the object is _templatized_:
    
     '<div class="user grey"><span class="age">40</span></div>';

>In the following example, we create a new property _dage_ that takes and displays the value of the property _age_ if the property _age_hidden_ is not set to true.

     let template = '<span class="name">$name</span><span class="age">$(@age_hidden===true?@dage="":@dage=", "+@age)$dage</span>';

>Which outputs

     '<span class="name">John</span><span class="age">30</span>';

>or

      '<span class="name">John</span><span class="age"></span>';

>depending if the property _age_hidden_ is set to true or false in this user


## Sort
    list.order(_PROPERTY_, _WAY_);

>To sort a list of objects on their common property _first_name_ ascending do

    list.order('fist_name', 1);

>To sort a list of objects on their common property _age_ descending do

    list.order('age', -1);


## Add/remove
    list.insert(_OBJECT_, _INDEX_); //If index is not specified, the object will be added at the end of the list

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

    list.getSelection();

>Reset the selection of this list (unselect all)

    list.resetSelection();

>_getSelectedItems_ is only valid if the list _mode_ is set to '_multi_'

## Updating

    list.updateItem(_PROPERTY_, _VALUE_, _NEW_OBJECT_);

>updateItem looks for a matching property/value pair, replaces the object by a new object and re-renders it

    list.updateSelectedItem(_OBJECT_);
    list.updateSelectedItems(_ARRAY_OF_OBJECTS_);

>Both methods are almost identical, the plural one is to be used if the _mode_ of the list is set to _'multi'_. _updateSelectedItems_ uses the _key_ parameter to compare objects. In this case, if the _key_ parameter is not used, the objects must be in the same order as the selection.

## Rendering

> Re-renders the selected item(s)

    list.renderSelectedItem();
    list.renderSelectedItems();

> Re-renders the whole list (considers filtering and sorting)

    list.renderList();

## Binding/Filtering
>OGX.DynamicList can be bound to other elements that can control the filtering of the list. Tt is possible to bind a common property of the objects of a list, to another HTML element or OGX.JS component.

    list.bind(_OBJECT_, _PROPERTY_, _OPTION_, _MODE_);
    list.unbind(_PROPERTY_, _OPTION_);

>In this example, we filter our list by matching the common property _first_name_ via an _input[type=text]_. Every time the user inputs in this field, the list is going to be filtered and rendered

    list.bind('#my_input', 'first_name', null, 'include');

>In this example, we filter our list by matching the common property _price_ via an _input[type=range]_ using the option 'max' as a price limit

    list.bind('#my_input', 'price', null, 'max');

>OGX.DynamicList can be bound to another instance of OGX.DynamicList. The second list doesn't have to have the same properties as they can be mapped as follow:

    list.bind(_LIST_, _LOCAL_PROPERTY_, _REMOTE_PROPERTY_, _MODE_);

>In other words, if I want to filter out the objects of _list_1_ by their common property _sex_ by tapping on _list_2_ an object with the matched property _gender_

    list_1.bind(list_2, 'sex', 'gender');

>Passing no mode means _strict_. Multi filters can be used on the same list, one filter per property. Here are the supported modes

     min  //Numbers only
     max  //Numbers only
     include //String comparison
     exclude //String comparison
     from //Date comparison
     to //Date comparison
     strict //Defaults, any type, must match 100%

## Listening
    list.el.on(_EVENT_, _FUNCTION_);
    list.el.off(_EVENT_);

## Destroying
    list.destroy();
