>A view in _OGX.JS_ is an interactive object linked to an HTML element (usually - but not limited to - a DIV). It is a controller in the way that it handles users interactions and its own display.

>If you are using the [[CLI|CLI]], you can create a view skeleton by doing

     ogx create view MyView

>If you don't, views must respect a skeleton to function with _Core_ as follow:

## Skeleton

    OGX.Views.NAME_OF_YOUR_VIEW = function(){
          'use strict';
          //mandatory, this extends the base view
          OGX.BaseView.call(this);
          this.constructor = function(){
                
          };

	  //optional - focus the view
	  this.focus = function(){
		//code here is fired when the view is visible (ie. not child of a hidden stage or hidden window)
                //a good practice is to call that.ux(true); here to turn on listeners on focus
	   };

	   //optional - blur the view
	   this.blur = function(){
               //code here is fired when the view becomes invisible (ie. part of a hidding stage or window)
               //a good practice is to call that.ux(false); here to turn off listeners on blur
	   };

	   //optional - turn on off listeners
	   this.ux = function(__bool){
               if(__bool){
		  //code here is fired by the core - this is where to turn on listeners	
		}else{
		  //code here is fired by the core - this is where to turn off listeners	
		}
	   };	
            
           //mandatory
	   this.destroy = function(){
               //code here is fired by the core - destroy everything               
	   };	
     };	

## Instantiate 

>To a stage (current stage)

     app.addToStage(_CONFIG_);

>To a window

     app.addToWindow(_WINDOW_NAME_, _CONFIG_);

### Configuration

> Views require a configuration object such as

     let config = {
          name:_STRING_, //Name of the view
          container:_SELECTOR_, //String
          observe:_BOOL_, //Optional, if the mutation observe is active for the view, defaults to false
          scroll:_BOOL_, ///Optional, if the view contains a scroller, defaults to false
          overlay:_BOOL_, ///Optional, if the view has an overlay at start, defaults to false
          loading:_BOOL_, ///Optional, if the view has a loading at start, defaults to false
          html:_STRING_, //HTML to be rendered in the view OR
          template:_STRING_, //Name of a template preloaded in OGX.Templater,
          css:_STRING_, //Optional, css class to add to view element,
          id:_STRING_, //Optional, a unique id
          data:* //Data to be passed to the view's constructor
     };

### CSS

> Quick note on the _css_ property here. If your view is going to be instanced into a component, such as a [[OGX.Scroller|Scroller]] (if your view has _scroll:true_), or if you instantiate it within a component such as [[OGX.ViewSwiper|ViewSwiper]], it is recommended to not add additional css classes that change the _display_ so the components don't break.

### id

> By default, if no _id_ is set in the config, _OGX.JS_ will generate a pseudo unique id and add it to the view's HTML element as _data-ogx-id_. You can however force an _id_ for a _view_ by setting it in the _config_. If your _id_ starts with _#_ (i.e #mydiv), in this case, the HTML element will get the _id_ attribute set to your id, (i.e id="mydiv"). Keep this in mind when binding forms and fields that require a unique selector, or if you want your dynamic views to have a specific id.

### Scrolling
> If the scroll property is set to true, a [[OGX.Scroller|Scroller]] is automatically created in the view, taking the full height of the view HTML element.

## Get/Set

> Get view on a stage. If _stage_ is not specified, the stage is the stage in use.

     let view = app.getView(_SELECTOR_, _STAGE_NAME_);

> Get view in a window

     let view = app.getWindowView(_WINDOW_NAME_, _SELECTOR_);

> Check if a stage has a view of a certain _view_ class. If _stage_ is not specified, the stage is the stage in use.

     let bool = app.hasView(_VIEW_NAME_, _STAGE_NAME_);

> Get views by name. If limit is set to 1, a view is returned other wise an array of views. Stage is optional, defaults to current stage

     let res = app.getViewByName(_VIEW_NAME_, _LIMIT_, _STAGE_NAME_);

> Get class of view given a stage and container

     let className = app.getViewClass(_STAGE_NAME_, _SELECTOR_);

> Get unique id of current view, from the view
 
     let id = this._uid();

## Loader

>You can add a small loader popup in the middle of a view as you need, from within the view

     this.addLoading(_OBJECT_);

>To display the default loader popup (size and image), do
 
     this.addLoading();

>To display the loader popup with a custom image, do
 
     this.addLoading({image:_PATH_TO_FILE_});


>To display a loader popup of a size of 80x50px, do

     this.addLoading({width:80, height:50});

>To hide it once you're done loading stuff

     this.removeLoading();
     
> Note that the configuration is merged with the default one.

## Custom Events
 
>It is possible to use custom event to dispatch from the HTML element linked to the view respecting this format:

     OGX.Views.NAME_OF_YOUR_VIEW.NAME_OF_YOUR_EVENT = 'nameOfYourViewNameOfYourEvent';

>In the following example, we create a custom event 'OBJECT_UPDATED' to be dispatched by our view _MyView_. It could be used, for instance, to broadcast that an object has been updated from this view, and as a result be handled by a main controller, such as a stage.
  
     OGX.Views.MyView.OBJECT_UPDATED = 'myViewObjectUpdated';

>Trigger this event from within the view by doing

     this.el.trigger(OGX.Views.MyView.OBJECT_UPDATED, {some_property:'some value'});

>Listen to this event from within its stage

     this.el.on(OGX.Views.MyView.OBJECT_UPDATED, function(__event, __object){
          //__object is {some_property:'some value'}
     });

     