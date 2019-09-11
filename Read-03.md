# Handlebars.js
This is a JavaScript library that allows you to build semantic templates effectively. Handlebars.js is used to separate the generation of HTML DOM manipulation from the rest of the JavaScript codes. Once this is downloaded, add handlebars.js inside <script> tags just like any other script files in your HTML.

Inside the <script> tags of handlebars.js, make sure you add "type attribute" so the browser knows what this file is and so does not treat it the same way as JavaScript files.

### Template
Syntax of handlebars.js is easy to use. It can contain HTML, text, and handlebars expressions. Expressions are wrapped in double or triple curly braces. In JavaScript, you can use or not use jQuery to grab the elements that you want to manipulate and put this into a template, then you append the template to HTML.

### Expressions
Use double curly braces {{ }} to print out escaped HTML which means the HTML tags will be printed out too. When you want to print just raw HTML you need to use triple curly braces expression {{{ }}}.

Example:

Using {{}} brackets will result in escaped HTML: <button> Hello </button>

Using {{{}}} will leave the context as it is:  Hello  (imagine this is a real button that can be clicked on)

### Context
Handlebars allows you to look up elements that you specify inside {{ }}, and inside the elements handlebars find, it can look up properties and values of the found elements.

Example:

  {{#each people}}  // This asks handlebars to find elements called "people". #each is a helper to specify that you want handlebars to find each people and do what is below before move to next people it finds.

    <p>{{firstName}} {{lastName}}</p>  // Inside each people it finds, find the values of properties firstName and lastName of people one by one until all people have been found and all their properties are found.

  {{/each}}

### Helpers
Handlebars does not allow you to write JavaScript directly within templates, so it gives you helpers to help you write JavaScript functions. Helpers are specified within double curly braces.

Example:

      The {{capitalize this.name}} says   // what is inside {{ }} is helper that capitalize the name of this object instance

      {{#if this.noise}}  // #if helper is a block helper which is similar to regular helper but needs an opening and a closing tag

        "{{this.noise}}".

      {{else}}  // This is a regular helper so it does not need a closing tag

        nothing since it's a {{this.name}}.

      {{/if}}  // Closing tag of helper #if

 

### Block Helpers vs Regular Helpers
Block helpers allow you to modify the HTML and content that are wrapped around. Block helpers can be reused like the example above. It goes through all the object instances and modify things again and again for each instance.

 

# Flexbox
**justify-content:** horizontal positions

flex-start; flex-end; center; space-between; space-around; space-evenly

**align-items:** vertical positions

flex-start; flex-end; center; baseline; stretch

**align-self:** vertical positions

flex-start; flex-end; center; baseline; stretch

**order:** default order number is 0, assign an integer of bigger or less than 0 to determine the order

**flex-direction:** the direction of how thing flow

row; row-reverse; column; column-reverse

**flex-wrap:** wrap all contents into one line or not

nowrap; wrap; wrap-reverse

**flex-flow:** the shorthand of flex-wrap and flex-direction. Put two values after this property and use space in between

**align-content:** vertical positions      

flex-start; flex-end; center; space-between; space-around; space-evenly; stretch

**flex-grow:** set proportions of flex items. Assign a number to it so the remaining space in the container will be distributed equally

**flex-shrink:** same concept as flex-grow, but items shrink instead of grow

**flex-basis:** This defines the default size of an element before the remaining space is distributed. It can be a length (%, em…) or a word (auto)

**flex:** this is a shorthand for flex-grow, flex-shrink, and flex-basis