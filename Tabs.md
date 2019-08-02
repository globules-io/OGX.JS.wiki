>_Tabs_ is component to display a list tabs. It supports an unlimited amount of tab as its container is draggable on X to reveal out-of-screen tabs.

## Stack

> Extends

     Uxi, Touch

## OML

> Format

      "[selector]:Tabs":OBJECT

## Create

     let config = {
          container:_SELECTOR_,
          tabs:_ARRAY_,
          enabled:_BOOLEAN_, //Defaults to true
          editable:_BOOLEAN_,  //Defaults to true
          icons:_BOOLEAN_, //Display icons in tabs, defaults to false
          icon_path:_STRING_, //Path to icon folder,
          icon_default:_STRING_, //File name of default icon
          min_width:_NUMBER_, //Min width of tab
          max_width:_NUMBER_, //Max width of tab,
          add_width:_NUMBER_, //Width of the add new tab button
          tabs:_ARRAY_ //Array of objects         
     };

> Creating without adding to [[Uxi|Uxi]] nodes

     let tabs = OGX.Object.create('Tabs', config);

> Creating from a [[Uxi|Uxi]] node

     let tabs = this.create('Tabs', config);

> Tabs must respect the following format

      {label:_STRING_, icon:_STRING_}

> or

      "label"

> Note that _icon_ is mandatory is you set _icons_ to _true_ in the config, otherwise, optional.

## Methods
   
     tabs.enable();
     tabs.disable();
     tabs.addTab(_OBJECT_);
     tabs.addTabAt(_OBJECT_, _INDEX_);
     tabs.removeCurrentTab();
     tabs.removeTabAt(_INDEX_);
     tabs.selectTabAt(_INDEX_);
     tabs.selectTab(_TAB_NAME_);
     tabs.getTab(); //Get object of the current/selected tab
     tabs.getTabIndex(); //Get index of current/selected tab
     tabs.order(_STRING_, _NUMBER_);

## Listen

     tabs.el.on(
          OGX.Tabs.SELECT |
          OGX.Tabs.ADD    |
          OGX.Tabs.CLOSE,
          function(__event, __data){
     });

     tabs.el.off(
          OGX.Tabs.SELECT |
          OGX.Tabs.ADD    |
          OGX.Tabs.CLOSE
     );

## Bind

>This component is bindable with _OGX.ViewSwiper_ using _OGX.ViewSwiper_ as main object (wip)

     swiper.bind(tabs);
     swiper.unbind(tabs);


## Destoy
     
     tabs.destroy();

## Example

     let tabs = new OGX.Tabs({container:'#tabs', icons:true, icon_path:'/test/img', icon_default:'file.svg', tabs:[{icon:'file.svg', label:'Globules.io'}, {icon:'file.svg', label:'OGX.JS Framework'}]});                                   