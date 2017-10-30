# DynamicList
>OGX.DynamicList as its name indicates, is an object to display and manipulate lists of objects based on a template.

### Instancing
    let config = {
        container:_SELECTOR_,  //mandatory
        template:_TEMPLATE_,  //mandatory
        mode:'single|multi',  //optional, defaults to 'single'
        trigger:true|false,  //optional, defaults to false
        key:'_UNIQUE_OBJ_KEY_'  //optional but recommended
    };
    let list = new OGX.DynamicList(config);

>You should provide a _key_ every time your objects have a unique id, which speeds up A LOT sorting and filtering of the list as the list relies on this property to compare objects. Otherwise, the list has to compare the entire objects to one another, which makes things slower. This works as an index and it is recommended to use it whenever possible.

>For instance, if your list of objects is a list of users with unique property _id_, you should set your list this way

     key:'id'


### Get/Set
    list.setList(_ARRAY_); OR config.list = _ARRAY_
    let array = list.getList();

### Enable/Disable
    list.enable();
    list.disable();

### Templating
#### Simple template
    let template = '<span>$name</span><span>$age</span>';

#### Template operations
    let template = '<span>$name</span><span>$(@gender==='female'?@dage='':@dage=@age)$dage</span>';

### Sorting
    list.sort(_PROPERTY_, _WAY_);

### Adding
    list.addItem(_OBJECT_);
    list.addItemAt(_OBJECT_, _POSITION_);

### Selecting
    list.selectItems(_PROPERTY_, _VALUE_);
    list.getSelectedItem();
    list.getSelectedItems();
    list.resetSelection();

### Removing
    list.removeSelectedItems();
    list.removeItem(_PROPERTY_, _VALUE_);

### Updating
    list.updateItem(_PROPERTY_, _VALUE_, _NEW_OBJECT_);
    list.updateSelectedItem(_OBJECT_);
    list.updateSelectedItems(_ARRAY_OF_OBJECTS_);

### Rendering
    list.renderSelectedItem();
    list.renderSelectedItems();
    list.renderList();

### Binding
>OGX.DynamicList can be bound to other elements that can control the filtering of the list. Tt is possible to bind a common property of the objects of a list, to another HTML element or OGX.JS component.

    list.bind(_OBJECT_, _PROPERTY_, _OPTION_, _MODE_);
    list.unbind(_PROPERTY_, _OPTION_);

>In this example, we filter our list by matching the common property _first_name_ via an _input[type=text]_

    list.bind('#my_input', 'first_name', null, 'include');

>In this example, we filter our list by matching the common property _price_ via an _input[type=range]_ using the option 'max' as a price limit

    list.bind('#my_input', 'price', null, 'max');

>OGX.DynamicList can be bound to another instance of OGX.DynamicList. The second list doesn't have to have the same properties as they can be mapped as follow:

    list.bind(_LIST_, _LOCAL_PROPERTY_, _REMOTE_PROPERTY_, _MODE_);

>In other words, if I want to filter out the objects of _list_1_ by their common property _sex_ by tapping on _list_2_ an object with the matched property _gender_

    list_1.bind(list_2, 'sex', 'gender');

>Passing no mode means match.



### Listening
    list.el.on(_EVENT_, _FUNCTION_);
    list.el.off(_EVENT_);

### Destroying
    list.destroy();
