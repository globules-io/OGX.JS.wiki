# Quick start up guide (to be continued)

### Page Skeleton
>The following example, despite being for Cordova, could be applicable to any other environment using webview.

     <!DOCTYPE html>
     <html lang="en">
     <head>
     <meta http-equiv="Content-Security-Policy" content="default-src 'self' gap://ready file://* 'unsafe-inline' *; style-src 'self' 'unsafe-inline' *; script-src 'self' 'unsafe-inline' 'unsafe-eval' *; img-src * data:* cdvfile://*;">
     <meta charset="UTF-8">
     <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width, height=device-height">
     <title>App Title</title>
     <script type="text/javascript" src="cordova.js"></script>
     <script type="text/javascript" src="js/lib/jquery/jquery-3.1.1.min.js"></script> 
     <script type="text/javascript" src="js/lib/globules/components/js/ES5/MOBILE/class.MobileCore.min.js"></script>
     <script type="text/javascript" src="js/lib/globules/components/js/ES5/MOBILE/class.MobileBaseStage.min.js"></script>
     <script type="text/javascript" src="js/lib/globules/components/js/ES5/MOBILE/class.MobileBaseView.min.js"></script>
     <script type="text/javascript" src="js/lib/globules/components/js/ES5/MOBILE/class.MobileWindow.min.js"></script>
     <script type="text/javascript" src="js/lib/globules/components/js/ES5/MOBILE/class.MobileScrollContainer.min.js"></script> 
     ... more components as needed
     <script type="text/javascript">
     document.addEventListener('deviceready', onDeviceReady, false);   
     function onDeviceReady(){ 	
        $(document).ready(function(){
            onReady();			
        });
     }   
     </script>

### Stage Skeleton
>For many reasons I'm not going to explain here, every stage needs to respect a format/skeleton to function properly with the core.

     OGX.prototype.NAME_OF_YOUR_STAGE = function(){
         'use strict';
         var that = this;
         this.constructor = function(){	
         };
     };


### View Skeleton
>For many reasons I'm not going to explain here, every view needs to respect a format/skeleton to function properly with the core.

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

### Core Application
>Very basic quick start to be enhanced as I have time. This tutorial will help you create a clone of the Google/Android email client. The result (video) of the app can be seen [here](https://youtu.be/nR2PlGNLZ6E)

>Here we wait for the device to fire its ready event and then initiate jQuery's document ready, to finally initiate the app (it is good practice to hide the splashscreen in the stage's constructor). Once the app is created,  we add a stage object Stage1 (YOUR_STAGE_NAME) as 'stage1' (stage short name) with 'public' scope and a simple html display.

     let app;
     document.addEventListener('deviceready', onDeviceReady, false);
  
     function onDeviceReady(){
          $(document).ready(function(){
               //create app
               app = new OGX.MobileCore({scopes:['public']});                
               app.addStage('stage1', 'Stage1', {scopes:['public'], html:'<div id="email_list"></div>'});
               app.addToStage('#email_list', 'EmailList', {});
           });
      }

>Of course, prior to doing this, we would have created a stage from the stage skeleton and name it Stage1 (OGX.prototype.Stage1). At this point, our stage doesn't need anything so we'll come back to it later. The HTML is rendered as soon as the stage is created. Each stage becomes a super object with inherited properties and methods, so it's best to check out the documentation before adding public methods to a stage (rarely needed).    
   
>Now a stage without at least one view is useless, so we created a DIV '#email_list' where we will display a list of emails. Which brings us to our next step, the view that will hold and control the list. For the list itself, we are going to use the **OGX.MobileList** component, which is a combination of the **OGX.MobileScrollContainer** and **OGX.DynamicList**.     

>Let's create the EmailList view skeleton and keep it super simple for now

     OGX.Views.prototype.EmailList = function(){
         'use strict';
         var that = this;
         var list;
	
         this.constructor = function(){	
              this.observe(false);	
         };	

         this.destroy = function(){	
         };	
     };
     OGX.Views.EmailList = {scopes:['public']};

>The only thing added to the minimal skeleton here is _var list;_ which is going to hold our OGX.MobileList. We kept _this.observe(false);_ because for now, we don't care about listening to some rendering events (when HTML elements are added to the view).



