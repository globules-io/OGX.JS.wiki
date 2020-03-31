## Welcome

> To get started with OGX.JS, I recommend you to clone the [demo repo](https://github.com/globules-io/OGX.Demo) to get a first look and explore.

## Setup

> OGX.JS ecosystem does not require any specific development environment. All you need to start building is a local web server to host your OGX.JS application. Create a virtual host and point the root of the host to the `www` folder of the template. Clone this repo or download it as a `NPM package` by doing

     npm init
     npm i @globules-io/ogx.js

> `npm init` is only required for a new installation/project

## Themes

> OGX.JS supports themes (dark & light mode) and comes with a basic skin `io-globules-ogx`. You can explore and clone other themes in the repo dedicated to them [here](https://github.com/globules-io/OGX.Themes).

## Configuration

> The `app.json` is the configuration of your application. You can leverage the power of [OML](https://github.com/globules-io/OGX.JS/wiki/OML) to prepare interfaces for you and to create as many objects that you want (at start). You can always create more objects at runtime.

> The routing node of the `app.json` file is the routing for the entire application. It can also be modified at runtime.

## Building

> OGX.JS relies on Cordova and Electron to generate binaries.