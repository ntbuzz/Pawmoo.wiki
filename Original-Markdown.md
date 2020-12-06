You can use your own markdown notation with section templates and APIs.
The basic syntax follows the general Markdown notation, but it is a unique extension of the table, code, form parts, etc.

The markdown converted tag is a \<div class = "easy_markdown"\> ... \</div\> block element.

To change the class name, specify the class name string in the second argument of the pseudo_markdown () function.

If you change the class name, the display will be corrupted unless you define your own style.
Import "markdown.css" when using standard style.

If you want to escape markdown or HTML tag characters. Prepend a backslash (\).

## Basic syntax
```
  [Text] (URL) // Hyperlink  
  ! [ALT text] (URL) // Image link to URL
                              The following are original specifications
                              You can specify a specific path by adding: or! To the first character of the URL.
                              : Top folder
                              ! App top folder
                              You can specify the width and height by following: immediately after the ALT text.
                              ! [ALT Text: Width, Height] (URL)

  --- | ___ | *** // Horizon <hr>

  #Heading // Heading 1 <h1>
  ## Heading // Heading 2 <h2>
  ### Heading // Heading 3 <h3>
  #### Heading // Heading 4 <h4>
  ##### Heading // Heading 5 <h5>
  ###### Heading // Heading 6 <h6>

  ** Emphasis ** // Emphasis (strong)
  __Emphasis __ // Emphasis (em)
   * Italic * // Italic (font-style: italic)
  --Cancellation line-- // Cancellation line (del)
   _ Underline _ // Underline (text-decolration: underline)

  --Item 1 // List (UL-LI)
  --Item 2

  1. Item 1 // Number list (OL-LI)
  1. Item 2

 > Quote // Quote (blockquote)
 >> Quote nesting
```

  Two blanks at the end of the line // Line break <br>
    Or one double-byte space.
