# TagManager

>OGX.TagManager is a component to display and manage tags. It includes an auto complete mechanism.

## Instantiate

     let config = {
          container:_SELECTOR_,
          editable:true|false,
          enabled:true|false,
          tags:_ARRAY_, //Array of available tags
          currentTags:_ARRAY_,  //Array of selected tags, defaults to []
          tagAscii:_OBJECT_, //Optional, an key store object holding the ascii value of all tags for speed
          image:_URL, //image of the 'remove' icon embeddded in the tag
          mode:OGX.TagManager.MODE_STRING | OGX.TagManager.MODE_OBJECT | OGX.TagManager.MODE_ASCII, //Work with strings, objects or ascii
          placeholder:_STRING_ //The default text to display in the input field
     };
     let tagm = OGX.TagManager(config);

## Get/Set

     tagm.setTags(_ARRAY_); //Set auto complete tags
     tagm.getTags(); //Get auto complete tags
     tagm.setCurrentTags(); //Set tags to display
     tagm.getCurrentTags(); //Get currently displayed tags
     tagm.showTags(_ARRAY_);  //Show array of tags


## Add/Remove

     tagm.addTag(_STRING_);
     tagm.removeTag(_STRING_);

## Enable/Disable

     tagm.enable();
     tagm.disable();


## Listen

     tamg.el.on(
          OGX.TagManager.TAG_ADDED |
          OGX.TagManager.TAG_REMOVED, function(__event, __data){
     });
     tamg.el.off(
          OGX.TagManager.TAG_ADDED |
          OGX.TagManager.TAG_REMOVED
     );          

## Destroy

    tagm.destroy();