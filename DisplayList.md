# DisplayList

>OGX.DisplayList is a component to render list of object in the same fashion than [[OGX.DynamicList|DynamicList]] does but without any methods to manipulate the list other than render it.
OGX.DisplayList uses [[OGX.Templater|Templater]] and is built as a static class/object.

>Consider this markup

     <div id="list"></div>

>To render a list with a template in this element, do

     let list = [{type:'sedan', price:5000}, {type:'coupe', price:10000}, {type:'pickup', price:8000}];
     let template = '<span>$type</span><span>$price</span>';
     OGX.DisplayList.render({container:'#list', list:list, template:template});

>The result will be

     <div id="list">
          <div class="ogx_display_list_item"><span>sedan</span><span>5000</span></div>
          <div class="ogx_display_list_item"><span>coupe</span><span>10000</span></div>
          <div class="ogx_display_list_item"><span>pickup</span><span>8000</span></div>
     </div>

>You can also know when the list has render by listening to its container doing

     $('#list').on(OGX.DisplayList.RENDER, function(event){
           //the list has rendered
     });

>To create more complex lists or learn more about templating, check out [[OGX.Templater|Templater]]