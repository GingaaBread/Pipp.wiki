At the moment, Pipp supports the following style guides out of the box. Feel free to suggest or develop other style guides.

Supported:
- [[MLA (9th Edition)]]

# Custom Styles

A style guide is specified in the `style` configuration. It accepts the name of the style guide or a detailed configuration overriding the style specifications of a style guide.

```
config
   style "MLA9" # Uses the in-line configuration

config
   style
      of "MLA9" # Uses the override specification
```

To apply a custom style, the second approach must be used.

## General Layout

To change the general layout, use the `layout` configuration. It accepts the following configurations:

- width: The width of the document in inches
- height: The height of the document in inches
- margin: The margin of components to the side of the document (by default to the left) in inches
- spacing: The spacing between lines within a paragraph. Allowed values: "1" or "Single" for single-spacing, "1.5" or "Increased" for increased-spacing, and "2" or "Double" for double-spacing

_Example_:
```
config
   style
      of "MLA9"
      layout
         width "10"
         height "15"
         margin "3"
         spacing "Increased"
```

## Page Numeration

To change the display of page numeration, override the `numeration` configuration. It accepts the following configurations:

- in: the numeration display type. Allowed types: "Arabic", "Roman"
- display: the location of the numeration. Allowed types: "Top Right", "Top", "Top Left", "Bottom Right", "Bottom", "Bottom Left"
- margin: the margin of the numeration to the respective document side in inches
- skip: a list of pages that should not be enumerated. If used, a page number must be supplied as either 
	- a single number "1", "5" or "19"
	- a span including the start and end in the skip "1-5", "5-19", "100-200"
	- a list of the prior separated by commas "2", "4-5", "9", "14-19"
- author: should the names of the authors be inserted before the page number? If used, expects a keyword, instead of a text.
	- firstname: Displays only the first names of all authors
	- lastname: Displays only the last names of all authors
	- name: Displays the full names of all authors

_Example_:
```
config
   style
      of "MLA9"
      numeration
         in "Roman"
         display: "Bottom"
         margin: "0.5"
         skip "2", "4-5", "9"
         author lastname
```

## Font

To change the default font, override the `font` configuration. It accepts the following configurations:

name: The case-sensitive name of the font
size: The size of the font in pt
colour: The colour of the font as a six-figure hexadecimal colour

_Example_:
```
config
   style
      of "MLA9"
      font
         name "Arial"
         size "15"
         colour "#eeefff"
```

## Structures

To change how certain structural elements are displayed, override the `structure` configuration

It accepts the following structures: Headers, Texts, Paragraphs, Endnotes

### Headers

To change the header configurations, override the `header` configuration. It accepts the following configurations:
- `font`: The font configurations used for the header texts
- `spacing`: The spacing between each header texts (1, 1.5 or 2)

_Example_:
```
config
   style
      of "MLA9"
      structure
         header
            font
               name "Times Roman"
               size "14"
               color "#000000"
            spacing "2"
```

### Paragraphs

To change the paragraph configurations, override the `paragraph` configuration. It accepts the following configurations:
indentation: The indentation in inches of a new paragraph

_Example_:
```
config
   style
      of "MLA9"
      structure
         paragraph
            indentation "0"
```

### Sentences

To change the sentence configurations, override the `sentence` configuration. It accepts the following configurations:
- `before`: The string added before each sentence except the first sentence of a paragraph
- `allow`: A list of configurations describing what the style guide allows within sentences. It accepts:
1. `whitespace`: Should whitespace be removed, escaped or left in ("Remove", "Escape", "Yes")
2. `bold`: Should bold text be allowed in sentences using the `bold` instruction ("Yes", "No", "If Necessary")
3. `italic`: Should italic text be allowed in sentences using the `italic` instruction ("Yes", "No", "If Necessary")

_Example_:
```
sentence
   before " "
   allow
      whitespace "Escape"
      bold "No"
      italic "If Necessary"
```

### Endnotes

To change the endnotes configurations, override the `endnotes` configuration. It accepts the following configurations:
- `allow`: A list of configurations describing what the style guide allows in regard to endnotes. It accepts:
1. `before`: Only allows the endnotes section to appear before a specified structural instruction (bibliography, appendix, etc.)

_Example_:
```
endnotes
   allow
      before bibliography
```