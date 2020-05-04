> `Cache` is a static class that acts as a central database of preloaded items, expect sounds. Sounds have their own cache in `Sound`.

## Methods

      OGX.Cache.get(_TYPE_OR_EXT_, _ID_);
      OGX.Cache.set(_ARRAY_);
      OGX.Cache.add(_OBJECT_OR_ARRAY_); 
      OGX.Cache.remove(_TYPE_OR_EXT_, _ID_); 

> Note that to retrieve a sound, `_TYPE_OR_EXT_` must be set to `'snd'` (names must be unique - extension ignored).