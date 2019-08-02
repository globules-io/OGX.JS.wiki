> ObjectList is similar to [[DisplayList|DisplayList]], in the sense that, it renders a non manipulable list of objects (unlike [[DynamicList|DynamicList]]). But DisplayList only renders a list of templated items, whereas ObjectList renders a list of OGX Objects, such as Views, Containers etc. with their own interactive behavior.

## Stack

>Extends

     Uxi

## OML

     "selector:ObjectList":{
          "id":STRING,                   
          "list":STRING|ARRAY,
          "key":STRING,
          "scroll":BOOL,
          "map":ARRAY
      }

> The map parameters makes the link between the type of object to display, and its configuration, such as

     "map":[
          {
               "prop":STRING,
               "val":STRING,
               "object":STRING,
               "config":OBJECT,
               "data":OBJECT
          },
          ...
      ]

> Please consider the following data list to render via different objects

     let feed = [
            {_id:'1', title:'Some title A', type:'news'},
            {_id:'2', title:'Some title B', type:'news'},
            {_id:'3', title:'Some title C', type:'news'},
            {_id:'4', type:'adgroup', labels:['promo1', 'promo2', 'promo3'], ads:[
                {_id:'ad1', body:'ad1', type:'ad'},
                {_id:'ad2', body:'ad2', type:'ad'},
                {_id:'ad3', body:'ad3', type:'ad'}
            ]},
            {_id:'6', title:'Some title D', type:'news'},
            {_id:'7', title:'Some title E', type:'news'},
     ];

> We need to tell ObjectList that every _news_ objects has to be rendered via a certain View and that our group of ads needs to be rendered via a Container with tabs. Our mapping would be

     "map":[
          {
		"prop":"type",
		"val":"news",
		"object":"Views.News",
		"config":{"template":"News", "observe":false, "scroll":false},
		"data":{"extra":"data"}
	  },
	  {
		"prop":"type",
		"val":"ad",
		"object":"Views.Ad",
		"config":{"template":"Ad", "observe":false, "scroll":false},
		"data":{"extra":"data"}
	  },
	  {
		"prop":"type",
		"val":"adgroup",
		"object":"Container",
		"config":{
			"id":"someid", "tabs":"$labels", "drag":true,                          
			"node:OML":"ads"
		},
		"data":{"extra":"data"}
	  }
     ]

> This is only valid for ObjectList: the _tabs_ property can be bound to a property of the Object itself, or be hardcoded in the config. In our case, our Object was holding the labels for the tabs so we used _$labels_ as reference.