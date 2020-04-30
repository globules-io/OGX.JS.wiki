> `OSE` or Ogx Scripting Engine is Javascript with a few twists and added keywords. Here is a basic example

     {{
          for $images as index image {
               echo '<div class="image"><span class="increment">&index</div><img src="&image.url" height="&image.height" width="&image.width">';
          }         
     }}

## Keywords
> `OSE` only contains a few added keywords/methods

      template
      json
      echo
      for cyclable as [index or object or value] [object or value] 
     