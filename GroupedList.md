# GroupedList

>OGX.GroupedList is a component to group a list of object by the value of a common property and display groups in a nested fashion. This components one supports one level of grouping for now.

## Instantiate

     let config = {
          container:_SELETOR_,
          groupBy:_STRING_, //The common property to group with
          groupOption:_STRING_,  //The optional operatio
          groupOptionValue:*  //The optional value to match to the result of the operation
     };
     let list = new OGX.GroupedList(config);

## Get/Set

## Listen

## Destroy

     list.destroy();