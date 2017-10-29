# TagManager

>OGX.TagManager is a component to display and manage tags. It includes an auto complete mechanism.

## Instantiate

     let config = {
          container:_SELECTOR_,
          editable:true|false,
          tags:_ARRAY_, //Array of available tags
          currentTags:_ARRAY_,  //Array of selected tags, defaults to []
          tagAscii:_OBJECT_, //Optional, an key store object holding the ascii value of all tags for speed
          image:_URL, //image of the 'remove' icon embeddded in the tag
          mode:OGX.TagManager.MODE_STRING | OGX.TagManager.MODE_ASCII, //Work with strings or ascii
          placeholder:_STRING_ //The default text to display in the input field
     };
     let tagm = OGX.TagManager(config);

## Get/Set

## Listen

## Destroy
