# Templater

>OGX.JS contains its own templating engine crafted into a separate component that is used by more than one component (OGX.DynamicList, OGX.GroupedList...). It can also be used on demand to render _templatized_ objects.

## Templating an object

     let html = OGX.Templater.templatize(_OBJECT_, _TEMPLATE_);

## Templating operations

>Consider the following list of objects

     let array = [{age:20, name:'Paul'}, {age:50, name:'Gillian'}, ...];

>OGX.JS templating system supports operations such as
     
     let template = '<div class="user $(@age>30?@css="grey":@css="blue")$css"><span class="age">$age</span></div>';

>_$(@age>30?@css="grey":@css="blue")_ means if the _age_ property of the object is bigger than 30, set (or create) a property _css_ on my object and give it a value of _"grey"_. Then add the value of the property _css_ inside the class attribute. Which would give, if obj.age = 40, once the object is _templatized_:
    
     '<div class="user grey"><span class="age">40</span></div>';

>In the following example, we create a new property _dage_ that takes and displays the value of the property _age_ if the property _age_hidden_ is not set to true.

     let template = '<span class="name">$name</span><span class="age">$(@age_hidden===true?@dage="":@dage=", "+@age)$dage</span>';

