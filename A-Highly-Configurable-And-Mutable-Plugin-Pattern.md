# A Highly Configurable And Mutable Plugin Pattern

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

In this pattern, similar to Alex Sexton's prototypal inheritance plugin pattern, logic for our plugin isn’t nested in a jQuery plugin itself. We instead define our plugin logic using a constructor and an object literal defined on its prototype. jQuery is then used for the actual instantiation of the plugin object.

Customization is taken to the next level by employing two little tricks, one of which we’ve seen in previous patterns:

* Options can be overridden both globally and per collection of elements/
* Options can be customized on a **per-element** level through HTML5 data attributes (as shown below). This facilitates plugin behavior that can be applied to a collection of elements but then customized inline without the need to instantiate each element with a different default value.
We don’t see the latter option in the wild too often, but it can be a significantly cleaner solution (as long as we don’t mind the inline approach). If wondering where this could be useful, imagine writing a draggable plugin for a large set of elements. We could go about customizing their options as follows:

```javascript
$( ".item-a" ).draggable( {"defaultPosition":"top-left"} );
$( ".item-b" ).draggable( {"defaultPosition":"bottom-right"} );
$( ".item-c" ).draggable( {"defaultPosition":"bottom-left"} );
//etc
```

But using our patterns inline approach, the following would be possible:

```javascript
$( ".items" ).draggable();
```

```html
<li class="item" data-plugin-options="{"defaultPosition":"top-left"}"></div>
<li class="item" data-plugin-options="{"defaultPosition":"bottom-left"}"></div>
```

And so on. We may well have a preference for one of these approaches, but it is just another variation worth being aware of.

1. **[Code](https://github.com/jquery-boilerplate/patterns/blob/master/patterns/jquery.highly-configurable.plugin.boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/jquery-patterns/blob/master/demos/index-highly-configurable.html)**

### Further Reading

* “[Creating Highly Configurable jQuery Plugins](http://markdalgleish.com/2011/05/creating-highly-configurable-jquery-plugins/),” Mark Dalgleish
* “[Writing Highly Configurable jQuery Plugins, Part 2](http://markdalgleish.com/2011/09/html5data-creating-highly-configurable-jquery-plugins-part-2/),” Mark Dalgleish