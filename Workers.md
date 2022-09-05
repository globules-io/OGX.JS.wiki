> Starting at version 1.20, OGX.JS supports live `WebWorkers`. They can be used to run code in the background, declared in the foreground (with limitations). This feature is experimental.

> For now, no references to libraries or objects are supported. The function's scope is locked to itself.

### Methods

     OGX.Workers.add(_FUNCTION_, _OPTIONAL_ID_, _OPTIONAL_SCRIPTS_);
     OGX.Workers.remove(_ID_);
     OGX.Workers.call(_ID_, _FNC_PARAMS_, _OPTIONAL_CALLBACK_, _OPTIONAL_PARAMS_);

### Create a worker

    const my_function = function(object){
         //object is _FNC_PARAMS_
         //your slow code here that you want to run in the background instead
         return something;
    };
    const worker_id = OGX.Workers.add(my_function);

> You can also specify a unique id when creating a worker

    OGX.Workers.add(function(object){...}, 'my_id');

> You can also use non anonymous functions

    function myFunction(object){ ... }

    OGX.Workers.add(myFunction, 'my_id');

> You can also reference some files or scripts in your worker (array of file-path expected)

    OGX.Workers.add(myFunction, 'my_id', ['myfile.js']);

> And you can also call a main file instead

    OGX.Workers.add('my_script.js', 'my_id');

> Note that in that case, your worker file should handle the parameters and sources on its own
    

### Call/Execute a worker

> Depending on your function, you can pass parameters when calling a worker

    OGX.Workers.call(worker_id, 'whatever', function(result){
          //do whatever with result
    });

> Note that `optional_data` is only useful when using non anonymous functions

> `optional_data` is the optional parameter `_OPTIONAL_PARAMS_` when calling the worker
    
### Destroy/Remove a Worker

     OGX.Workers.remove(worker_id);

### Limitations

> No outside references can be used within the function. The function cannot be a class method referencing variables from within the class. Libraries cannot be referenced, even OGX.JS classes. Both anonymous and named functions are supported.


