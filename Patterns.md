# Patterns

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

jQuery plugins have few concrete rules, which is one of the reasons for the incredible diversity in how they are implemented across the community. At the most basic level, we can write a plugin simply by adding a new function property to jQuery’s `jQuery.fn` object, as follows:

```
$.fn.myPluginName = function () {
    // our plugin logic
};
```

This is great for compactness, but the following would be a better foundation to build on:

```
(function( $ ){
  $.fn.myPluginName = function () {
    // our plugin logic
  };
})( jQuery );
```

Here, we’ve wrapped our plugin logic in an anonymous function. To ensure that our use of the $ sign as a shorthand creates no conflicts between jQuery and other JavaScript libraries, we simply pass it to this closure, which maps it to the dollar sign. This ensures that it can’t be affected by anything outside of its scope of execution.

An alternative way to write this pattern would be to use `jQuery.extend()`, which enables us to define multiple functions at once and which sometimes make more sense semantically:

```
(function( $ ){
    $.extend($.fn, {
        myplugin: function(){
            // your plugin logic
        }
    });
})( jQuery );
```

We have now reviewed some jQuery plugin fundamentals, but a lot more could be done to take this further. *A Lightweight Start* is the first complete plugin design pattern we’ll be exploring and it covers some best practices that we can use for basic everyday plugin development, taking into account common gotchas worth applying.

### Note

While most of the patterns below will be explained, I recommend reading through the comments in the code, because they will offer more insight into why certain best practices are applied.

I should also mention that none of this would be possible without the previous work, input and advice of other members of the jQuery community. I’ve listed them inline with each pattern so that one can read up on their individual work if interested.

## 'A Lightweight Start' Pattern

Let’s begin our deeper look at plugin patterns with something basic that follows best practices (including those in the jQuery plugin-authoring guide). This pattern is ideal for developers who are either new to plugin development or who just want to achieve something simple (such as a utility plugin). *A Lightweight Start* uses the following:

* Common best practices such as a semi-colon placed before the functions invocation (we'll go through why in the comments below)
* `window, document, undefined` passed in as arguments.
* A basic defaults object.
* A simple plugin constructor for logic related to the initial creation and the assignment of the element to * work with.
* Extending the options with defaults.
* A lightweight wrapper around the constructor, which helps to avoid issues such as multiple instantiations.
* Adherence to the jQuery core style guidelines for maximized readability.

1. **[Code](https://github.com/jquery-boilerplate/boilerplate/blob/master/jquery.boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/patterns/blob/master/index-basic-plugin.html)**

### Further Reading

* [Plugins/Authoring](http://docs.jquery.com/Plugins/Authoring), jQuery
* “[Signs of a Poorly Written jQuery Plugin](http://remysharp.com/2010/06/03/signs-of-a-poorly-written-jquery-plugin/),” Remy Sharp
* “[How to Create Your Own jQuery Plugin](http://msdn.microsoft.com/en-us/scriptjunkie/ff608209),” Elijah Manor
* “[Style in jQuery Plugins and Why It Matters](http://msdn.microsoft.com/en-us/scriptjunkie/ff696759),” Ben Almon
* “[Create Your First jQuery Plugin, Part 2](http://enterprisejquery.com/2010/07/create-your-first-jquery-plugin-part-2-revising-your-plugin/),” Andrew Wirick

## “Complete” Widget Factory Pattern

While the jQuery plugin authoring guide is a great introduction to plugin development, it doesn't help obscure away common plugin plumbing tasks that we have to deal with on a regular basis.

The jQuery UI Widget Factory is a solution to this problem that helps us build complex, stateful plugins based on object-oriented principles. It also eases communication with our plugins instance, obfuscating a number of the repetitive tasks that we would have to code when working with basic plugins.

Stateful plugins help us keep track of their current state, also allowing us to change properties of the plugin after it has been initialized.

One of the great things about the Widget Factory is that the majority of the jQuery UI library actually uses it as a base for its components. This means that if we’re looking for further guidance on structure beyond this pattern, we won’t have to look beyond the [jQuery UI repository on GitHub](https://github.com/jquery/jquery-ui).

This jQuery UI Widget Factory pattern covers almost all of the supported default factory methods, including triggering events. As per the last pattern, comments are included for all of the methods used and further guidance is given in the inline comments.

1. **[Code](https://github.com/jquery-boilerplate/patterns/blob/master/patterns/jquery.widget-factory.plugin-boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/patterns/blob/master/index-widget-factory-plugin-boilerplate.html)**

### Further Reading

* [The jQuery UI Widget Factory](http://ajpiano.com/widgetfactory/#slide1)
* "[Introduction to Stateful Plugins and the Widget Factory](http://msdn.microsoft.com/en-us/scriptjunkie/ff706600)," Doug Neiner
* "[Widget Factory](http://wiki.jqueryui.com/w/page/12138135/Widget%20factory)" (explained), Scott Gonzalez
* "[Understanding jQuery UI Widgets: A Tutorial](http://bililite.com/blog/understanding-jquery-ui-widgets-a-tutorial/),” Hacking at 0300