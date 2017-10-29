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
    list.bind(_OBJECT_, _PROPERTY_, _OPTION_, _MODE_);
    list.unbind(_PROPERTY_, _OPTION_);
### Listening
    list.el.on(_EVENT_, _FUNCTION_);
    list.el.off(_EVENT_);
### Destroying
    list.destroy();