### MobileList Component
>The MobileList component is a powerful object to create, manipulate and display a list of objects integrated into an automatic scroll pane that both works on Android and iOS webviews.
We are going to use this component to display a list of emails coming from an API. Consider the following JSON response:

     {
	success:true, 
	emails:[
		{
			from:{
				first_name:'John',
				last_name:'Cena',
				email:'johnny6969@yahoo.com'
			},
			date:'2017-01-01 08:00:00',
			title:'You gotta check this out',
			preview:'Hey John, you gotta check this video man...',
		 	body:'Hey John, you gotta check this video man it\'s off the hook!! Let me know when you got this I know you\'re going to lose your mind when you see it',
			read:false
		},
		{...},
		{...}
	]
     }

#### Templating
>Now in order to display this array of objects, our list needs a template. Let's go ahead and create a basic template that can display partially the content of the email.

     let template = '<span class="email_date">$date</span><span class="email_from">$from.first_name $from.last_name ($from.email)</span><span class="email_title">$title</span><span class="email_preview">$preview</span>';

>Quick note about templating that doesn't apply to this email app but worth mentioning, OGX.JS templating system supports operations such as
     
     let template = '<div class="user $(@age>30?@css="grey":@css="blue")$css"><span class="age">$age</span></div>';

>_$(@age>30?@css="grey":@css="blue")_ means if the _age_ property of the object is bigger than 30, set (or create) a property _css_ on my object and give it a value of _"grey"_. Then add the value of the property _css_ inside the class attribute. Which would give, if obj.age = 40, once the object is _templatized_:
    
     '<div class="user grey"><span class="age">40</span></div>';

>In the following example, we create a new property _dage_ that takes and displays the value of the property _age_ if the property _age_hidden_ is not set to true.

     let template = '<span class="name">$name</span><span class="age">$(@age_hidden===true?@dage="":@dage=", "+@age)$dage</span>';

>Ok now let's get back to our app. We've now got everything to display our list so let's put it together in the view.

     OGX.Views.prototype.EmailList = function(){
         'use strict';
         var that = this;
         var list;
	
         this.constructor = function(){	
              this.observe(false);
              let template = '<span class="email_date">$date</span><span class="email_from">$from.first_name $from.last_name ($from.email)</span><span class="email_title">$title</span><span class="email_preview">$preview</span>';
              list = new OGX.MobileList({container:'#email_list', template:template});	
               //Here you do your call to your API to get the email list
               //Something along (up to you to handle this)
               MyApiInstance.getEmails(onEmailList);
         };	

         this.destroy = function(){
              //don't forget to destroy the list	
              list.destroy();
         };	
 
         //callback from your API
         function onEmailList(__result){
               if(__result.success){
                     list.getList().setList(__result.emails);
               }
         }
     };
     OGX.Views.EmailList = {scopes:['public']};

>Now that we have our scrolling list of emails displayed, we want to listen to the user interactions and display the actual email entirely. To follow the best practices, we are going to use the _this.ux_ method embedded in the framework, to turn on and off our listening of the user interaction on the list.

>One of the few reserved variables of the view Object is the _this.el_ public variable which holds the _jQueryfied_ element representing the view. The main use is to provide a shortcut to listening and manipulating the DOM.

     this.ux = function(__bool){
          if(__bool){
              //listen to the list for a SELECT event
              list.el.on(OGX.DynamicList.SELECT, function(__event, __data){
                   //__data here is the instance of the email object as it is in the JSON response
              });
          }else{
              list.el.off(OGX.DynamicList.SELECT);
          }
     };

>We also used some statics from OGX.DynamicList as references to the events the list can broadcast. In our piece of code, we implemented listening to a selection event of the list, or in others words, be alerted when the user taps/selects an item of the list.

### Windows
>Now it would be fun to display the content of the selected email without losing our list, so we are going to use a window.
Windows can have any relative sizes, be animated from the top, left, right or bottom, have a top bar with a title and icons and can hold views just like a stage does.

>So let's go ahead and create a window to hold the content of our email when an item is selected.

     //optional - check if the window already exists and remove it - in our case _WINDOW_NAME_ would be _emailWindow_
     if(app.windowExists('WINDOW_NAME')){
          app.removeWindow('WINDOW_NAME');
     }
     
     //create new window passing a name and a config object
     //we want the content of our view to scroll so we pass _scroll:true_
     //we also want "reply" icon in our window
     let win = app.addWindow('WINDOW_NAME', {scroll:true, icons:['img/reply.svg']});	
     
