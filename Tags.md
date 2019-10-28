>_OGX.TagManager_ is a component to display and manage tags. It includes an auto complete mechanism. This component can be used in multiple scenarios, either using strings or objects.

>_OGX.TagManager_ requires [[OGX.List|List]] and might also require [[OGX.FormTools|FormTools]] if you wish to restrict the user input (see restrict).

## Instantiate

     let config = {
          container:_SELECTOR_,
          editable:true|false, //Allow user to type to search for tag or add tags (see user_add)
          add_new:true|false, //Allow user to add new tag that isn't in the list of tags of the component
          enabled:true|false,
          tags:_ARRAY_, //Array of available tags
          current_tags:_ARRAY_,  //Array of selected tags, defaults to []
          tags_ascii:_OBJECT_, //Optional, an key store object holding the ascii value of all tags for speed
          image:_URL, //image of the 'remove' icon embeddded in the tag
          mode:OGX.TagManager.MODE_STRING | OGX.TagManager.MODE_OBJECT | OGX.TagManager.MODE_ASCII, //Work with strings, objects or ascii
          placeholder:_STRING_ //The default text to display in the input field,
          restrict:_BOOLEAN_ | _OBJECT_ //Optional, input restriction, see restrict
     };
     let tagm = OGX.TagManager(config);

### Modes

>_OGX.TagManager_ offers different modes of operation when it comes to searching and proposing tags (autocomplete).

>If the operating mode is set to _OGX.TagManager.MODE_STRING_, the component expects the array to be a simple array of strings. If the component is set to editable, meaning that the end user can add tags, the added tags will be stored as string as well.

      ['Tornado', 'Hurricane', ...]

>If the operating mode is set to _OGX.TagManager.MODE_OBJECT_, the component expect the array to be a array of object, each object owning at least the property 'label'.

      [{label:'Tornado', date:'2017-05-12'}, {label:'Hurricane', date:'2017-05-15'} ...]

>Every tag added by the end user in this mode will result in the following object added to the list

      {label:_USER_INPUT_STRING_}

### Restrict
> If you wish to restrict the input to certain characters or length, you can either pass _TRUE_ (and use the default restrictions) or pass a restriction configuration object. For more information, see [[OGX.FormTools.restrictField|FormTools]].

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