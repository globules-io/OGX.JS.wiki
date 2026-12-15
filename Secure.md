> Staring at version 1.59.0, OGx.Secure can be used to retrieve more sensitive information from a wasm stash. This requires OGX.CLI version 1.23.0.

### getSecret
> Return a value based on the property it was stored with
     OGX.Secure.getSecret('test', (__res)=>{console.log(__res)});