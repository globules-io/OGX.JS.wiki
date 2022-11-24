## Welcome

> To get started with OGX.JS, I recommend you to clone the [demo repo](https://github.com/globules-io/OGX.Demo) to get a first look and explore.

> You can also watch our video tutorial via our [YouTube channel](https://www.youtube.com/channel/UCs0FYA68fXriJ1vN6-Lz1Rg) (content coming) and clone the [tutorial repo](https://github.com/globules-io/OGX.Tutorials).

> You should also check out the [CLI](https://github.com/globules-io/OGX.JS/wiki/CLI) 

## Setup
> To install the whole framework including the CLI (recommended), do

     npm init
     npm install @globules-io/ogx.cli -g

> To install the framework only

     npm init
     npm install @globules-io/ogx.js

> `npm init` is only required for a new installation/project

> Install / update framework from CLI

     ogx update --force

## Themes

> OGX.JS supports themes (dark & light mode) and comes with a basic skin `io-globules-ogx`. You can explore and clone other themes in the repo dedicated to them [here](https://github.com/globules-io/OGX.Themes).

## Configuration

> The `app.json` is the configuration of your application. You can leverage the power of [OML](https://github.com/globules-io/OGX.JS/wiki/OML) to prepare interfaces for you and to create as many objects that you want (at start). You can always create more objects at runtime.

> The routing node of the `app.json` file is the routing for the entire application. It can also be modified at runtime.

## Understading OGX.JS
> It claims to be as abstract, at its core, as possible. The goal of this framework is the ability to render a tree of information mapped with a tree of objects, that displays and controls any node of the tree of information.

> It is highly recommended to read about [OML](https://github.com/globules-io/OGX.JS/wiki/OML) and [OSE](https://github.com/globules-io/OGX.JS/wiki/OSE) to grasp what this framework can do, which as an essential read to understand how to write a tree of objects and mapping data to it.

> Now, in practical terms, it means that you write a JSON document that handles the navigation, the views and their respective elements, so you can make apps.

## Cordova

> > OGX.JS can also be used with Cordova to create mobile applications. Here's how to setup your project

>Install OGX.JS CLI globally

     npm install @globules-io/ogx.cli -g

> Install Cordova globally

     npm install cordova -g

> Create Cordova app

     cordova create MyApp

> Move into root of app

     cd myapp

> Remove `www/index.html`

> Install OGX

     ogx update --force

> Create default folders
 
     ogx init


## Neutralino

> OGX.JS can also be used with [NeutralinoJS](https://github.com/neutralinojs/neutralinojs) to create desktop applications. Here's how to setup your project

>Install OGX.JS CLI globally

     npm install @globules-io/ogx.cli -g

> Install Neutralino globally

     npm install @neutralinojs/neu -g

> Create Neutralino app
     
     neu create myapp

> Move into root of app

     cd myapp

> Create symlink between `www` and `resources`, using Windows 10+

     mklink /D www resources

> Move neutralino.js inside `www/js/lib/neutralino` and relink it in your index.html

     <script type="application/javascript" src="js/lib/neutralino/neutralino.js"></script>

> Init package

     npm init

> Install OGX

     ogx update --force

> Create default folders
 
     ogx init