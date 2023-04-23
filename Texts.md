Texts are the fundamental building blocks of your Pipp documents. Texts are enclosed by double quotation marks (“) and represent textual content rendered in your PDF. The following example renders a text: 

```
document.pipp:

"Pipp is awesome!"

Render: 

Pipp is awesome!
```

# Multiline Texts

Texts can span multiple lines. 

> Note that new line characters are not rendered. If you want to start your text in a new line, you have to use a paragraph. The following example shows a text spanning over multiple lines:

```
document.pipp:

"This text 
covers multiple 
lines!"

Render:

This text covers multiple lines!
```

# Whitespace & Punctuation

Pipp also removes all other white space in texts according to the used style guide. If you do not end your text with either a full-stop `.`, exclamation mark `!` or question mark `?`, Pipp will automatically insert a full-stop:

```
document.pipp:

"This is a text"

Render:

This is a text.
```

These punctuation characters also indicate the end of a sentence within a text, which Pipp will process internally according to the used style guide. By default, the MLA style guide inserts exactly one space after a sentence. Consider the following example with multiple sentences in a text:

```
document.pipp:
"This is a text. It also features a very thought-provoking question, doesn’t it? Finally, the last sentence omits the full-stop, knowing that Pipp is smart enough to include it on its own"

Render:
This is a text. It also features a very thought-provoking question, doesn’t it? Finally, the last sentence omits the full-stop, knowing that Pipp is smart enough to include it on its own.
```

The great thing is that the input automatically adjusts every single sentence to your style guide. 

Imagine if there was a (rather odd) custom style guide, demanding a new line and hyphen after each sentence, instead of a space. The same input would render the following result:

```
document.pipp:
"This is a text. It also features a very thought-provoking question, doesn’t it? Finally, the last sentence omits the full-stop, knowing that Pipp is smart enough to include it on its own"

Render:
This is a text.
-It also features a very thought-provoking question, doesn’t it?
-Finally, the last sentence omits the full-stop, knowing that Pipp is smart enough to include it on its own.
```

This shows the main focus of Pipp quite well: you focus on the content, whereas Pipp and your style guide focus on the formal aspects.

# Escaping Characters

One question you might have asked yourself is how you can display quotation marks in texts if they are required characters. The good news is that you will need them quite seldom, as Pipp renders citations using the `citation` instruction. But if you ever need to display it, for example in a text block describing your favourite punctuation characters, you can escape the quotation mark, and all other punctuation characters, by adding a backslash `\` before it.
Thus, `\.` describes a full-stop, `\!` describes a exclamation mark, `\?` describes a question mark, and `\”` describes a quotation mark, without instructing Pipp to interpret the input as the end of a sentence or the end of the entire text block.

```
document.pipp:
"My favourite characters are probably the quotation mark \" and the full-stop \. Awesome!"

Render:
My favourite characters are probably the quotation mark " and the full-stop . Awesome!
```

> Note how using the strange style guide from before does not indicate the end of a sentence here

# Markdown

Texts support \_italic_ and \**strong** markdown.
The underscore and asterisk can be escaped as well in case you want to render `_italic_` not as _italic_, but actually as `_italic_`, for example.