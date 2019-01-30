## Why is this framework ES5 only?
> This framework is very oriented webview and thus ES5 is still the way to go in 2018-19. Moreover, you can actually do some live debugging with it since it does not have to be converted from ES6+ or TS to ES5 (unlike all other frameworks). It also prevents additional bugs since the stack to build apps with OGX.JS is very small. We do not wish to pretend that JavaScript is something it is not. If you are more worried about what revision of JavaScript this is built on, please do not use our framework. We care about products not revisions.


## Are there any apps made with OGX.JS yet?
> Yes, there is actually more than a dozen of apps out in the app stores made with OGX.JS, for mobile and desktop (via ChromeOS) and as much in production. We are working on putting up a list of all the apps made with OGX.JS for our website. No ETA yet.


## Why is this framework still a pre-release?
> We have learnt a lot from other frameworks' mistakes that we do not want to reproduce with OGX.JS. While it is getting more and more stable, there might there be a few changes still happening before the release. We do not wish to release yet another framework that will have to be rebuilt again because we did not think it throughout first. So we built a bunch of very different apps and tweaked it until it could handle all situations.

## When you do expect a final release?
> At the time I am writing this FAQs, we have just moved into the v0.8 branch. Final release will be of course v1.0. We expect a final release spring 2019.

## Should I start to use/learn it anyway?
> Most of what has been built won't change much anymore we believe, with a few exceptions. Some advanced components such as the Calendar with custom rendering engines will still change a bit. But the core of the app itself, such as windows, popups, views... are pretty much final already so you shouldn't have any surprises. But as always, use at your own risk.

## Why is the source minified?
> When we started building this framework, we took on building a bunch of apps with it so we had case studies. Since many apps were developed in parallel, and without going into too much details here, we needed for our production pipeline to be set a certain way that somewhat forced us to push minified code. Depending on its success and where we want to take that project, this might change in the close future.

## Is there ever going to be a MacOS CLI? And where is the Windows one anyway?
> The CLI that we have built for windows is not yet available due to some bugs that we were so far unable (time wise) to fix. It is at the bottom of our todo list and below it is the MacOS CLI... If we can't get to that part fast enough, the CLI might become something we would like help with, as the goal is to have as little dependencies possible. Ideally the CLI would be a single portable executable/script with no dependencies at all.

