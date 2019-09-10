# JQuery

## What is JQuery?
JQuery is a JavaScript library that allows you to find elements using CSS selectors.
JQuery function can be called using this shorthand $().
JQuery is similar to DOM queries, but syntax is much simpler.
When using jQuery methods to do something with the elements, firstly create a jQuery object then use member operator to connects jQuery object with jQuery methods together. Each jQuery method has parameter(s) to specify what to do with the JQuery object that has been selected.
In HTML files, add jQuery script tag before JavaScript file tag before closing </body> tag. The reason why this is put at the bottom of the HTML file before closing </body> tag is because when the browser loads the script it will not affect the rendering of the rest of the page. Whenever possible, consider using alternatives to scripts so the page can load faster.

## Why Use JQuery?
JQuery selectors are easier to use and require less code than DOM methods. jQuery also can be more accurate about selecting elements.
JQuery has methods that can be used to perform common tasks easier, such as loop through elements, add/remove elements from DOM tree, handle events…
Another reason why you should use jQuery is because jQuery is built to automatically handles the inconsistency between browsers, therefore jQuery can be run cross-browsers.

## JQuery Selection and Methods
When selector returns only one element, jQuery object contains only one reference to the element node. When more elements are returned from selector, jQuery object contains an array of all the nodes that are selected.
JQuery methods can set data of the elements that are selected. If multiple elements are selected, jQuery methods update all of the elements together.
Multiple jQuery methods can be run for one selection by using dot notation to separate each method. This process is called chaining.
When a jQuery selection is created, the jQuery object holds references, more specifically - locations, to the elements rather than creating copies of them.

## Lists of Some Common jQuery Methods
.ready() - checks if the page is ready for your codes to work with. This method checks if the page is finished loading, the function inside the parentheses of the ready() is run.

### Changing/Updating Content
.html() or .text() - these two methods both retrieve and update the content of the elements. Both methods can take a string as a parameter.
.replaceWith() and .remove() - these two methods are similar to the methods above that are used to update the content of element(s). .replaceWith() method can take a string as a parameter.

### Inserting Elements
.before() - to add content to the page that goes before the selected element(s).
.after() - to add content to the page that goes after the selected element(s).
.prepend() - inside the selected element(s), add content to the front of the element(s).
.append() -  inside the selected element(s), add content to the back of the element(s).

### Getting and Setting Attribute Values
.attr() - this method is used to get and set an attribute and its value that is specified inside the parentheses of the selected element(s).
.removeAttr() - this removes the specified attribute and its value from the selected element(s).
.addClass() - add a new value to the existing value of the class attribute of the selected element(s). All the existing values will not be overwritten.
.removeClass() - remove a value from the class attribute that is being specified inside the parentheses of the selected element(s).

### Getting and Setting CSS Properties
.css() - this allows you to retrieve and set the values of the selected CSS properties. Inside the parentheses of .css(), specify the properties and values that you want to update to and use comma to separate the two parameters CSS properties and values.
When setting multiple CSS properties inside one .css() method, use object literal notation to specify all the CSS properties and their values within curly braces inside the parentheses.

### Each Element
.each() - this is jQuery's functionality of a loop on a selection of elements, which allows you to perform one or more statements on each of the elements that is returned by a selector.
this or $(this) - as .each() method goes through the elements in a selection, this can be used to access the current element.

### Event Method
.on() - this is the event handling function of jQuery that takes in parameters which are the triggering event and the functions that you want to run on selected element(s). Inside the curly braces after the two parameters, write codes for the function that you want to run once the event has been triggered.

### Event Object
Every event handling function receives an event object which has methods and properties relates to the event.
Inside the event handling function, use the name in the function parentheses to reference the event object, and use dot notation to access the event object's properties and methods.