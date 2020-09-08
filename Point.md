> Point is an object that handles and returns `OML` data based on the screen width. It also dispatches when a break point has been reached. It can be instanced as a `Uxi` or as a `Uxi`'s child.

## Stack

> Extends

      Uxi

## OML
> Point acts like a fork that returns the appropriate `OML` subtree based on the **screen width**. You can have as many break points that you desire, as long as set are set in a range.

     "myStage/MyRoute":{
           "#myDiv:Point":{
                 "0-768":{
                    "default:Templates.MyTemplateA":{ ... }
                 },
                 "769-1024":{
                    "default:Templates.MyTemplateB":{ ... }
                 },
                 "1025-1920":{
                    "default:Templates.MyTemplateC":{ ... }
                 }
            }
      }

## Events
