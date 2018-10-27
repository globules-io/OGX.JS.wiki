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
               //if your view uses listeners, it's good practice to turn them off at destroy
               this.ux(false);		
	   };	
     };	

     //optional - scope for your view - defaults to public
     OGX.Views.NAME_OF_YOUR_VIEW = {scopes:['public']};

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
          observe:_BOOL_, //If the mutation observe is active for the view
          scroll:_BOOL_, //If the view contains a scroller
          html:_STRING_, //HTML to be rendered in the view
          template:_STRING_, //Name of a template preloaded in OGX.Templater,
          data:* //Data to be passed to the view's constructor
     };

### Scrolling
> If the scroll property is set to true, a [[OGX.Scroller|Scroller]] is automatically created in the view, taking the full height of the view HTML element.

## Get/Set

>Get view on a stage

     let view = app.getView(_STAGE_, _SELECTOR_);

>Get view in a window

     let view = app.getWindowView(_WINDOW_NAME_, _SELECTOR_);

>Check if a stage has a view of a certain class

     let bool = app.hasView(_STAGE_NAME_, _VIEW_CLASS_NAME_);

>Get class of view given a stage and container

     let className = app.getViewClass(_STAGE_NAME_, _SELECTOR_);

## Loader

>You can add a small loader popup in the middle of a view as you need, from within the view

     this.showLoading(_BOOL_, _OBJECT_);

>To display the default loader popup (size and image), do
 
     this.showLoading(true);

>To display the loader popup with a custom image, do
 
     this.showLoading(true, {image:_PATH_TO_FILE_});


>To display a loader popup of a size of 80x50px, do

     this.showLoading(true, {width:80, height:50});

>To hide it once you're done loading stuff

     this.showLoading(false);
     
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

     