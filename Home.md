# Welcome to the OGX.JS wiki!

![alt](https://repository-images.githubusercontent.com/76366703/c8e52600-39fa-11eb-8403-16e6472d7c57)

## Concept
> `OGX.JS` (or **OrganixJS**) is a JavaScript framework to rapidly create web, desktop and mobile applications (via webview), built by [[globules.io|https://globules.io]]. It uses some popular builders such as [[Apache Cordova|https://github.com/apache/cordova]] and/or [[Electron|https://github.com/electron/electron]], [[Neutralino|https://github.com/neutralinojs/neutralinojs]] or any other platform using a webview, to generate applications for **Android**, **iOS**, **Windows**, **MacOS** and **Linux** with a single code base.
  
> `OGX.JS` is [stage](https://github.com/globules-io/OGX.JS/wiki/Stage) based. An [app](https://github.com/globules-io/OGX.JS/wiki/Core) can have more than one stage (virtual app). Each stage holds [views](https://github.com/globules-io/OGX.JS/wiki/View), [windows](https://github.com/globules-io/OGX.JS/wiki/Windows) and [popups](https://github.com/globules-io/OGX.JS/wiki/Popups), which can also hold views or any other type of component (virtually unlimited). A stage, in other words, is a virtual app inside your app. Every app has at least one stage (one virtual app). You can also use a [theater](https://github.com/globules-io/OGX.JS/wiki/Theater) to navigate from one virtual app to the other.

> Stages and views in `OGX.JS` are objects that have their own behavior and are each linked to a HTML element or a [template](https://github.com/globules-io/OGX.JS/wiki/Templater), via a [display](https://github.com/globules-io/OGX.JS/wiki/Display). Each stage and view is its own controller, though you can use optional [controllers](https://github.com/globules-io/OGX.JS/wiki/Controllers) if you wish to have a proxy to control multiple views and components. Views, stages and templates can be created using the [CLI](https://github.com/globules-io/OGX.JS/wiki/CLI).

> All of the components can be written into a **JSON tree**, which is like a `DOM` for objects, that we call [OML](https://github.com/globules-io/OGX.JS/wiki/OML) (short for Object Markup Language), for the framework to render, while parts of the tree can be automatically generated based on data passed to one or more components of the tree upstream.

> `OGX.JS` also comes with a scripting engine that we call [OSE](https://github.com/globules-io/OGX.JS/wiki/OSE) (short for Organix Scripting Engine), that can be used within templates and OML, for dynamic operations, such as data transformation, loops, dynamic templating and more.

> `OGX.JS` comes with, out of the box, a **multitude of components**, commonly used in apps, that save you a lot of time and lines of code, without having to add another library. A lot of components use one-another to function properly, which makes them very efficient while keeping the framework size low. Most of them extend the [Uxi](https://github.com/globules-io/OGX.JS/wiki/Uxi) class, which represents a node of the tree. Nodes of the tree have a parent/children relationship, and stored into a [cache](https://github.com/globules-io/OGX.JS/wiki/Cache), accessible from any node.

> `OGX.JS` has a [router](https://github.com/globules-io/OGX.JS/wiki/Router) that allows you to navigate from one [route](https://github.com/globules-io/OGX.JS/wiki/Routes) to another, or from one OML tree to the other, that mimics URL rewriting commonly found in a web server such as **_Apache Httpd_** or **_Microsoft IIS_** (...). All the routes and trees by route are set into a [configuration](https://github.com/globules-io/OGX.JS/wiki/Configuration) file, `app.json`, that can also be encrypted.
  
> `OGX.JS` **is scope based**, scope as in **Oauth** scope, meaning that routes, views and (most) components are scope sensitive and can display different information based on the [scope](https://github.com/globules-io/OGX.JS/wiki/Scope) (or permissions) passed to them (ie. user, admin, support...). The scope can also be encrypted and embedded into a `JWT` token.
  
> `OGX.JS` **is oriented ease of use** and maximum compatibility and **is fast and light weight**! It's around 200KB minified while including all the components! In comparison, it's about the same size as _the framework with sharp angles_ but OGX.JS has every component and mechanic embedded so you really don't have to code as much to produce a quality app! It is also thoroughly tested on both **Android (inluding ChromeOS) and iOS webviews**. And of course, it work just as good in any browser!

> `OGX.JS` **is all about data**! It's built to display and manipulate objects in a light and efficient way through out many of its built in components! It also requires [[moment.js|https://github.com/moment/moment]] as many components require it to manipulate objects with dates and times.

## Getting started
> The easiest way to get started with _OGX.JS_ is to check out the [[demo app|https://github.com/globules-io/OGX.Demo]], the [Neutralino demo app](https://github.com/globules-io/OGX.NeutralinoDemo), the [[Open Source Operating System|https://github.com/globules-io/OGX.OS]] and also check out the [[quick start-up guide|https://github.com/globules-io/OGX.JS/wiki/Quick-start-up-guide]]

## Installation
> To install the CLI (recommended)

     //allow dependencies auto install
     npm config set allow-scripts=@globules-io/ogx.cli --location=user

     //install CLI globally
     npm install @globules-io/ogx.cli -g

> Then, to install the framework in the `www` folder of your project

     ogx update --force

> Or, you can do it via npm

     npm install @globules-io/ogx.js

> Create default structure

     ogx init


> If you are building apps with [[Cordova|https://github.com/apache/cordova]] and/or [[Electron|https://github.com/electron/electron|https://github.com/electron/electron]] you can streamline the installation/creation by doing

     cordova create myfolder com.company.myapp
     cd myfolder
     cordova platform add electron //if you use electron via cordova
     npm install @globules-io/ogx.cli -g
     ogx update --force
     ogx init

> All necessary files will be copied in the `www` folder. You can of course use this framework for a webapp by pointing your vhost root to the `www` folder.

## Components in depth
> To get more information about each component and how to use them, check them out individually from the right navigation pane.

## Dependencies
* [jQuery](https://github.com/jquery/jquery)
* [Moment](https://github.com/moment/moment)
* [Howler](https://github.com/goldfire/howler.js)
* [CrytpoJS](https://code.google.com/archive/p/crypto-js/)


