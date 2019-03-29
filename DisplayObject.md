> _OGX.DisplayObject_ is a component used by many classes, including [[OGX.DisplayList|DisplayList]], [[OGX.DynamicList|DynamicList]], [[OGX.Roulette|Roulette]] (...) that is used to computer the rendering of an object. It requires [[OGX.Templater|Templater]].

> By default, the components that use a _DisplayObject_, will convert any standard object (coming from a JSON configuration for instance) to a DisplayObject. The structure of the _DisplayObject_ goes as follow:

     {
          template:_STRING_ or _OBJECT_ or false, //Optional, defaults to false
          html:_STRING_ or false, //Optional, defaults to false
          css:_STRING_ or _OBJECT_ or false, //Optional, defaults to false
     }

## Templates

> By logic, template supersedes html as it would make no sense to set the display markup twice. If template is set to a string, such as

      {
          template:'MyTemplate'
      }

> Then the _DisplayObject_ will fetch the template named 'MyTemplate' in [[OGX.Templater|Templater]]. Now, if the template is set to be bound to a property of an object, in this case, _template_ expects the following format

      {
          template:{
               bind:_PROPERTY_
          }
      }

> This tells the _DisplayObject_ to use a specific template stored in _OGX.Templater_, and that the name of the template will be found as a property of an object.

> For instance, if we have a list of object, and each object has a _type_ property, and that we base the name of the template to use over this property (provided each template is already stored in the templater), our configuration would look like this

     var list = [{name:'Hammer', type:'tool'}, {name:'Banana', type:'fruit'}];
     var config = {
          template:{
               bind:'type'
          }
     }

## HTML

> If you'd rather use the same HTML markup for every item and not store anything in the templater, you can use the _html_ property instead, such as

     {...,
          html:'<span class="name">{{$name}}</span>'
     }

> If you wish to know more about how to create dynamic markup, check out the page dedicated to [[OGX.Templater|Templater]]

## CSS

> Some components also offer to add a css class to the HTML markup representing each object. It works the exact same way as the _template_ property, in the sense that you can use a _string_ as the class

     {
          css:'classA classB'
  
     }

> or you can bind the css class to a property of the object


     {
          css:{
               bind:_PROPERTY_
          }
      }