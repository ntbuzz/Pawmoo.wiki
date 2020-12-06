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

 # Headline                  | heading1 \<h1>|
 ## Headline                 | heading2 \<h2>|
 ### Headline                | heading3 \<h3>|
 #### Headline               | heading4 \<h4>|
 ##### Headline              | heading5 \<h5>|
 ###### Headline             | heading6 \<h6>|

  ** Emphasis **             // Emphasis (strong)
  __Emphasis __              // Emphasis (em)
   * Italic *                // Italic (font-style: italic)
  --Cancellation line--      // Cancellation line (del)
   _ Underline _             // Underline (text-decolration: underline)

  --Item 1                   // List (UL-LI)
  --Item 2

  1. Item 1                  // Number list (OL-LI)
  1. Item 2

 > Quote                    // Quote (blockquote)
 >> Quote nesting
```

  Two blanks at the end of the line // Line break <br>
    Or one double-byte space.

## Extended syntax
  
**From here on, the following is a proprietary markdown syntax.**

### Table
```
 |: Header standard |: <Header left justified |:> Header right justified |: = Header center |   // Table (header row: TH)
 | Cell Standard |> Right Aligned | <Left Aligned | = Center |                                  // Cell (Data Row: TD)
 .Table class name                            // Class name to be added to the table class (md_tbl) (optional)
```
Immediately after the attribute character in the table cell, ^, @ and. If you continue with, you can add multiple matrices (rowspan / colspan) and class name attributes.  
Also, if you specify #numerical value, you can specify the column width (width) with the style attribute, so you can save the trouble of creating a class that specifies the column width.  
```
|: .abc data |          // Immerse the class name abc in the TH tag
| = @@@ Data |          // Center the TD tag and concatenate 3 columns (as many as @) (COLSPAN = 3)
| = ^^^ Data |          // Center the TD tag and concatenate 3 rows (as many as ^) (ROWSPAN = 3)
|: = # 80 Data |        // Center the TH tag and set the column width to 80px (style = width: 80px;).
```
### Element
```
  .. Class name #ID {text}  // Class name, SPAN tag with ID name specified, class name, # ID name can be omitted. Space is required before and after.
                               Use P tag with: in front of {} in text
                               ..abc: {text} => <p class = "abc"> text </ p>
```
### Block
```
  ... class name {          // div class = class name, if you omit the class name, it will be "indent" class
    Text                    // Add! Before the curly braces to automatically convert line breaks in the text to <br> tags.
  } ...                     // ex. ...! {Line break → <br> Tag automatic conversion}
```
### Code
```
  `` `Class name            // pre class =" class name ", if you omit the class name, it will be" code "class
  source-code
  `` ```
```
      "Code, indent, quote" is defined in the standard style for the class name.  
      You can use "~~~" or "^^^" instead of "` `" in the pre element, in which case the abbreviated class name is indent.
### Checkbox
```
  [Checked] {Label name}    // Blank bracket if checked is FALSE (empty string, 0, f, false)
                            // Otherwise, display with [X]
```

### Foam parts
```
  ^ .class # id [name] @ {checkval: val1 = item1: val2 = item2 :: val3 = item3} // Check item of radio button checkval = val, insert line break (<br>) for empty item
  ^ .class # id [name]: {val1 = item1: checked}     // checkbox button: Check if checked is not FALSE judgment
  ^ .class # id [name] = {textvalue: size}          // text box
  ^ .class # id [name]! {textvalue: col, row}       // textarea
    Escape'\}' if item or textvalue contains'}'.
```
### Define List
```
  Definition list (DL)
  : Title (DT)
  Body (DD)
  \ n \ n                                           // End with two consecutive line breaks
```