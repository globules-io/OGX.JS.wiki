# ResponsiveGraphics

>OGX.JS has its own responsive graphics engine so there is no need to use a third party plugin or library. It handles following a set of pre-defined rules, the resizing and positioning of graphics elements such as images and videos. It offers targeted re-rendering to minimize the overhead that resizing many elements at the same time produce.

>One important thing to remember is that images and videos must be created using their native resolution such as

      <img src="img/my_image.png" width="300" height="500" class="_RESPONSIVE_MODE_">

>Videos must follow the same rules, such as

      <video src="video/myvideo.webm" width="1920" height="1200" class="_RESPONSIVE_MODE_">

>OGX.JS Responsive Graphics Engine offers different responsive modes under the form of a CSS class

     .ogx_image_cover //fill on X + Y (full cover) and keep ratio (can get bigger) + center
     .ogx_image_fit  //fill on X and adapt on Y and keep ratio (can get bigger) + center
     .ogx_image_scale  //fill on X and keep ratio (can get bigger) + no center
     .ogx_image_resp /fill on X and keep ratio (stops at max size) + no center 
     .ogx_video  //always display the whole video in container, keep aspect ratio, not centered (scale from left)
     .ogx_video_poster  //always display the whole video in container, keep aspect ratio, centered
     .ogx_video_resp  //fill X & Y + keep aspect ratio + center on Y	
     

