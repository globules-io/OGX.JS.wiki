> A stage in OGX.JS represents the first layer upon which you can add windows, overlays, popups and views. It's like a virtual app. An app can contain more than one stage but only one stage is active at a time. Your app doesn't HAVE to use multiple stages, it really depends on your need. Consider using a stage when you want to move the user in another part of the app without losing a prior navigation or interaction leading to this action. 

> For instance, imagine that you are building a social application but you wish to have the messenger part of the app behaving like it is a separate app, without forcing the user to install another app. You can use a second stage here to build a _dual application_ and swap from one stage to the other.

>Stages that are put in the background are offloaded off the screen and most of their components (windows, overlays, popups) are snoozed (in a sleep state) but you can still interact with views.

## Skeleton

> Due to the architecture of the framework, a stage must use the following skeleton.

     OGX.Stages.NAME_OF_YOUR_STAGE = function(){
          'use strict'; 
           OGX.BaseStage.call(this);
        
          this.constructor = function(){	
          };
     };

>It is totally acceptable to add methods and variables to a stage even if it is rarely needed. 

>If you are using the [[CLI|CLI]], you can create a new stage by doing

     ogx create stage MyStage

## Methods

> Add a stage to the app

     app.addStage(_CONFIG_);

> Remove that stage from the app

    app.removeStage(_STAGE_NAME_);

> Use another stage (to add/remove views for instance)

    app.useStage(_STAGE_NAME_);

> Get the current stage (name) in use

    app.getCurrentStage();

> Get the stage instance

    app.getStage(_STAGE_NAME_);

> Snooze a stage (all views, windows of this stage)

    app.snoozeStage(_STAGE_NAME_);

> Wake a stage (all views, windows of this stage)

    app.wakeStage(_STAGE_NAME_);

> Show a stage (and hide the current one if any)

    app.showStage(_STAGE_NAME_, _ANIMATION_);

> Add a view to the stage in use

    app.addToStage(_CONFIG_);

> Remove a view from the stage in use

    app.removeFromStage(_SELECTOR_);
