Some refactoring is still going on. This guide is also being rewritten. If this message is still up, it is still relevant.

to do : move/merge that to routing page

to do : quick guide with app with 2 screens, 1 window, 1 popup etc to get around the whole thing

> Welcome to this quick start-up guide. Here you will find the base info needed to build your first (basic) app.

# Creating your first app

## Packages

> Go to the [[release page|https://github.com/globules-io/OGX.JS/releases]] and download the latest release. **You only need ogx.min.js**, the rest of the .js files are the components that are already inside ogx.min.js. You will need the css files as well for the components that you will use (at least _ogx.Core.css_). Some components can be used single-handedly out of the framework, hence provided also via their own file.

> Go to [[moment.js|http://momentjs.com]] and download the latest release. Then head over to [[jQuery|https://github.com/jquery/jquery/releases]] and download any of the 3.x releases.

> Inside you root folder (www), create the necessary structure as defined [[here|Structure]]

> Add links to the JavaScript files in the head of your index page and the CSS files that you need.

     <script type="text/javascript" src="js/lib/globules/ogx.min.js"></script>
     <script type="text/javascript" src="js/lib/jquery/jquery.min.js"></script>
     <script type="text/javascript" src="js/lib/momentjs/moment.min.js"></script>

     <link href="css/lib/globules/ogx.Core.css" rel="stylesheet" type="text/css"> 
     <link href="css/lib/globules/ogx.DynamicList.css" rel="stylesheet" type="text/css"> 
     ...

## The app.json configuration file