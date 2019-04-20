> _OGX.TreedList_ is a proxy object that converts a list (array) by grouping it into a data tree. It requires [[OGX.List|List]]. It renders then the data tree through one of his _tree capable_ components, [[OGX.Tree|Tree]] and [[OGX.StackedTree|StackedTree]]

> **This component is still Alpha**

## Instantiate

     let treed = new OGX.TreedList({
          container:_STRING_,  //Required, selector         
          types:_OBJECT_ //Required, types as expected by OGX.Tree
          renderer:_STRING_, //Optional, the component used to display the tree, defaults to 'Tree'
          list:_ARRAY_ //Optional, OGX.List prefered,         
          group_by:_ARRAY_, //Optional, array of properties to group by
          group_mode:_STRING_, //Optional, grouping mode
          group_param:*, //Optional, grouping options, array or string
     });