>Just like a stage, a window without a view (padoomtish!) is kind of useless so we need to create a view for the email itself. Before we can pass a view to the window, we need to go create one, using again the same minimal skeleton.

      OGX.Views.prototype.Email = function(){
         'use strict';
         var that = this;
         var config;
	
         this.constructor = function(__config){	
              this.observe(false);
              config = __config;	
         };	

         this.destroy = function(){	
         };	
     };
     OGX.Views.Email = {scopes:['public']};

>Because this view is going to be reused for every email, we need to pass it the actual email data. We use the constructor to pass a _config_ object which will represent that data.

>Now to render the content of the email we also need some HTML where the data is going to be rendered and we have more than one choice available to do that. We can either pass the HTML to be used by the view when we add the view to a stage (like we did with _EmailList_), or we can render the HTML from within the view. We are going to go for the later.

>Let's craft a very basic template that is going to resemble the one we did for the list. As a matter of fact, the templating engine of OGX.JS is held inside OGX.DynamicList and not inside the core.

     let html = '<span class="name">$from.first_name $from.last_name</span>';
     html += '<span class="email">$from.email</span>';
     html += '<span class="date">$date</span>';
     html += '<span class="title">$title</span>';
     html += '<span class="email_body">$body</span>';

>It's time to render the content now, so let's put it all together in our view.

     OGX.Views.prototype.Email = function(){
         'use strict';
         var that = this;
         var config;
	
         this.constructor = function(__config){	
              config = __config;
              let template = '<span class="name">$from.first_name $from.last_name</span>';
              template += '<span class="email">$from.email</span>';
              template += '<span class="date">$date</span>';
              template += '<span class="title">$title</span>';
              template += '<span class="email_body">$body</span>';
	      template += ...
              let html = OGX.DynamicList.templateObject(__config.email, template);
              this.render(html);
         };	

         this.destroy = function(){	
         };	
     };
     OGX.Views.Email = {scopes:['public']};

