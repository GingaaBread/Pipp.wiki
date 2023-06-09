Pipp supports MLA in its 9th Edition. To apply this style sheet, use the `style "MLA9"` configuration like so:

```
config
   style "MLA9"
```

If MLA is used, Pipp will infer the `type "Paper"` configuration.

# General Layout

- Pipp pages use white, standardised American Letter (8.5 x 11-inch) sized pages with a 1-inch margin all around.
- Pipp paragraphs are double-spaced, and the 12 pt. _Times Roman_ font is used.
- The first sentences of paragraphs are indented 0.5 inches from the left margin.
- Exactly one space is inserted before a new in-line sentence.
- White space of more than one space is silently removed within texts.
- White space separating a character from an unescaped punctuation mark is silently removed.
- Pages are numbered in the top right corner next to your name 0.5 inches from the right. By default, the header counts as the first page, whereas an entire title page does not count as a page. Pages are numbered using Arabic numerals.
- Bold text is not allowed for emphasis, italic text only if absolutely necessary.
- An endnotes section is allowed, but must be placed before the works cited (bibliography) section.

Internally, Pipp applies the following configurations for the general layout:
```
config
    # General Layout
    type "Paper"
    style
        of "MLA9"
        layout
            height "8.5"
            width "11"
            margin "1"
            spacing "Double"
        font
            name "Times New Roman"
            size "11"
        numeration
            in "Arabic"
            display "Top Right"
            margin "0.5"
            skip "0"
            author lastname
        structure
            paragraph
                indentation "0.5"
            sentence
                before " "
                allow
                    whitespace "Escape"
                    bold "No"
                    italic "If Necessary"
            endnotes
                 allow
                      before bibliography
```

# Title Pages & Headers

In MLA, a title page is replaced by a simple header, unless multiple authors work on a document.

_Required Configurations_:
An MLA header requires the first and last names of all authors, the first and last name of the assessor (for example, an instructor), the context (for example, a class seminar), and the date. After that, the title of the document is written. The title must not be placed in quotation marks or contain markdown. Otherwise Pipp will warn you about an undefined MLA extension.

## Authors

Information about the authors is specified in the `author` configuration. It accepts one or more `of` arguments, specifying details about the author. If only one `of` argument is given, it can be left out as well. The `of` argument requires both a `firstname` and `lastname` argument, determining the first and last name of the current author. In case your assessor requires you to specify some form of identification (for example, a matriculation number), the `id` argument can be used. Note that if used, Pipp warns you about the use of an undefined MLA extension.

_Example Configuration_:

```
config
   author
      of
         firstname "John"
         lastname "Doe"
      of
         firstname "Harald J."
         lastname "Brown"
```

_Example Configuration One Author_:
```
config
   author
      firstname "John"
      lastname "Doe"
```

> You can also use the `name` attribute to define your first and last name. In that case, Pipp will interpret every letter until the first space as your first name and the rest as your last name. If there is no space, Pipp will halt with an error.

_Example Configuration One Author Using "Name"_:
```
config
   author
      name "John Doe"
```

> Note that this can be shortened down even more if you are only using a `name` configuration:

_Example Configuration One Author Using Textuals_:
```
config
   author "John Doe"
```

If there is one author, the document receives a header. If there is more than one author, the document receives an entire title page.

The full name of the author is the first part of the header, followed by double-spacing.

## Assessors

Information about assessors is given in the `assessor` configuration. It accepts all arguments that the `of` argument of the `author` configuration accepts, except the `id` configuration. Additionally, the `of` argument of the `assessor` configuration accepts a `role` argument, describing the role of the assessor. This could, for example, be _instructor_, _teacher_, etc.

> For examples check out the `Authors` section

All assessors will be displayed in the header, separated by a comma. If there are multiple assessors, after the comma before the last assessor will be an `and`. Even if there is more than one assessor, as long as there is only one author, a header will be used, instead of an entire title page. 

The full names of all assessors are the second part of the header. Note that MLA does not require the names to be sorted lexicographically, so Pipp will list them in the order they were specified in.

## Publication

Contexts about the publication of the document are defined in the `publication` configuration. It accepts the `title` argument describing the title of the context of the paper and `date` for the date of the paper. If the `date` argument is omitted, Pipp will use the date of document creation. To leave out the date, use the `date "None"` option. Note that Pipp warns you about a missing MLA requirement if left out.

_Example:_
```
config
   author "John Doe"
   assessor "Marie Merryweather"
   publication
      title "English Writing Class"
      date "10.06.1999"
```

The title of the publication is the third part of the header. If it is too long to fit in one line, it will continue on the next line with no indentation. Pipp will not abbreviate the publication title. After the title follows double-spacing.

The date of the publication is the fourth part of the header. It will be written out in the format: day (number) (without a leading 0), month (written), year (number). For example, 10.06.1999 would be written out as 10 June 1999. After the date follows double-spacing.

## Titles

Titles are specified in the `title` configuration, only accepting the title without enclosed quotation marks or markdown. Pipp will automatically apply the correct MLA case for the title.

_Example_:
```
config
   title "why b-major is a boring chord"
```

The `title` argument also accepts `citation` instructions, which is useful when the title of your document contains a work or quote that you need to cite. To learn more about citations, check out the respective wiki entry.

# Chapters

MLA does not define formal aspects of chapters. Pipp will use Pipp's default chapter style.

# Citations

Citations refer to works located in the default `bibliography.pipp` file. Note that MLA9 refers to the bibliography as works-cited, instead.
To cite a work, use the `citation` instruction, followed by the ID of the work and the citated text.

Example:
```
"The official Pipp wiki states that"
citation
   of "Citations refer to works located in the default `bibliography.pipp` file"
   in "Pipp"
   numeration "25"
```

# Works Cited

To display the works-cited page, use `bibliography`