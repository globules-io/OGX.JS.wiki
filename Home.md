# Welcome to the OGX.JS wiki!

![alt](https://repository-images.githubusercontent.com/76366703/6b5aa000-113d-11ea-8801-2949c79dabef)

## Concept
> _OGX.JS_ (or **OrganixJS**) is a JavaScript framework to rapidly create web and mobile (webview) applications, built by [[globules.io|https://globules.io]]. Made for web applications or mobile webview applications using [[Apache Cordova|https://github.com/apache/cordova]] and/or [[Electron|https://github.com/electron/electron]] or any other platform using a webview.
  
> _OGX.JS_ is stage based. An app can have more than one stage (virtual app). Each stage holds _views_, _windows_ and _popups_, which also holds _views_ (virtually unlimited). A stage, in other words, is a virtual app inside your app. Every app has at least one stage (one virtual app).

> A view in _OGX.JS_ is an object that has its own behavior and is linked to an HTML element as display. Each view is its own controller, though you can use optional _controllers_ if you wish to have a proxy to control multiple views.

> OGX.JS comes with, out of the box, a **multitude of components**, commonly used in apps, that save you a lot of time and lines of code, without having to add another library. A lot of components use one-another to function properly, which makes them very efficient while keeping the framework size low.
  
> _OGX.JS_ **is scope based**, scope as in Oauth scope, meaning (most) its components are scope sensitive and can display different information based on the scope (or permissions) passed to them (ie. user, admin, support...).
  
> _OGX.JS_ **is oriented ease of use** and maximum compatibility so might not support all the latest bells and whistles of the latest revisions of Javascript (remember this is mainly built for webviews). It also requires [[jQuery|https://github.com/jquery/jquery]] while not being jQuery plugin oriented at all. It is mainly used as a shortcut to manipulating the DOM instead of raw Javascript, in an efficient way, and also due to the popularity of the tool, which ends up more than not, mixed with other _frameworks_ from real world experiences.

> _OGX.JS_ **is fast and light weight**! It's around 190KB minified while including all the components (at version 0.8.10)! In comparison, it's about the same size as _the framework with sharp angles_ but OGX.JS has every component and mechanic embedded so you really don't have to code as much to produce a quality app! It is also thoroughly tested on both **Android (inluding ChromeOS) and iOS webviews**. And of course, it work just as fine in any browser!

> _OGX.JS_ **is all about data**! It's built to display and manipulate objects in a light and efficient way through out many of its built in components! It also requires [[moment.js|https://github.com/moment/moment]] as mainy components require it to manipulate objects with dates and times.

> _OGX.JS_ **is heavily developed** at the time I'm creating this article so I don't have time for pull requests. It might change in the future but for now we have to stick to this because of our production flow. There might also be some inconsistencies here and there when it comes to variable naming that will be fixed as I go so use at your own risks until an official release.

## Getting started
> The easiest way to get started with _OGX.JS_ is to check out the [[demo app|https://github.com/globules-io/OGX.Demo]] and also check out the [[quick start-up guide|https://github.com/globules-io/OGX.JS/wiki/Quick-start-up-guide]]

## Installation
> To install the CLI then the framework in the `www` folder of your project (recommended)

     npm i @globules-io/ogx.cli -g

> Or, to install the framework only (without CLI) in the `www` folder of your project

     npm i @globules-io/ogx.js

> If you are building apps with [[Apache Cordova|https://github.com/apache/cordova]] and/or [[Electron|https://github.com/electron/electron]](https://github.com/electron/electron) you can streamline the installation/creation by doing

     cordova create myfolder com.company.myapp
     cd myfolder
     cordova platform add electron //if you use electron via cordova
     npm i @globules-io/ogx.cli -g

> All necessary files will be copied in the `www` folder. You can of course use this framework for a webapp by pointing your vhost root to the `www` folder.

## Components in depth
> To get more information about each component and how to use them, check them out individually from the right navigation pane.

## Documentation
> Right now the most updated documentation is the one is the demo app. It will be fully merged into the wiki very soon

