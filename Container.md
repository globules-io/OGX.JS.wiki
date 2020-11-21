> Container is an object that generates OML placeholders. It uses optional [[Tabs|Tabs]], and [[Carousel|Carousel]]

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
          "tabs":{"list":["tabA", "tabB", "tabC"]},                
          "node:OML":[
                {"default:Html":{"html":"ContentA"}},
                {"default:Html":{"html":"ContentB"}},
                {"default:Html":{"html":"ContentC"}}
           ]          
      }}

## Config

      "id":STRING, 
      "tabs":BOOL|STRING, //config for tabs
      "index":INT, //index to select  
      "drag":BOOL, //click drag panels          
      "node:OML":ARRAY|STRING,
      "flatten":INT //Width at which the container flattens

## Methods

      showIndex(_INDEX_)
      show(_TYPE_, _ID_)

