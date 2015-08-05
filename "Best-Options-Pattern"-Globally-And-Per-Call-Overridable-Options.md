# "Best Options Pattern" Globally And Per Call Overridable Options

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

For our next pattern, we’ll look at an optimal approach to configuring options and defaults for a plugin. The way most of us are probably familiar with defining plugin options is to pass through an object literal of defaults to `$.extend()`, as demonstrated in our basic plugin boilerplate.

If, however, we’re working with a plugin with many customizable options that we would like users to be able to override either globally or on a per-call level, then we can structure things a little more optimally.

Instead, by referring to an options object defined within the plugin namespace explicitly (for example, `$fn.pluginName.options`) and merging this with any options passed through to the plugin when it is initially invoked, users have the option of either passing options through during plugin initialization or overriding options outside of the plugin (as demonstrated here).

1. **[Code](https://github.com/jquery-boilerplate/patterns/blob/master/patterns/jquery.best.options.plugin-boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/jquery-patterns/blob/master/demos/index-best-options.html)**

### Further Reading

* [jQuery Pluginization](http://benalman.com/talks/jquery-pluginization.html) and the [accompanying gist](https://gist.github.com/472783/e8bf47340413129a8abe5fac55c83336efb5d4e1), Ben Alman