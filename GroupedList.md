# GroupedList

>OGX.GroupedList is a component to group a list of object by the value of a common property and display groups in a nested fashion. This components only supports one level of grouping for now. It also supports sorting.

>OGX.GroupedList extends [[OGX.NestedList|NestedList]] and requires [[OGX.Templater|Templater]] and [[OGX.List|List]] so all 3 components are needed to run this one.

## Instantiate

     let config = {
          container:_SELECTOR_,
          css:_STRING_, //Optional, a css class to add to each item,
          template:_STRING_, //The template to use for the items of the list
          group_by:_STRING_, //The common property to group with
          group_option:_STRING_,  //Optional, The optional operation (substr, numrange, date)
          group_param:*  //Optional, The optional value to match to the result of the operation 
     };
     let list = new OGX.GroupedList(config);

>To sort the list first by name descending, use

    list.val().sort({name:-1});

>To group a list of objects by price range, in groups of increment of $500

    group_by:'price',
    group_option:'numrange',
    group_param:500

>_numrange_ also supports symbols (for currencies), if you wish to use symbols and display the currency, do

    group_param:[500, '$', 'pre'] //The last value is the position, either 'pre' or 'post'

>To group a list of objects by date range, in groups of increment of 30 days, with a group dates format of YYYY-MM

    group_by:'date',
    group_option:'date',
    group_param:[30, 'YYYY-MM']

>_group_param_ for _date_ accepts different types of grouping such as

    group_param:'year'
    group_param:'month'
    group_param:'week'

>If a numeric value for the interval in days is used instead, the format output is expected such as _group_param:[30, 'YYYY-MM']_

>To group a list of objects by the 5 first letters of their respective name

    group_by:'name',
    group_option:'substr',
    group_param:[0, 5]


## Get/Set

     list.val(_ARRAY_); //Set data Array or OGX.List
     list.val(); //Get returns an OGX.List
     list.getNested(); //Get the OGX.NestedList component used inside it

## Enable/Disable

     list.enable();
     list.disable();

## Group

     list.group(_GROUP_BY_, _GROUP_OPTION_, _GROUP_PARAM_);

## Listen

     list.el.on(OGX.GroupedList.SELECT, function(__event, __data){
     });
     list.el.off(OGX.GroupedList.SELECT);

## Refresh
>To re-render the selected item, do

     list.refresh();

## Destroy

     list.destroy();