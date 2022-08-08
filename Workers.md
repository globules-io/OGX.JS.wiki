> Starting at version 1.20, OGX.JS supports live `WebWorkers`. They can be used to run code in the background, from the foreground. This feature is experimental

### Methods

     OGX.Workers.add(_FUNCTION_, _OPTIONAL_ID_);
     OGX.Workers.remove(_ID_);
     OGX.Workers.call(_ID_, _PARAMS_, _CALLBACK_);

### Create a worker

    const my_function = function(...){
         //your code here
    };
    const worker_id = OGX.Workers.add(my_function);

> You can also specify a unique id when creating a worker

    OGX.Workers.add(my_function, 'my_id');

### Call/Execute a worker

> Depending on your function, you can pass parameters when calling a worker

    OGX.Workers.call(worker_id, 'whatever', function(result){
          //do whatever with result
    });
    
### Destroy/Remove a Worker

     OGX.Workers.remove(worker_id);



