`OGX.Data` is a static helper class to manipulate, convert data. There is no need to create an instance of this class.

## Methods

     OGX.Data.merge(__master, __slave, __overwrite, __copy, __strict);
     OGX.Data.weld(__master, __slave, __overwrite, __copy);
     OGX.Data.props(__obj, __props);
     OGX.Data.clone(__obj);
     OGX.Data.isOML(__obj);
     OGX.Data.stringToVal(__string);

#### Merge

> The `merge` method merges two objects into one, by appending to the master object the slave's properties . If the `__override` flag is set to `true` and the same properties are found in both objects, the slave's properties/values will override the master's.
> The `__copy` flag, if set to `true`, returns a copy of the master object, leaving the master object untouched.
> If the `__strict` flag is set to `true`, only existing properties of the master slave will be updated.

     let new_object = OGX.Data.merge(objectA, objectB, true, true, false);


#### Weld

> Similar to `merge` but with deep update. 




> Convert a string to appropriate type

     let val = OGX.Form.stringToVal(__string);

     OGX.Form.stringToVal('true'); //return true
     OGX.Form.stringToVal('false'); //return false
     OGX.Form.stringToVal('1'); //return 1  
