# DisplayList

>OGX.DisplayList is a component to render list of object in the same fashion than [[OGX.DynamicList|DynamicList]] does but without any methods to manipulate the list other than render it.
OGX.DisplayList uses [[OGX.Templater|Templater]] and is built as a static class/object.

>Consider this markup

     <div id="list"></div>

>To render a list with a template in this element, do

     let array = [{type:'sedan', price:5000}, {type:'coupe', price:10000}, {type:'pickup', price:8000}];
     let template = '<span>$type</span><span>$price</span>';
     OGX.DisplayList.render('#list', array, template);

>To learn more about templating, check out [[OGX.Templater|Templater]]