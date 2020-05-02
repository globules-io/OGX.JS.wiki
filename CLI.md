### The CLI has moved!
> The CLI is now available for all platform via npm/node.js, and has its own [repo](https://github.com/globules-io/OGX.CLI) now, check out the [wiki](https://github.com/globules-io/OGX.CLI/wiki)

> OGX.JS comes with a CLI to facilitate the creation of files and the preparation for debug or release builds (Windows only). 

> Available commands

     ogx help _COMMAND_ //Display help for a specific command
     ogx init //Creates the default files/structure
     ogx key //Generates Android publishing key
     ogx csr //Generates iOS CSR
     ogx images //Lists images in the www as a JSON array
     ogx create view _VIEW_NAME_  //creates a view skeleton
     ogx create controller _CONTROLLER_NAME_ //creates a controller skeleton
     ogx create template _TEMPLATE_NAME_ //creates an empty file
     ogx compress //Compresses all JavaScript files into a minified file
     ogx restore //Restores files from compress
     ogx build debug //Build debug app
     ogx build release //Build release app
     ogx test //Build and deploy debug app to adb device
     ogx deploy //Deploy to adb device
     ogx version //CLI version

> The key command requires keytool, the csr tool requires openssl

> The build and test commands are only valid for a [Cordova](http://http://cordova.apache.org) project.

> The compress and restore commands require npm/node.js and uglify-folder.

* to do: fix Windows CLI deploy + doc
* to do: CLI for MacOS
* note : CLI not pushed