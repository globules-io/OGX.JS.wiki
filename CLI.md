> OGX.JS comes with a CLI to facilitate the creation of files and the preparation for debug or release builds (Windows only).

> Available commands

     ogx help _COMMAND_ //Display help for a specific command
     ogx create view _VIEW_NAME_  //creates a view skeleton
     ogx create router _ROUTER_NAME_ //creates a router skeleton
     ogx create template _TEMPLATE_NAME_ //creates an empty file
     ogx create controller _CONTROLLER_NAME_ //creates a controller skeleton
     ogx compress //Compresses all JavaScript files into a minified file
     ogx restore //Restores files from compress
     ogx build debug //Build debug app
     ogx build release //Build release app
     ogx deploy //Deploy to adb device