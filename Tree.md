> _OGX.Tree_ is a component to display and edit trees such as, but not limited to, a folder and file structure. It supports custom icons and separated operating modes, meaning any type of item can act as a folder and have children. In _editable_ mode, tree items are _drag-n-drop-able_ into one another. 

> _OGX.Tree_ requires [[OGX.Templater|Templater]].

## Instantiate
  
     let tree = new OGX.Tree({
          container:_SELECTOR_, //HTML element containing the tree
          editable:_BOOLEAN_, //Editable (drag-n-drop)
          reorder:_BOOLEAN_, //Sort by label once a modification has occured
          toggle:_BOOLEAN_, //Selection mode, if enabled, items can be unselected once selected
          icon_path:_STRING_, //The path to your image folder where icons are stored,
          types:_ARRAY_, //Array of icon types, see types subsection,
          tree:_OBJECT_ //Optional, The actual tree data/structure
     });