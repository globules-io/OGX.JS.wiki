> Container is an object that generates OML placeholders. It uses optional [[Tabs|Tabs]] and [[Carousel|Carousel]]

## Stack
> Container by default extends

`Uxi, Placeholder`    

> and requires

`Tabs, Carousel`

## OML

     {"selector:Container":{                        
          "id":STRING, 
          "tabs":BOOL|STRING, 
          "drag":BOOL,          
          "node:OML":ARRAY|STRING,
          "flatten":INT //optional
     }}