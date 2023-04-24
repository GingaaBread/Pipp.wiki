Pipp supports MLA in its 9th Edition.

# Title Pages

In MLA, a title page is replaced by a simple header, except if there are multiple authors working on a document.

_Required Configurations_:
An MLA header requires the first and last names of all authors, the first and last name of the assessor (for example, an instructor), the context (for example, a class seminar), and the date.

## Authors

Information about the authors is specified in the `author` configuration. It accepts one or more `of` arguments, specifying details about the author. If only one `of` argument is given, it can be left out as well. The `of` argument requires both a `firstname` and `lastname` argument, determining the first and last name of the current author. In case your assessor requires you to specify some form of identification (for example, a matriculation number), the `id` argument can be used. Note that if used Pipp warns you about the use of an undefined MLA extension.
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

## Assessors

Information about assessors is given in the `assessor` configuration. It accepts all arguments that the `of` argument of the `author` configuration accepts. Additionally, the `of` argument of the `assessor` configuration accepts a `role` argument, describing the role of the assessor. This could, for example, be _instructor_, _teacher_, etc.

## Publication

Contexts are defined in the `publication` configuration. It accepts the `title` argument describing the title of the context of the paper.

_Example:_
```
config
   author "John Doe"
   assessor "Marie Merryweather"
   publication
      title "English Writing Class"
```