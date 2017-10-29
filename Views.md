# Views

## Skeleton

    OGX.Views.prototype.NAME_OF_YOUR_VIEW = function(){
	   'use strict';
	    var that = this;	
	
        //mandatory
	    this.constructor = function(){
            //optional - stop watching this view rendering
	        this.observe(false);	
                //code is fired once the instance is ready	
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

      //mandatory - scope for your view
      OGX.Views.NAME_OF_YOUR_VIEW = {scopes:['public']};

## Custom Events