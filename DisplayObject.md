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