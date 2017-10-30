# GroupedList

>OGX.GroupedList is a component to group a list of object by the value of a common property and display groups in a nested fashion. This components one supports one level of grouping for now.

## Instantiate

     let config = {
          container:_SELETOR_,
          group_by:_STRING_, //The common property to group with
          group_option:_STRING_,  //The optional operation
          group_option_value:*  //The optional value to match to the result of the operation
     };
     let list = new OGX.GroupedList(config);

## Get/Set

## Enable/Disable

     list.enable();
     list.disable();

## Listen

## Destroy

     list.destroy();