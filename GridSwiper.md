> GridSwiper is a dual axis infinite (or limited to depth.x/depth.y) swiper. This component re-uses its 5 grid cells rendered in a star pattern and moves them around depending on the direction of the swipe for performance rendering in mind, just like a tile engine.

> GridSwiper can render content in its virtual grid based on a map (and limited to that map's depth/size), or based on content added every time a swipe has completed.

> _**This component is still alpha**_

## Instantiate

     let config = {
          container:_SELECTOR_, //Required, the HTML element         
          map:_ARRAY_ //Required,
          start:_POINT_, //Optional, a 2D point coordinates of the grid cell to show at start, defaults to center of map
          depth:_OBJECT_ //Optional, a 2D point expressing the depth over 2 axis,
          chromeos:_BOOL_ //Optional, set to true if used on ChromeOS app
     };
     let swiper = new OGX.Gridswiper(config);


### Map

> In order to tell the component what to render at start and then what to render as the end user swipes the grid, you need to work with a map. **A map must be at least a simple array with a length of 3**.

> If you simply want to swipe between 2 panels or views, check out [[OGX.ViewSwiper|ViewSwiper]]

> If a simple array is passed (1 dimension), then the depth.y (or the numbers of rows of the grid) is set to 0, meaning, no vertical swipe allowed. Upon start, the component would display _content B_ and would only allow one swipe right or left.

     let config = {..., map:['content A', 'content B', 'content C']};

> If a 2D array is passed then the depth restriction is based on the length of the series around its starting point. In other words, the component will display _content BB_ upon start, a swipe down would display _content BA_ and disable further swiping down. Then swiping right would display _content AA_ and disable further swiping right.

     let config = {..., map:[
          ['content AA', 'content BA', 'content CA'],
          ['content AB', 'content BB', 'content CB'],
          ['content AC', 'content BC', 'content CC'],
     ]};

> If you want to work in a true unlimited grid without passing all of the content in a map, you can add content on the fly. For instance, you could be using this component to render an unlimited amount of cells, based on time, past and future. In this case, you would need to only pass a simple array of a length of 3 at start, and then as the user swipes, add content to the cells surrounding the currently displayed cell.

     swiper.el.on(OGX.GridSwiper.SWIPE_RIGHT, function(__e, __coordinates){
           //__coordinates is an object representing the current cell, ex: {x:-1, y:0}   
           //set some content for the cell on the left
           swiper.setContent({x:-2, y:0}, 'some html content');    
     });

> Understand that **you are passing content that is not yet visible**, around the visible cell, based on the direction of a swipe.

#### Views

> You can of course use _views_ instead of html content. In this case, the views will receive a call to their focus/blur method depending on their individual position. If a view, due to the result of a swipe, is not displayed anymore, it will receive a call to its blur method. If the view if outside of the surroundings of the displayed cell, that view will get destroyed.

> If you are using _views_, your map would look like this

     {..., map:[
          {name:'MyView', template:'MyTemplate', data:SomeDataA}, 
          {name:'MyView', template:'MyTemplate', data:SomeDataB}, 
          {name:'OtherView', template:'OtherTemplate', data:SomeData}
     ]};

## Events

     OGX.GridSwiper.SWIPE_RIGHT
     OGX.GridSwiper.SWIPE_LEFT
     OGX.GridSwiper.SWIPE_UP
     OGX.GridSwiper.SWIPE_DOWN

## Enable/Disable

     swiper.enable();
     swiper.disable();

## Destroy
 
     swiper.destroy();




