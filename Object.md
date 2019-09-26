> _OGX.Object_ is a static class that handles the creation of classes extending multiple classes. It goes along its reserved keywords, require and construct.

> Here at the step to create a _super_ object with OGX.Object. When creating a custom class, you must declare its extensions this way

     require('The class you are creating', 'extendA', 'extendB', ... 'extendZ');

> Then, When declaring your class, the **FIRST** line must be 

     construct(this, 'The class you are creating');

> Which calls OGX.Object in the shadows and puts everything together for you. Then when finally an instance must be created by doing

     OGX.Object.create(class, config);

> Altogether, if an object extends multiple classes

     require('Whatever.MyCustomObject', 'classA', 'classB', 'classC');

     OGX.Whatever.MyCustomObject = function(__config){

           construct(this, 'Whatever.MyCustomObject');

           this.construct = function(__obj){
                  //the actual constructor that receives {data:'somedata'}
           }
     };

     let config = {}; //whatever you need for your object
     let o = OGX.Object.create('Whatever.MyCustomObject', config);
     //call final construct of your instance when you want
     o.construct(o);

> Creating your custom object from any `Uxi` node, construct will be fired automatically

     let config = {}; //whatever you need for your object
     let o = this.create('Whatever.MyCustomObject', config);


  

     