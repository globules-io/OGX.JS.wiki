> Staring at version `1.59.0`, `OGX.Secure` can be used to retrieve more sensitive information from a `wasm` stash. This requires OGX.CLI version 1.23.0. The built-in `wasm` binary will check for the current domain it is ran on, and if it matches the domain set at storage time, it will return the value. Note that, if you use encryption as `wasm`, the key will be stored as `ogx_key` in `ogx_secret.json`.

> While this is not a completely secure solution for the front-end, it prevents exposing sensitive hardcoded values in the code, by discouraging bad actors with having to work extra to extract values. This is mainly useful on mobile builds. Retrieving sensitive information stored on a remote server is always preferred.

### Storing
> Create `ogx_secret.json` on the project root. Store the information in a single object, such as 

     { 
        "my_property" : "my_value",
         ...
     }

> Then using the OGX.CLI, run 

     ogx secret MYDOMAIN

### Retrieving
> Return a value based on the property it was stored with

     OGX.Secure.getSecret('my_property', (__res)=>{console.log(__res)});