>Now we can finally use that _Email_ view inside our window, passing a name for the view, the View Object/Class it's going to use from our _SELECT_ event coming from the _EmailList_ view. _EmailList_ now becomes


    OGX.Views.prototype.EmailList = function(){
         'use strict';
         var that = this;
         var list;
	
         this.constructor = function(){	
              this.observe(false);
              let template = '<span class="email_date">$date</span><span class="email_from">$from.first_name $from.last_name ($from.email)</span><span class="email_title">$title</span><span class="email_preview">$preview</span>';
              list = new OGX.MobileList({container:'#email_list', template:template});	
               //pseudo call
               MyApiInstance.getEmails(onEmailList);
         };	

         this.ux = function(__bool){
             if(__bool){
                   list.el.on(OGX.DynamicList.SELECT, function(__event, __data){
                       //__data here is the instance of the email object as it is in the JSON response
                       if(app.windowExists('emailWindow')){
                            app.removeWindow('emailWindow');
                       }
                       app.addWindow('emailWindow', {scroll:true, icons:['img/reply.svg']}; 
                       app.addToWindow('emailWindow', 'Email', {email:__data});
                       app.showWindow('emailWindow', OGX.MobileWindow.ANIM_LEFT);
                   });
            }else{
               list.el.off(OGX.DynamicList.SELECT);
            }
         };

         this.destroy = function(){  
              this.ux(false);            	
              list.destroy();              
         };	
 
         //callback from your API
         function onEmailList(__result){
               if(__result.success){
                     list.getList().setList(__result.emails);
               }
         }
     };
     OGX.Views.EmailList = {scopes:['public']};

>And finally to show the window, we just needed to add _app.showWindow('email', OGX.MobileWindow.ANIM_LEFT);_. Windows are always created and placed outside of their stage. A window must be shown first to be seen, either using an animation or not.
  

### Multiple Stages
>Now that we have our list of emails, our window where we can read the actual email, it would be nice to be able to reply to that email without interrupting our flow, so we are going to use a 2nd stage that will hold our _composer_ view.
It's important to remember that animations are costly and swapping heavy stages can result in poor performances.

>Of course we are going to create a new stage name it Stage2 just like we did for Stage1 and add it to our app. So let's change a bit our first _onReady_ block:

     function onDeviceReady(){
          $(document).ready(function(){
               //create app
               app = new OGX.MobileCore({scopes:['public']});     
               app.addStage('stage1', 'Stage1', {scopes:['public'], html:'<div id="email_list"></div>'}, true);   
               app.addToStage('#email_list', 'EmailList', {});        
               app.addStage('stage2', 'Stage2', {scopes:['public'], html:'<div id="email_composer"></div>'}, false);
               app.useStage('stage2');
               app.addToStage('#email_composer', 'EmailComposer', {});  
               app.useStage('stage1');   
           });
      }

>What happened here is that we added another stage to our app and added a parameter _true|false_ in _addStage_
That parameter sets the stage to visible/usable. Since stage1 is still the usable stage, we have to specify _useStage('stage2')_ before adding a view to it. Then since we are going to keep on working on stage1, we have to turn it back on to 'stage1'.

>Now some methods of the core, you will discover soon enough, require to be passed a stage and some others don't. The reason is simple. You can work on/with a view that is on another stage that is currently _snoozed_ (it is not attached anymore and all its views are blurred). For instance, you can use the method _app.getView(STAGE_NAME, VIEW_ELEMENT)_ to get the view object from another stage. But the method _app.getWindow(WINDOW_NAME)_ does not require a stage for the reason that windows aren't active anymore when a stage is _snoozed_.
Also if you are doing a lot of view manipulation from one stage to the other, you can use the method _useStage_ which tells the core that all upcoming calls to methods that imply a stage without requiring it expressively as parameter, will be affecting the current stage in use/visible.

>To interact with a _snoozed_ stage via core methods not expecting a stage parameter, use _useStage_ as follow:

     app.useStage('stage1');
     app.addToStage('#myDivOnStage1', MyClass, {html:'<p>hello from stage1</p>'});
     app.useStage('stage2');
     app.addToStage('#myDivOnStage2', MyClass, {html:'<p>hello from stage2</p>'});

>Finally, back to what we were doing, to swap from one stage to the other, do

     app.showStage('stage2', OGX.MobileStage.ANIM_SWAP);

>Also you can use (costly)

      app.showStage('stage2', OGX.MobileStage.ANIM_FLIP);

>But this is not going to work yet, we need to create our composer view. So again let's start with the same skeleton. I'm going to go ahead and add a _setEmail_ method to the skeleton to be able to pass it some data without having to destroy/recreate the view. We'll see later what we do with it.

     OGX.Views.prototype.EmailComposer = function(){
         'use strict';
         var that = this;
         var email;
	
         this.constructor = function(){	
              this.observe(false);	
         };

         this.setEmail = function(__email){
             email = __email;
	     };

         this.destroy = function(){	
         };	
     };
     OGX.Views.EmailComposer = {scopes:['public']};

>So before we go further, we need to understand what we need to do in this view. We want to reply to an email so we have to display the sender, the email and an input field for the user to type in his reply. So we will be getting the email data from the interaction on the list, display it in a window then from this window (icon), send the data to the composer, swap stages and display the composer view.

>So the first part is quite simple. To pass the data from the window to the composer view, we can use the core methods _getView_ to retrieve the view then call the setEmail method such as

     app.useStage('stage2');
     let view = app.getView('#email_composer');
     view.setEmail(email);
     app.useStage('stage1');

>Ok so now our _EmailComposer_ view on _stage2_ receives data. We want to display that data so let's change again our _EmailComposer_ class.

    OGX.Views.prototype.EmailComposer = function(){
         'use strict';
         var that = this;
         var template = '<textarea id="reply_body"></textarea><div>$body</div>';
         var email;
	
         this.constructor = function(){	
              this.observe(false);	
         };

         this.setEmail = function(__email){
             email = __email;
             let html = OGX.DynamicList.templateObject(__email, template);
             this.render(html);
	     };

         this.destroy = function(){	
         };	         
     };
     OGX.Views.EmailComposer = {scopes:['public']};

>OK so again, same principle, we embedded the template inside the view, and then when the data is passed to the view, render the view using the _templatized_ object. Now that we have passed the email data to the composer view, let's show it (its stage).

     app.showStage('stage2', OGX.MobileStage.ANIM_SWAP);

>Now there is no need to use the _useStage_ method because the stage becomes automatically active when it is shown.








      

     	





