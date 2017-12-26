# Welcome to the OGX.JS wiki!

![OGX.JS stack](https://drive.google.com/uc?id=1NYWktWlilxIxjvXs65iYGsrLMGkW44di)

## Overvall Concept
>OGX.JS (or **OrganicJS**) is mainly a mobile framework for Cordova/Webview to rapidly create apps. I say mainly because a lot of its components can be used for the web too, but for now let's stick to mobile.
  
>OGX.JS is stage based. An app can have more than one stage. Each stage holds "views" and windows which also holds "views".
The concept of view in OGX.JS is basically a zone in the display (an html element, mainly but non restricted to DIV) that is going to have its own behavior (OOP). As everything is event based, you can use the stage as a main controller to orchestrate the bevahior of every view.
  
>OGX.JS is also scope based, scope as in Oauth scope, meaning (most) its components are scope sensitive and can display different information based on the scope (or permissions) passed to them.
  
>OGX.JS is oriented ease of use and maximum compatibility so might not support all the latest bells and whistles of the latest revisions of Javascript (remember this is mainly built for webviews). It also requires [[jQuery|https://github.com/jquery/jquery]] while not being jQuery plugin oriented at all. It is mainly used as a shortcut to manipulating the DOM instead of raw Javascript.

>OGX.JS also requires [[moment.js|https://github.com/moment/moment]]

>OGX.JS is heavily developed at the time I'm creating this article so I don't have time for pull requests. It might change in the future but for now we have to stick to this because of our production flow. There might also be some inconsistencies here and there when it comes to variable naming that will be fixed as I go so use at your own risks until an official release.

## Getting started
>The easiest way to get started with OGX.JS is to follow the getting started guide to build your first app (a Gmail clone) located [[here|Quick-start-up-guide]].

## Components in depth
>To get more information about each component and how to use them, check them out individually from the right navigation pane.

## Tutorials
>Check our the right navigation pane for links to tutorials!
