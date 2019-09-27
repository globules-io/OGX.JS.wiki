> Container is an object that generates OML placeholders. It uses optional [[Tabs|Tabs]] and [[Carousel|Carousel]]

## Stack

> Extends

     Uxi, Placeholder

> Requires

     Tabs, Carousel

## OML

> Format

     {"selector:Container":{CONFIG}}

> Example

      {"selector:Container":{                      
          "id":STRING, 
          "tabs":BOOL|STRING, 
          "drag":BOOL,          
          "node:OML":ARRAY|STRING,
          "flatten":INT
      }}

## Config

      "id":STRING, 
      "tabs":BOOL|STRING, 
      "drag":BOOL,          
      "node:OML":ARRAY|STRING,
      "flatten":INT