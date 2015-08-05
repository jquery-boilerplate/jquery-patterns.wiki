# Prototypal Inheritance With The DOM To Object Bridge Pattern 

> From [Learning JavaScript Design Patterns](http://addyosmani.com/resources/essentialjsdesignpatterns/book/), a book by Addy Osmani.

As covered earlier, in JavaScript, we don’t have the traditional notion of classes that we would find in other classical programming languages, but we do have prototypal inheritance. With prototypal inheritance, an object inherits from another object. We can apply this concept to jQuery plugin development.

Yepnope.js author [Alex Sexton](http://alexsexton.com/) and jQuery team member [Scott Gonzalez](http://scottgonzalez.com/) have looked at this topic in detail. In sum, they discovered that for organized modular development, clearly separating the object that defines the logic for a plugin from the plugin-generation process itself can be beneficial.

The benefit is that testing our plugins code becomes significantly easier and we are also able to adjust the way things work behind the scenes without altering the way that any object APIs we implement are used.

In Sexton’s article on this topic, he implemented a bridge that enables us to attach our general logic to a particular plugin, which we’ve implemented in the pattern below.

One of the other advantages of this pattern is that we don’t have to constantly repeat the same plugin initialization code, thus ensuring that the concepts behind DRY development are maintained. Some developers might also find this pattern easier to read than others.

1. **[Code](https://github.com/jquery-boilerplate/patterns/blob/master/patterns/jquery.prototypal-inheritance.plugin-boilerplate.js)**
2. **[Usage](https://github.com/jquery-boilerplate/jquery-patterns/blob/master/demos/index-prototypal-inheritance.html)**

### Further Reading

* “[Using Inheritance Patterns To Organize Large jQuery Applications](http://alexsexton.com/?p=51),” Alex Sexton
* “[How to Manage Large Applications With jQuery or Whatever](http://www.slideshare.net/SlexAxton/how-to-manage-large-jquery-apps)” (further discussion), Alex Sexton
* “[Practical Example of the Need for Prototypal Inheritance](http://blog.bigbinary.com/2010/03/12/pratical-example-of-need-for-prototypal-inheritance.html),” Neeraj Singh
* “[Prototypal Inheritance in JavaScript](http://javascript.crockford.com/prototypal.html),” Douglas Crockford