# ToolTiper

NOT VALID ANYMORE WILL UPDATE SPOON

>OGX.ToolTiper is a simple component to create tooltips/help bubbles.

## Instantiate

> For the following example, please consider this HTML markup

     <div class="tooltip" data-tip="Hello!"></div>
     <div class="whatever" data-tip="Whatever!"></div>

> Now instantiate the component

     let config = {
          css:'.tooltip, .whatever', //CSS classes that will generate a tooltip
          container:'parent(0)', //Optional, the parent container relative to the item where the tip will be prepend to
          data:'tip', //The name of the data attribute holding the text for the tool tip
          template:_HTML_STRING_ //Optional, the template to use for the tool tip
     };
     let tooltiper = new OGX.ToolTiper(config);


## Destroy

     tooltiper.destroy();