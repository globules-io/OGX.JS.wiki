>OGX.StackedTree is an object to display data with multi sub levels while only displaying one level at a time and a path to the previous (parent) level.

## Instantiate

     let config = {
          container:_SELECTOR_, //Required, selector
          scopes:_ARRAY_, //Optional, array of scopes
          enabled:true|false, //Optional, defaults to true
          speed:_INT_ //Optional, Transition speed, defaults to 200,
          data:_ARRAY_ //See below
     };
     let tree = new OGX.StackedTree(config);

### Data structure

> OGX.StackedTree accepts a virtually unlimited amount of nodes and sub nodes. The format per node is the following:

     {
          label:_STRING_, //Required, the label of the node,
          icon:_STRING_, //Optional, a CSS icon class
          scopes:_ARRAY, //Optional, The array of scopes for which this node is visible
          items:_ARRAY_ //Optional, sub nodes
     }

> Here is a practical example

     {
          container:'#mydiv',...
          data:[
               {label:'Meat', icon:'meat', items:[
                     {label:'Beef', icon:'beef'},
                     {label:'Chicken', icon:'chicken'},
                     {label:'Pork', icon:'pork'}
               ]},
               {label:'Fish', icon:'fish', items:[
                     {label:'Salmon', icon:'salmon'},
                     {label:'Trout', icon:'trout'},
                     {label:'Sole', icon:'sole'}
               ]}
          ]
     }

## Get/Set

     tree.setScopes(_ARRAY_);
     tree.setPath(_ARRAY_);

## Enable/Disable

     tree.enable();
     tree.disable();

## Listen

     tree.el.on(
          OGX.StackedTree.CHANGE |
          OGX.StackedTree.SELECT , function(__event, __data){
     });

     tree.el.off(
          OGX.StackedTree.CHANGE |
          OGX.StackedTree.SELECT
     );

## Destroy

    tree.destroy();
