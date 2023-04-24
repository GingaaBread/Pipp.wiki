Pipp supports MLA in its 9th Edition.

# Title Pages
In MLA, a title page is replaced by a simple header, except if there are multiple authors working on the document.

_Required Configurations_:
A MLA header requires the first and last name of all authors, the first and last name of the assessor (for example, an instructor), the context (for example, a class seminar), and the date.

Information about the authors is specified in the `author` configuration. It accepts one or more `of` arguments, specifying details about the author. If only one `of` argument is given, it can be left out as well. The `of` argument requires both a `firstname` and `lastname` argument, determining the first and last name of the current author. In case your assessor requires you to specify some form of identification (for example, a matriculation number), the `id` argument can be used. Note that Pipp adds a warning in that case, however.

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