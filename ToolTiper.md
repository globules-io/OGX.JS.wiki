# ToolTiper
>OGX.ToolTiper is a simple component to create tooltips.

## Instantiate

     let config = {
          cls:'.tooltip .whatever', //CSS classes that will generate a tooltip
          data:'tip' //The name of the data attribute holding the text for the tool tip,
          template:_HTML_STRING_ //Optional, the template to use for the tool tip
     };
     let tooltiper = new OGX.ToolTiper(config);

## Destroy

     tooltiper.destroy();