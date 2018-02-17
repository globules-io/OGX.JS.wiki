# OGX.StackedTree

>OGX.StackedTree is an object to display data with multi sub levels while only displaying one level at a time and a path to the previous (parent) level.

## Instantiate

     let config = {
          container:_SELECTOR_,
          scopes:_ARRAY_,
          enabled:true|false, //Defaults to true
          speed:_INT_ //Transition speed, defaults to 200
     };
     let tree = new OGX.StackedTree(config);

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
