> OGX.JS comes with its own _ChatRoom_ component that can be used to create one-on-one or one-to-many chat/messenger interface. _OGX.ChatRoom_ requires both [[OGX.Scroller|Scroller]] and [[OGX.Templater|Templater]]. It also requires [[Moment.JS|https://momentjs.com]] If you wish to restrict the user input, then OGX.ChatRoom also requires [[OGX.FormTools|FormTools]].

## Instantiate

     let config = {
          container:_SELECTOR_, //required, the selector for the HTML element
          users:_ARRAY_, //an array of objects representing a list of users
          key:_STRING_, //the unique property such as an id common to the list of users
          user:_KEY_, //the current user respecting the key property,
          display_mode:_STATIC_, //the display mode to use for users, defaults to initials
          picture_key:_STRING_, //the common property for the picture in picture display mode
          restrict:_BOOLEAN_|_RESTRICT_OBJECT_, //the restriction configuration,
          date_format:_STRING_, //Moment.js compatible format, defaults to 'YYYY-MM-DD h:mm:ss A'
          messages:_ARRAY_ //the array of objects representing the messages of the conversation
     };
     let chatroom = new OGX.ChatRoom(config);

### Example

     let config = {
          container:'#mydiv',
          users:[{_id:1, first_name:'Jack', last_name:'Green', image:'img/jack.jpg'}, {_id:2, first_name:'Diane', last_name:'Doe', image:'img/diane.jpg'}, ...]
          key:'_id'
          user:1
     };
     let chatroom = new OGX.ChatRoom(config);

### Display Modes

> OGX.ChatRoom offers the option to display users by their initials or their picture. By default, OGX.ChatRoom will use initials. If you wish to use pictures instead, you will need to change the display mode and set the common property that will hold the picture url per user, such as

      let config = {
          container:'#mydiv',
          users:[{_id:1, first_name:'Jack', last_name:'Green', image:'img/jack.jpg'}, {_id:2, first_name:'Diane', last_name:'Doe', image:'img/diane.jpg'}]
          key:'_id',
          display_mode:OGX.ChatRoom.DISPLAY_PICTURE,
          picture_key:'image',
          user:1
     };

> Note that OGX.ChatRoom will fallback into displaying a user initials if the picture_key property is not found on a user or if it is set to false
    
## Get/Set

     chatroom.setUsers(_ARRAY_); //Set users for the chatroom
     chatroom.setUser(_ID_); //Set current user
     chatroom.setMessages(_ARRAY_); //Set conversation messages
     chatroom.prependMessages(_ARRAY_); //Prepend messages
     chatroom.addMessage(_MSG_OBJ_); //Add a new message
     chatroom.userTyping(_BOOL_, _ID_); //Show a user as currently typing or not
     chatroom.setCompose(_STRING); //Prefill the body in the composer area
     chatroom.getScroller(); //Return the OGX.Scroller instance
     chatroom.clear();  //Clear all messages    

## Events

     OGX.ChatRoom.SEND_MESSAGE
     OGX.ChatRoom.USER_TYPING

> Example

     chatroom.el.on(OGX.ChatRoom.SEND_MESSAGE, function(__event, __data){
          //__data: {from:_USER_ID_, body:_STRING_, date:_STRING_}
     });

     chatroom.el.off(OGX.ChatRoom.SEND_MESSAGE);


## Destroy

    chatroom.destroy();