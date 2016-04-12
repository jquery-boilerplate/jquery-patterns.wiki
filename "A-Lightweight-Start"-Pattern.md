# "A Lightweight Start" Pattern

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

Let’s begin our deeper look at plugin patterns with something basic that follows best practices (including those in the jQuery plugin-authoring guide). This pattern is ideal for developers who are either new to plugin development or who just want to achieve something simple (such as a utility plugin). *A Lightweight Start* uses the following:

* Common best practices such as a semi-colon placed before the functions invocation (we'll go through why in the comments below)
* `window, document, undefined` passed in as arguments.
* A basic defaults object.
* A simple plugin constructor for logic related to the initial creation and the assignment of the element to * work with.
* Extending the options with defaults.
* A lightweight wrapper around the constructor, which helps to avoid issues such as multiple instantiations.
* Adherence to the jQuery core style guidelines for maximized readability.

1. **[Code](https://github.com/jquery-boilerplate/boilerplate/blob/master/src/jquery.boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/patterns/blob/master/index-basic-plugin.html)**

### Further Reading

* [Plugins/Authoring](http://docs.jquery.com/Plugins/Authoring), jQuery
* “[Signs of a Poorly Written jQuery Plugin](http://remysharp.com/2010/06/03/signs-of-a-poorly-written-jquery-plugin/),” Remy Sharp
* “[How to Create Your Own jQuery Plugin](http://msdn.microsoft.com/en-us/scriptjunkie/ff608209),” Elijah Manor
* “[Style in jQuery Plugins and Why It Matters](http://msdn.microsoft.com/en-us/scriptjunkie/ff696759),” Ben Almon
* “[Create Your First jQuery Plugin, Part 2](http://enterprisejquery.com/2010/07/create-your-first-jquery-plugin-part-2-revising-your-plugin/),” Andrew Wirick