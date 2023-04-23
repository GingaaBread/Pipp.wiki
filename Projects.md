# Projects

A Pipp project consists of a Pipp document and a special project structure. The Pipp document is the file that contains the keywords and text blocks representing your document. It is located in the root folder of your project and must be named `document.pipp`. Your document can include so-called articles, Pipp pages referenced in your main document. Articles must be located in an `articles/` folder in the root folder of your project. You can use further folders to your liking within that folder to organise your articles. Pipp was created to be as modular as possible. If you want to use libraries, these are put in a `lib/` folder in the root of your project. An `appendix/` folder contains all files you want to include in your appendix. Supported files are images and PDFs. Finally, a `bibliography.pipp` file represents the bibliography (or works-cited, depending on the style guide) section of your document.

## Project Hierarchy Visualisation

A sample project could look like this:

articles/
   animals.pipp
appendix/
   dog.png
   shelter.pdf
lib/
bibliography.pipp
document.pipp
