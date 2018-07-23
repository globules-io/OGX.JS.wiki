> OGX.JS comes with its own _ChatRoom_ component that can be used to create one-on-one or one-to-many chat/messenger interface. _OGX.ChatRoom_ requires both [[OGX.Scroller|Scroller]] and [[OGX.Templater|Templater]].

## Instantiate

     let config = {
          container:_SELECTOR_, //required, the selector for the HTML element
          users:_ARRAY_, //an array of objects representing a list of users
          key:_STRING_, //the unique property such as an id common to the list of users
          user:_KEY_, //the current user respecting the key property,
          display_mode:_STATIC_, //the display mode to use for users, defaults to initials
          picture_key:_STRING_, //the common property for the picture in picture display mode
          messages:_ARRAY_ //the array of objects representing the messages of the conversation
     };
     let chatroom = new OGX.ChatRoom(config);

### Example

     let config = {
          container:'#mydiv',
          users:[{_id:1, name:'Jack'}, {_id:2, name:'Diane'}, {_id:3, name:'Roger'} ...]
          key:'_id'
          user:1
     };
     let chatroom = new OGX.ChatRoom(config);

### Get/Set

     chatroom.setUsers(_ARRAY_);
     chatroom.setUser(_ID_);
     chatroom.setMessages(_ARRAY_);
     chatroom.addMessage(_MSG_OBJ_);
     chatroom.userTyping(_BOOL_, _ID_);
     chatroom.setCompose(_STRING);
     chatroom.clear();    

## Destroy

    chatroom.destroy();