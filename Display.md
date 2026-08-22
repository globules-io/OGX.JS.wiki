> `Display` is a component used by many classes, including [[DynamicList|DynamicList]], [[Roulette|Roulette]] (...) that is used to compute the rendering of an object. It requires [[Templater|Templater]].

## Single Display

> By default, components that use a _Display_, will convert any standard configuration object (coming from a JSON configuration for instance) to a Display. For instance, if you use a _DynamicList_ and pass it a standard object for the configuration of the display, _DynamicList_ will automatically convert it to a _Display_.

> The structure of the Display goes as follow:

     {
          template: _STRING_ or _OBJECT_ or false, //Optional, defaults to false
          html: _STRING_ or false, //Optional, defaults to false,
          oml: _OML_ //Optional, the oml for a placeholder, defaults to false,
          css: _STRING_ or _OBJECT_ or false, //Optional, defaults to false,      
          style: _FUNCTION_ or false  //Optional, defaults to false    
     }

## Templates

> By logic, template supersedes html as it would make no sense to set the display markup twice. If template is set to a string, such as

      {
          template:'MyTemplate'
      }

> The value can also be defined as an OSE script (`function`, `method`, `uxi`, ...), here we get the template name by passing the item to a global function

      {
          template:'{{function myGlobalFunction }}'
      }

> You can also use inline functions

      {
          template:'{{function if($color === 'red'){return 'RedTemplate';} return 'BlueTemplate'; }}'
      }

> Then the _Display_ will fetch the template named 'MyTemplate' in [[Templater|Templater]]. Now, if the template is set to be bound to a property of an object, in this case, _template_ expects the following format

      {
          template:{
               bind:_PROPERTY_
          }
      }

> Starting at version `1.56.0`, the value of a template can be passed into the object (instead of string) as string or function. If you use a function, is should be globally available and return a string for value.

      {
          template:{
               value: 'myTemplate'
               //or
               value: myGlobalFunction
          }
      }
       

> This tells the _Display_ to use a specific template stored in _Templater_, and that the name of the template will be found in the value of the property of the object.

> For instance, if we have a list of object, and each object has a _type_ property, and that we base the name of the template to use over this property (provided each template is already stored in the templater), our configuration would look like this

     let list = [{name:'Hammer', type:'tool'}, {name:'Banana', type:'fruit'}];
     let config = {
          template:{
               bind:'type'
          }
     }

> You can also use an OSE expresion/script for the bind. In this case, if the `name` of the object is `invoice`, the bound property of the object will be `type` else it will be `category`

    template:{
        bind:'{{ function if($name === 'invoice'){ return 'type';}  return 'category';} }}'
    }

### HTML

> If you'd rather use the same HTML markup for every item and not store anything in the templater, you can use the _html_ property instead, such as

     {...,
          html:'<span class="name">{{$name}}</span>'
     }

> If you wish to know more about how to create dynamic markup, check out the page dedicated to [[Templater|Templater]]

### CSS

> Some components also offer to add a css class to the HTML markup representing each object. It works the exact same way as the _template_ property, in the sense that you can use a _string_ as the class

     {
          css:'classA classB'
  
     }

> or you can bind the css class to a property of the object


      {
          css:{
               bind:_PROPERTY_,
               value:_STRING_
               add:_STRING_ or _FUNCTION_,
               remove:_STRING_
          }
      }

### Style `1.56.0+`
> Inline style can also be forced using the `style` property. Note that it has very limited support because most components have their own mechanism to use inline style to control their elements. Use `css` instead.

      {
           style: (__item) => {
                 //return a string to overwrite the style attribute based on the item
                 return 'color:' + __item.color;
           }
      }

### OML

> If you need to render a more complex object via a display (like in the case of a [[DynamicList|DynamicList]] that would render different objects per item), you can use the `oml` property.

     ...,
     oml:{
           "default:Carousel':{
                ...
           }
      }

## Multiple Displays

> You can also set multiple displays and get the display to use for a given item, by biding the display to a property of the item. In the following configuration, we set multiple displays and we bind a property named `type` to the display to use. If the item is of type `post` for instance, then this item must be rendered using `displays.post`
   
    display:{
        bind: 'type'
    },
    displays:{
        post: {oml : ...}
        comment: {template: ...}
    }

## Mapping (`1.48.0+`)
> You can also set a mapping object (of mapped values) when using `bind` (`css`, `oml`, `template` supported)

      //bound object (from a list)
      {_id:'some_id', type : 'car', brand: 'Ford', ...}

      //display config
      { 
           display: {
              css: {bind: 'type',  mapping: {car: 'auto'}}
              template : {bind: 'brand', mapping: {Ford: 'pickup'}} 
           }          
      }      

      //returns css class
      'auto'

      //returns HTML template content (templatized) from file named
      'template.pickup.html'  





