> `OGX.CLI` is a command line interpreter for OGX.JS. Note that upon installation, it will download the latest version of OGX.JS. The CLI is the all around toolbox to work with files in OGX.JS without having to create/delete/link anything by hand, for both dev and prod builds.

> **This CLI is for OGX.JS version 1.5 (not compatible with 1.0)**

## Install

      npm init
      npm -i @globules-io/ogx.cli -g


## Commands

### Help
> To display help and specific command help

      ogx help
      ogx help create

### Create

> To create files and set them up in your OGX.JS project

      ogx create view MyView
      ogx create template MyTemplate
      ogx create stage MyStage
      ogx create controller MyController

### Delete

> To delete files and unset from in your OGX.JS project

      ogx delete view MyView
      ogx delete template MyTemplate
      ogx delete stage MyStage
      ogx delete controller MyController

### Images

> To list all image files present in your `www/img` folder, and link them in the `preload` tag of `app.json`

      ogx images

### Sounds

> To list all sound files present in your `www/snd` folder, and link them in the `preload` tag of `app.json`

      ogx sounds

### Jsons

> To list all json files present in your `www/json` folder, and link them in the `preload` tag of `app.json`

      ogx jsons

### Link

> To list all files of a type, and link them in to the head tag of `index.html`. Note that this is done automatically when using the `create` command.

     ogx link views
     ogx link templates
     ogx link stages
     ogx link all

### Unlink

> To list all files of a type, and unlink them in to the head tag of `index.html`. Note that this is done automatically when using the `delete` command.

     ogx unlink views
     ogx unlink templates
     ogx unlink stages
     ogx unlink all
     
### Compress

> Back up and compress files contained in the following folders, then links the compressed files in `index.html`

     www/css/bin
     www/css/views
     www/css/stages
     www/js/bin
     www/js/views
     www/js/controllers
     www/js/stages

### Restore

> Restore files contained in the following folders, then links the uncompressed files in `index.html`

     www/css/bin
     www/css/views
     www/css/stages
     www/js/bin
     www/js/views
     www/js/controllers
     www/js/stages




