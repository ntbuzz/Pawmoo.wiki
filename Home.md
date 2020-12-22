# SECTION Template Format

This page is being edited.  

## Section Statement Syntax BNF(?)
```
section:
    token

token:
    tag-token           have array or scalar
    command-token       habe array or scalar
    set-variable        have array or scalar
    text                numeric-key scalar

set-variable:
    $name => value
    $name => [
        value
        ...
    ]

tag-token:
    tag_identifier => value
    tag_identifier => [
    	attr-name:attr-value		scalar value in ':' separated
        attr-name => value          scalar-value
        attr-name => [              array value list
            value
            ....
        ]
        innerText                   scalar value without ARRAY-KEY
        [ section ]                 array value without ARRAY-KEY
        section                     for sub-section
    ]

attr-name:
    Alphabet Only character string.

tag-identifier:
    tag.name#name:digit[name](value){element}    Only 'tag' must be last char will priod(.)

command-token:                      Elements are interpreted differently for each command.
    command-identifier => value
    command-identifier => [
        value
        identifier => value
        identifier => [
            value
            ...
        ]
        section                     for sub-section
    ]

command-identifier:
    <       HTML tag direct
    *       Comment
    @       Template file import
    &       Helper method call
    -       single-repeat tag (for <meta>,etc...)
    %       Hyper-Link
    ?       Switch SECTION
    +       Built-In command

Switch SECTION:
    ?"Judgment-value" => [  
        ''   => [ Section ]            // Execute when empty value
        '*'  => [ Section ]            // Execute when contains some value
        Compare-String => [ Section ]  // Execute when equal to
    ]
    ?&Helper-Method                    // Helper method must return the SECTION format.

HTML tag direct:
    <HTML text >                        // normal HTML definition.

Comment:
    *message
    * => [                              // Array elements will be concatenate strings.
        message
        ...
    ]

Template file:
    @Template                           // no enviroment variable
    @Template  => [                     // argument will be Local Variable.
        key => Value                    // The template variable that references Value is ${key}.
    ]
    @.Template                          // inline-template or external template, inline-template defined by +inline command.

Helper Method Call:
    &MethodName                         // no argument
    &MethoName => [                     // argument will be key-array
        key => value                    // To refer 'value', $argv['key']
    ]

Single-Repeat Tag:
    -tag_identifier                     // HTML single Tag output, ex. <BR>,...
    -tag_identifier => [                // 
        common-attribute                // The same attribute for each element.
        [ additinal-attribute ]         // Attributes specific to repeat tags.
        ...
    ]

Hyper-Link:
    %link => [                          // array will be multi HyperLink elements.
        innerText => URL
        ...
    ]
    %innerText => URL

built-in command:
    +setvar
    +include
    +echo
    +style
    +jquery
    +img
    +ul
    +ol
    +dl
    +select
    +table
    +radio
    +checkbox
    +inline.SecName
    +markdown
    +recordset
    +tabset
    +floatwin
```
(*) Markdown Syntax is See [[Markdown]] Page.  


The following description must be rewritten.... :-(

■ Screen layout template (*. Tpl )   
<pre>
Section = { *** Tag section definition ***                                  
@XXXXX => [ key => Value ]          External template call, array is passed as a variable, call without arguments unless it is an associative array                  
                                    Names starting with a dot (.) Refer to the inline section name first, and if undefined, refer to an external file
&FUNCS => [ key => value ]          Helper method call, pass as an argument when making an associative array, but call without argument in the case of scalar definition               
*Comment                            Comment tag output                                
&lt;HTML-TAG&gt;                    HTML as it is output as a tag
Text                                Outputs scalar text without a key name as it is                                    
-TAGS.XXXX#DDDD => [Attr => Value, ..] Class name, a single tag output of with attributes other than the ID name, having no key name will be ignored
TAGS.XXXX#DDDD => [Section]         Tag output with class name (XXXX) and ID name (DDDD), if array is defined in child element, it will be processed as a subsection
$varname => Value                  Assigns a value to a local variable that is valid only within the subsection
// The following is a command for tag processing
+Setvar => Define global variables in the [ varname => value , ...] section. If there is a variable with the same name, it will be replaced      
+include => [ value , ... ]        Include JS and CSS files   
+echo => [ Value , ... ]           Value as it is output a list of, ignore even if you specify the key name   
+style => [ Value , ... ]          Value to output a list of as a style sheet   
+jquery => [ Value , ... ]         Value the list of JQuery to output as a function   
+img => [ attr => value , src ]    If you do not specify attributes other than the simple output format of the image tag, class , id , you can define it with a scalar value.  
+img => src
+ul/ol => [ attr => value , items ]      UL / OL tag dedicated list output, scalar elements can be output as list items 
        items : = List items consist of the following elements                          
          List - Item , scalar elements: simple list item                        
          [ List - Section ], array elements: Section item           　    
          . XXXX #DDDD => [list-section] List section item with class name (XXXX), ID name (DDDD)
+select => [ List output dedicated to                             SELECT tag  
    selected_key = > [ Associative key is the item name to be initially selected                      
      option_text => value                  Select text / value pair list
      ... ]   
+table => [ Output dedicated to                              TABLE tag 
        [                                  TR array, class / ID usable attributes ( Ex : . Item #Id => [...])   
          Th => TEXT | [ TH - CELL ]           TH header cell, use a section command when the elements to an array  
          . Td_attr => [ TD - CELL ] | [ TD - CELL ]   TD cell, if you specify the key name class / ID can be added attributes  
        ] ... ]  
+radio => [ attr => value , items ]      INPUT RADIO tag dedicated list output, scalar elements can be output as list items 
        items : = List items consist of the following elements                            
          Checked - Option - Value => same value as the key name is the default selection element           
            [ option => value ... ] Select text / value pair list            
+checkbox => [   Check - Items ] check box, 2 one of the formats are available            
      FORMAT - I : In a single check box name to specify the attributes                             
        name=TEXT
        @Value => TEXT  [ STR => value ]
      FORMAT - II : When outputting collectively a plurality of check boxes name associative array that is an attribute to the key                          
        name1 => [ @value1=>TEXT [ STR1 => value1 ] ]
        name2 => [ @value2=>TEXT [ STR2 => value2 ] ]
+dl => [ Attr => Value , [ Items ] ]    DL list of tag-only output, Attr => Value is DL become the attributes of the tag    
      items : = List items consist of the following elements                            
          Inner - Text , anonymous Keith color elements:　DT inner text of the tag                       
          attr => value ,                     DT tag attributes
          [ List - Section ], anonymous key array elements:　DD elements of the section item           　    
          . XXXX #DDDD => [list-section] Section item with class name (XXXX) and ID name (DDDD) added to the DD attribute
%Link => [ link_str => href , ... ] hyperlink link_str to href set up a link, Helper -> ALink calling the         
                                          In the case of a single tag, the following format can also be used as an abbreviation
                                          %link_str => href
+inline . SecName => [ ... ] Inline layout section definition. Can be reused by calling a template                  
+markdown => Text Outputs a formatted Text as a simple markdown(*).  
                                          If a class attribute is specified, it will be the markdown class name.
                                          If Text is passed as an array, treat each element as Text combined with a line break
+recordset => [ Section ] Repeat Section for each record read                    
+tabset => [ Tabset output using                             ul tag 
      Title1 => [ Section ] in the template Tabset . Css tab control display by reading the                   
      ... If the tab own processing at the time of switching is required, the template Tabset . Js read                                 
  ]
}
</pre>
  
  *.tpl The View from rebuilding the array in, will be tag output by the section processing.
