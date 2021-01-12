> `OGX.Audio` is an object that makes the link between stored audio files in `OGX.Cache` and `Howler.js`. All sounds added to the `preload` tag of `app.json` will be stored in OGX.JS's cache and can be accessed or played using `OGX.Audio`. All sounds are played via Howler.

## Play

> To play a cached sound (`_LOOP_` is `false` by default and `_VOLUME_` set to `1`).

     OGX.Audio.play(_ID_, _LOOP_, _VOLUME_);

>A practical example

     OGX.Audio.play('click', false, 0.5);

## Get

> To retrieve a preloaded sound

     OGX.Audio.get(_ID_);