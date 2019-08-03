> _DisplayList_ is a component to render list of object in the same fashion as [[DynamicList|DynamicList]] does but without any methods to manipulate the list other than to render it.

## Stack

> Extends

      Uxi, Touch

> Requires

      Templater, Scroller

## OML

      "[selector:DisplayList]":OBJECT


> Consider this markup

     <div id="list"></div>

>To render a list with a template in this element, do

     let list = [{type:'sedan', price:5000}, {type:'coupe', price:10000}, {type:'pickup', price:8000}];
     let display = {html:'<span class="item"><span>$type</span><span>$price</span></span>'};

     OGX.DisplayList.render({container:'#list', list:list, display:display});

>The result will be

     <div id="list">
         <span class="item"><span>sedan</span><span>5000</span></span>
         <span class="item"><span>coupe</span><span>10000</span></span>
         <span class="item"><span>pickup</span><span>8000</span></span>
     </div>

>You can also know when the list has render by listening to its container doing

     $('#list').on(OGX.DisplayList.RENDER, function(event){
           //the list has rendered
     });

>To create more complex lists or learn more about templating, check out [[OGX.Templater|Templater]]