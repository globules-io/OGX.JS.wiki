> Touch is a helper object that brings some prefabricated touch behaviors. Every object extending the Touch class will receive a touch object, composed of the following properties and methods.

### Touches
> Touch automatically computes the appropriate touch mode. It is recommended to use these events when listening for user interaction, instead of use 'touchstart' or 'click';

     this.touch.down;
     this.touch.up;
     this.touch.move;

### Methods
> Touch is also composed by sub objects with own pre-fabricated behavior, such as

     this.touch.swipe
     this.touch.drag
     this.touch.hold

> You must enable or disable these methods from the 'enable' and 'disable' methods of your object. There methods require different configurations.

#### Swipe

#### Drag

#### Hold

     