> `RouletteTree` is a proxy object that generates a group of Roulettes, one Roulette per group. Each [Roulette](https://github.com/globules-io/OGX.JS/wiki/Roulette) affects its following Roulettes. It is available as a [TreedList](https://github.com/globules-io/OGX.JS/wiki/TreedList) renderer. It is also bindable to [DynamicList](https://github.com/globules-io/OGX.JS/wiki/DynamicList).

## Stack

> Extends

     Uxi

> Requires

     Roulette

## OML

     "[selector]:RouletteTree":OBJECT

## Format

> If `RouletteTree` is used outside of [[TreedList|TreedList]], the data format that it expects is as follow

     {
          canada:{
               ontario:{
                    toronto:{...},
                    mississauga:{...},
                    ...
               },
               quebec:{
                    montreal:{...},
               },
               ...
          },
          usa:{
                vermont:{
                     burlington:{...},
                     ...
                },
                ...
          }, 
          ...           
      }
          
          

## Create

> `RouletteTree` can be created on the fly, at runtime

     let config = {
          container:_SELECTOR_, //requited, the HTML element where to instantiate this component
          [all other properties for Roulette]
     };

> From an Object extending [[Uxi|Uxi]]

     let list = this.create('RouletteTree', config);

> Independently

     let list = OGX.Object.create('RouletteTree', config);