> _StackedTree_ is an object to display data with multi sub levels while only displaying one level at a time and a path to the previous (parent) level.

## Stack

> Extends
 
     Uxi, Touch

> Requires

     DynamicList

## OML 

     "[selector]:StackedTree":OBJECT

## Create

> _StackedTree_ can also be created on the fly, at runtime

     let config = {
          container:_SELECTOR_, //Required, selector
          scope:_ARRAY_, //Optional, array of scope
          enabled:true|false, //Optional, defaults to true
          speed:_INT_ //Optional, Transition speed, defaults to 200,
          data:_ARRAY_ //See below
     };

> From an object extending [[Uxi|Uxi]]

     let tree = this.create('StackedTree', config);

> Independently

     let tree = OGX.Object.create('StackedTree', config);

### Data structure

> OGX.StackedTree accepts a virtually unlimited amount of nodes and sub nodes. The format per node is the following:

     {
          label:_STRING_, //Required, the label of the node,
          icon:_STRING_, //Optional, a CSS icon class
          scope:_ARRAY, //Optional, The array of scope for which this node is visible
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

### Scope

> OGX.StackedTree supports scoping, meaning that, depending on your user class, you can chose to hide certain nodes of the tree. For instance, if you wish to display a bigger tree with more information if a user is logged, such as

     {
          container:'#myDiv',
          scope:['public'],
          data:[
              {label:'Meat', icon:'meat', scope:['public', 'user']}, 
              {label:'Fish', icon:'meat', scope:['user']}
          ]
     }

> In this case, the component is initiated with only one scope in its scope array, the _public_ scope, so it will only display the nodes that have at least _public_ in its scope array. In this example, only the _Meat_ node will be displayed.

> Now if your visitor logs in and you now wish to display the _Meat_ node, you can update the scope of the component to reflect that, such as

     tree.setScope(['user']);

> The component will display all nodes with the _user_ scope in its scope array, or even do

     tree.setScope(['public', 'user']);

> Now the component will display all nodes with _public_ and/or _user_ scope

## Get/Set

     tree.setScope(_ARRAY_);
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
