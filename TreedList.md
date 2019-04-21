> _OGX.TreedList_ is a proxy object that converts a list (array) by grouping it into a data tree. It requires [[OGX.List|List]]. It then renders the data tree through one of his _tree capable_ components, [[OGX.Tree|Tree]] and [[OGX.StackedTree|StackedTree]]

> **This component is still Alpha**

## Instantiate

     let treed = new OGX.TreedList({
          container:_STRING_,  //Required, selector         
          types:_OBJECT_ //Required for OGX.Tree, types as expected by OGX.Tree
          renderer:_STRING_, //Optional, the component used to display the tree, defaults to 'Tree'
          list:_ARRAY_ //Optional, OGX.List prefered,         
          group_by:_ARRAY_, //Optional, array of properties to group by
          group_mode:_STRING_, //Optional, grouping mode
          group_param:*, //Optional, grouping options, array or string
     });

## Renderer

> The data tree obtained from the transformation of a List is then passed to a component for rendering. So far, you can select between [[OGX.StackedTree|StackedTree]] and [[OGX.Tree|Tree]], by setting the _renderer_ to either "StackedTree" or "Tree", "Tree" being the default.

## Grouping

> Please check out [[OGX.List|List]] to know more about grouping a list/array.

## Methods

     treed.getRenderer() //Returns the internal OGX component, OGX.Tree or OGX.StackedTree
     treed.destroy() //Destroys itself and the internal component
     treed.getTree() //Returns the list converted to data tree








