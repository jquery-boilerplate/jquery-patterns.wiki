# RequireJS And The jQuery UI Widget Factory

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

As we covered in the section on Modern Module Design Patterns, RequireJS is an AMD-compatible script loader that provides a clean solution for encapsulating application logic inside manageable modules.

It’s able to load modules in the correct order (through its order plugin), simplifies the process of combining scripts via its excellent r.js optimizer and provides the means for defining dynamic dependencies on a per-module basis.

In the boilerplate pattern below, we demonstrate how an AMD (and thus RequireJS) compatible jQuery UI widget can be defined that does the following:

* Allows the definition of widget module dependencies, building on top of the previous jQuery UI Widget Factory pattern presented earlier.
* Demonstrates one approach to passing in HTML template assets for creating templated widgets (using Underscore.js micro-templating).
* Includes a quick tip on adjustments that we can make to our widget module if we wish to later pass it through to the RequireJS optimizer.

1. **[Code](https://github.com/jquery-boilerplate/patterns/blob/master/patterns/jquery.widget-factory.requirejs.boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/jquery-patterns/blob/master/demos/index-widget-factory.requirejs.html)**

Main.js

```
require({

    paths: {
        "jquery": "https://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min",
        "jqueryui": "https://ajax.googleapis.com/ajax/libs/jqueryui/1.8.18/jquery-ui.min",
        "boilerplate": "../patterns/jquery.widget-factory.requirejs.boilerplate"
    }
}, ["require", "jquery", "jqueryui", "boilerplate"], 
function (req, $) {
    
    $(function () {

        var instance = $("#elem").myWidget();
        instance.myWidget("methodB");

    });
});
```

### Further Reading

* [Using RequireJS with jQuery](http://jqfundamentals.com/book/index.html#example-10.5), Rebecca Murphey
* “[Fast Modular Code With jQuery and RequireJS](http://speakerrate.com/talks/2983-fast-modular-code-with-jquery-and-requirejs),” James Burke
* “[jQuery’s Best Friends](http://jquerysbestfriends.com/#slide1),” Alex Sexton
* “[Managing Dependencies With RequireJS](http://www.angrycoding.com/2011/09/managing-dependencies-with-requirejs.html),” Ruslan Matveev
