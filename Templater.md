>_OGX.JS_ contains its own templating engine, _OGX.Templater_ crafted into a separate component that is used by more than one component ([[OGX.DynamicList|DynamicList]], [[OGX.GroupedList|GroupedList]]...). It is recommended to add it to your app. It can also be used on demand to render _templatized_ objects. 

>Consider the following list of objects

     let array = [{age:20, age_hidden:false, name:'Paul', home:{state:'ON'}}, {age:50, age_hidden:true, name:'Gillian', home:{state:'BC'}}}, ...];

## Templating an object

     let html = OGX.Templater.make(_STRING_, _OBJECT_);

> Since `1.8.0` the `templatize` has been deprecated and replaced by `make`

## Simple echo

>To simply output the value of a property, do 

     {{$property}}

>so, to replace the properties in a template with the actual values of an object, do

     let template = '<span>{{$name}}</span><span>{{$age}}</span><span>{{$home.state}}</span>';
     let html = OGX.Templater.make(template, array[0]);
     //<span>Paul</span><span>20</span><span>ON</span>


## Templating operations

>OGX.JS templating system supports operations such as
     
     let template = ' {{calc $age>30?$css="grey":$css="blue"}}<div class="user {{$css}}"><span class="age">{{$age}}</span></div>';

> The calc operator works this way

      {{calc expression}}

> For instance

      {{calc $age>30?$css="grey":$css="blue"}}

> means if the _age_ property of the object is bigger than 30, set (or create) a property _css_ on my object and give it a value of _"grey"_. Then add the value of the property _css_ inside the class attribute. Which would give, once the object is _templatized_:

     let html = OGX.Templater.make(template, array[0]); 
     //<div class="user blue"><span class="age">20</span></div>;

     let html = OGX.Templater.make(template, array[0]); 
     //<div class="user grey"><span class="age">50</span></div>;

> In the following example, we create a new property _dage_ that takes and displays the value of the property _age_ if the property _age_hidden_ is not set to true.

     let template = '<span class="name">{{$name}}</span><span class="age">{{calc $age_hidden===true?$dage="":$dage=$age}}{{$dage}}</span>';

     let html = OGX.Templater.make(template, array[0]); 
     //<span class="name">Paul</span><span class="age">20</span>

     let html = OGX.Templater.make(template, array[1]); 
     //<span class="name">Gillian</span><span class="age"></span>

> Note that in this case, we create a new property _dage_ onto our original object. If you wish to keep your original object intact, use @ (see _Using $ vs @_ bellow)

>It is also possible to use custom functions within a template to extend the data manipulation capabilities of the component. Consider the following function to add decimal to a number

     function addDec(__num){
          return parseFloat(Math.round(__num*100)/100).toFixed(2);
     }

>To apply this function inside a template (to add decimals to a common property)
 

     let array = [{price:10}];
     let template = '<span class="price">{{calc $price=addDec($price)}}{{$$price}}</span>';

>Would result in

     <span class="price">$10.00</span>

### Using `$` vs `@` 

> _OGX.Templater_ allows to create on the fly some properties as a result of a _calc_ operation, but there is a difference between _$_ and _@_: 

> _$_ means that the property will be set over the original object that you pass, but _@_ will be set over a temporary object, only used for calculations and display.

> Consider the following _calc_ operation where we'd like to hide the display of the age of a person if it's higher than 30, but we do not want to alter our source object and overwrite the property, instead, we want to use a temporary object to store the calculated value.

     {{calc $age>30?@age='':@age=$age}}

> Here we have set over a temporary object, the property age using _@_. This means that we will be echoing this temporary property instead of the real property of the object, by doing

     {{@age}}

### Using `#`

