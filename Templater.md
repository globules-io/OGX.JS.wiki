# Templater

>OGX.JS contains its own templating engine crafted into a separate component that is used by more than one component (OGX.DynamicList, OGX.GroupedList...). It can also be used on demand to render _templatized_ objects.

## Templating an object

     let html = OGX.Templater.templatize(_OBJECT_, _TEMPLATE_);
