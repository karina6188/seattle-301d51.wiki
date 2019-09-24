# EJS YouTube Tutorial
### Initial Set Up
1) npm init -y   // _Run this in terminal to set up all the stuff we need_
2) set up server in server.js   // _Including express, cors… (require('express') and set up routes_
3) set up bodyParser and path (require…) as well.
4) set up view
           app.set('view', path.join(_dirname, 'views'));
           app.set('view engine', 'ejs');   // _set view engine to ejs_
5) set up route for '/' directory and include response
6) set up app.listen PORT

### Render Data to HTML
Set up server.js to write codes that you want to render to front end, then at front end html file, create html tags to park your rendering using ejs **<%  %>**. If you are to display data, use **<%=  %>** .


# EJS Tutorial
Setting up server and routes that is ready to be used with EJS.

Response.render( ) will look in a **views folder** for the view. Therefore we only have to define **pages/index** since the full path is views/pages/index.

For reused codes across all of our site, we write these codes in three files: **head.ejs, header.ejs**, and **footer.ejs** so we only need to write these codes once and we can reuse them anywhere for our site.
Then you can call these files in **index.ejs** and **about.ejs**. Using Partials The syntax to use an EJS partial is: **<% include FILENAME %>**. The path to the partial is relative to the current file.

### Passing Data to Views
In server.js, first define routes (app.get or app.post). Then define what to render response.render( 'pages/index' ,  { tagline: tagline } );    // These are something to be rendered.
In index.ejs, put html tags where to receive the rendering.

# Google API Docs
Search URL: https://www.googleapis.com/books/v1/volumes?q=search+terms

**q** - Search for volumes that contain this text string. There are special keywords you can specify in the search terms to search in particular fields, such as:

**intitle:** Returns results where the text following this keyword is found in the title.

**inauthor:** Returns results where the text following this keyword is found in the author.

**inpublisher:** Returns results where the text following this keyword is found in the publisher.

**subject:** Returns results where the text following this keyword is listed in the category list of the volume.

**isbn:** Returns results where the text following this keyword is the ISBN number.

**lccn:** Returns results where the text following this keyword is the Library of Congress Control Number.

**oclc:** Returns results where the text following this keyword is the Online Computer Library Center number.

# EJS Docs
This is a template system for back end, like Handlebars is a template system for front end.  EJS is a simple templating language that lets you generate HTML markup with plain JavaScript.

### Tags
**<%**      'Scriptlet' tag, for control-flow, no output

**<%_**     ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it

**<%=**      Outputs the value into the template (HTML escaped)

**<%-**      Outputs the unescaped value into the template

**<%#**     Comment tag, no execution, no output

**<%%**      Outputs a literal '<%'

**%>**      Plain ending tag

**-%>**     Trim-mode ('newline slurp') tag, trims following newline

**_%>**     ‘Whitespace Slurping’ ending tag, removes all whitespace after it