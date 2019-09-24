# EJS Partials
When there are codes that we reuse over and over again, we should use Partials so that we can run the same codes across multiple views. You just need to define the reusable codes in a file and when every time you need it just call the file using ejs.

For example, nav bar and footer bar appear to be the same for both home and post views. 

**Partial** files need to be stored inside view folder. It should be like this: **views/partials/filename.ejs.** 
The file should only contain HTML for the home and post pages and all the contents will be rendered by JavaScript using ejs.'

EJS template is always surrounded by **<% %>** delimiters. To call the file inside a html tag, use **<%- include( PARTIAL_FILE ) %>** to call the file.

# EJS YouTube Tutorial
EJS partials can be a nav bar, header, footer of html files that the codes are reused across all of the site. 

In index.ejs file:

<%- body %>

<%- includes ('partials/onepartial') %>   // Inside is a file name

And in this file, put what you want to render here, then the data will be rendered by ejs to show on index.ejs file.