>_OGX.Iceberg_ represents a single container containing 2 or 3 views. The concept of iceberg comes from the fact that one part of the container is visible but there is more to it like the block of ice floating in the sea. Swiping left or right slides the main view to reveal an "hidden" part of it (via another view).

<p align="center"><img src="https://drive.google.com/uc?id=1cYLddMdwmrQh9YPAiaki6hfSC15xz8gG" style="display:inline-block; margin:auto;"/><p>
<p align="center">Iceberg with 80% left and 150px right</p>

## Stack

> Extends

     Uxi, Touch

## OML

     "[selector]:Iceberg":OBJECT

## Create
     let config = {
          container:_SELECTOR_, 
          left:_WIDTH_ or _OBJECT_, //Optional
          main:_OBJECT_, //Optional
          right:_WIDTH_ or _OBJECT_, //Optional
     };

> As OML node, from an Object extending [[Uxi|Uxi]]

     OGX.OML.render(this, [node]);

> On the fly, from  an Object extending [[Uxi|Uxi]]

     let iceberg = this.create('Iceberg', config);

> Independently
 
     let iceberg = OGX.Object.create('Iceberg', config);

> If you wish to create simple panels and deal with adding content later, simply pass a percentage or a width in pixels -('40%' or '40px') for _left_ or/and _right_. The main prorperty is not required.

      let config = {..., left:'50%', right:'100px'};

> If you wish to create panels and add html content, then _left_ and/or _right_ must be defined as follow:
   
      let config = {..., left:{width:'50%', html:'<span>My Content</span>' ...}};

> If you use HTML templates and your templates are stored in the templater, you can do

      let config = {..., left:{width:'50%', html:OGX.Templater.getTemplate('whatever') ...}};

> If you wish to auto instantiate views within the components, pass the view configuration object for each view instead, such as

     let config = {
          container:_SELECTOR_, 
          left:{width:'50%', name:'MyView', template:'MyTemplate', observe:false},
          main:{name:'SomeView', template:'SomeTemplate', observe:false},
          right:{width:'200px', name:'MyOtherView', html:'<div class="myclass"></div>', observe:false},
          core:app
     };
     let iceberg = new OGX.Iceberg(config);
     
> Note that in this case you will have to pass the instance of the app/core to the component so the app can instantiate views in it.

## Listen
     iceberg.el.on(
          OGX.Iceberg.READY |
          OGX.Iceberg.SWIPE |
          OGX.Iceberg.SWIPE_LEFT |
          OGX.Iceberg.SWIPE_RIGHT, 
          function(__event, __data){
     });

     iceberg.el.off(
          OGX.Iceberg.READY |
          OGX.Iceberg.SWIPE |
          OGX.Iceberg.SWIPE_LEFT |
          OGX.Iceberg.SWIPE_RIGHT
    );

## Destroy

     iceberg.destroy();

> Note that calling destroy will also remove/destroy any view from the app if the component was used to instantiate views.
