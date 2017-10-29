# ResponsiveGraphics

>OGX.JS has its own responsive graphics engine so there is no need to use a third party plugin or library. It handles following a set of pre-defined rules, the resizing and positioning of graphics elements such as images and videos. It offers targeted re-rendering to minimize the overhead that resizing many elements at the same time produce.

>One important thing to remember is that images and videos must be created using their native resolution such as

      <img src="img/my_image.png" width="300" height="500" class="_RESPONSIVE_MODE_">

>Videos must follow the same rules, such as

      <video src="video/myvideo.webm" width="1920" height="1200" class="_RESPONSIVE_MODE_">

>OGX.JS Responsive Graphics Engine offers different responsive modes under the form of a CSS class

     .ogx_image_cover
     .ogx_image_fit
     .ogx_image_scale
     .ogx_image_resp
     .ogx_video
     .ogx_video_poster
     .ogx_video_resp
     

