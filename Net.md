> `Net` is a static class that acts as a file loader. `Net` caches then the loaded file in [[Cache|Cache]]. It automatically preloads everything found in the `preload` node of your `app.json`.

> To check out [this page](https://github.com/globules-io/OGX.JS/wiki/CLI#prepare) to learn to use the `prepare` command of the CLI to prepare your app and automatically add files to preload to your `app.json` config.


## Methods

     OGX.Net.load(_FILEPATH_, _CALLBACK_, _PARAMS_);