> You can also reference global variables, in the case, you must put _#_ in front of your object. For instance, if you have a globally declared _user_, and want to output _first_name_, you would do

    {{#user.first_name}}

### (Not) Using `&`

> It's very important to note that variable starting with `&` are reserved by `OML` to point to a previous object of the tree. Therefor it does not work inside a template.   

## Loops

> _OGX.Templater_ supports loops based on a property of type array. Please consider the following dataset.

     let array = [{name:'blue', colors:['#0000FF', '#0011FF', '#0022FF']}, {name:'red', colors:['#FF0000', '#FF0011', '#FF0022']}];

> Consider the following template

      let template = '<span>{{$name}}</span><ul>{{loop $colors <li style="background-color:$colors.$"></li>)$</ul>';

> The loop operator works this way

      {{loop array_to_loop_on template_to_use}}

> The resulting html is the following

      <span>blue</span><ul><li style="background-color:#0000FF"></li><li style="background-color:#0011FF"></li><li style="background-color:#0022FF"></li></ul><span>red</span><ul><li style="background-color:#FF0000"></li><li style="background-color:#FF0011"></li><li style="background-color:#FF0022"></li></ul>

_$colors.$_ means value of the current position in the loop of the color property (array[i].colors[j])    

> _OGX.Templater_ also supports loops based on a property of an object inside an array. Please consider the following dataset

      let array = [
           {name:'Lemon', images:[{src:'a.jpg', width:100, height:100}, {src:'b.jpg', width:100, height:100}]},
           {name:'Orange', images:[{src:'c.jpg', width:100, height:100}]},
           {name:'Apple', images:[]}
      ]

> Consider the following template

      let template = '<span>{{$name}}</span><ul>{{loop $images <li><img src="$images.$.src" width="$images.$.width" height="$images.$.height"></li>}}</ul>';

> So by doing 

      {{loop $images <li><img src="$images.$.src" width="$images.$.width" height="$images.$.height"></li>}}

> We are looping on the array _images_ of the object and for each image, we add the markup while replacing the corresponding values.

     <img src="$images.$.src" width="$images.$.width" height="$images.$.height"> 

>The final HTML look like (if  you _templatize_ every object of the array)

     <span>Lemon</span><ul><li><img src="a.jpg" width="100" height="100"></li><li><img src="b.jpg" width="100" height="100"></li></ul><span>Orange</span><ul><li><img src="c.jpg" width="100" height="100"></ul><span>Apple</span><ul></ul>

> Operations can be inserted anywhere within a template, they are removed from the template once processed. But the loop operators will generate the sub template in its place.

## Templating recursive

> Starting at version `1.17.0`, you can compose the inner html of a template with another template while using another object, using `OSE`

     {{template STRING|VARIABLE PATH_TO_OBJECT}}
     {{template $type $sub_object}}
     {{template article #article}}
     

## Templating a JSON document

> Starting at version `1.8.2` it is also possible to replace variables and objects inside a JSON object. The only supported operator is `$`

      OGX.Templater.jmake(JSON_OBJECT, OBJECT);


## Debugging

> _OGX.Templater_ `make` method accepts a third parameter that is set to false by default. If you set it to true, the templater will not remove failed echos, failed operations and failed loops.

## Preloading and Storing

You can also preload your HTML templates and get them as you need. All templates must be stored by name such as

     OGX.Templater.loadTemplates([{name:'templateA', file:'/path/to/fileA.html'}, {name:'templateB', file:'/path/to/fileB.html'}]);

And you can listen for loaded templates one by one

     $(document).on(OGX.Templater.TEMPLATE_LOADED, function(__event, __object){
          //__object.name = name of the template
          //__object.html = html as string
     });

Or when they're all loaded

      $(document).on(OGX.Templater.TEMPLATES_LOADED, function(__event){
           //Simple event, no data
      });

You can also use a callback instead of an event, such as

     OGX.Templater.loadTemplates([{name:'templateA', file:'/path/to/fileA.html'}, {name:'templateB', file:'/path/to/fileB.html'}], onTemplatesLoaded);

     function onTemplatesLoaded(){
           //console.log('all loaded!');
     }

Since `1.8.0`, To retrieve a template (as HTML string), do

     let template = OGX.Templater.get(__name);

Prior to `1.8.0` (**deprecated**)

     let template = OGX.Templater.getTemplate(__name);

