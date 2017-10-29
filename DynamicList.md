# DynamicList
OGX.DynamicList as its name indicates, is an object to display and manipulate lists of objects based on a template.

### instancing
    let config = {container:'#myDIV', template:'<span>$name</span>'};
    let list = new OGX.DynamicList(config);
### Get/Set
    list.setList(_ARRAY_); **OR** config.list = _ARRAY_
    let array = list.getList();
### Templating
#### Simple template
    let template = '<span>$name</span><span>$age</span>';
#### Template operations
    let template = '<span>$name</span><span>$(@gender==='female'?@dage='':@dage=@age)$dage</span>';
### Sorting
    list.sort(_PROPERTY_, _WAY_);
### Adding
    list.addItem(_OBJ_);
    list.addItemAt(_OBJ_, _POSITION_);
### Selecting
    list.selectItems(_PROPERTY_, _VALUE_);

### Binding
