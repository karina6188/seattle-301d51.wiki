## What is Node.js
### Definition

The easiest to understand definition for Node.js is that Node.js is a program we can use to execute JavaScript on our computers. In other words, it’s a JavaScript runtime. Node is built on Google Chrome's V8 JavaScript engine. Node.js is built to have excellent compatibility to support ES6.

Node.js comes with a built-in console module that you can display console.log messages in a terminal window directly by running this command in your terminal: node filename.js.

[Inside filename.js, put console.log('Hello, World!');]

[In your terminal, after run command node filename.js, it prints Hello, World! in your terminal.]

### npm
Npm is the world's largest Software Library(Registry). It is also a package manager/installer that comes bundled with Node.

To install a JavaScript package globally, run _npm install -g package-name_ in your terminal. After -g is where you put the package name.

To install a package locally, first run _npm init -y_ in your terminal. This will automatically create a package.json file in the same folder where you currently at.
Then run _npm install package-name --save_ to install a package locally and save it as a project dependency.
After this step, a folder called node_modules will be created automatically, and this where npm saved the package and any libraries that the package depends on.

Inside the package.json file, there is a list under the dependencies field that shows all the packages you project depends on here. That means if someone clone your project, they can use npm to install whatever package it needs to run your project.

**Npm is used to install and Node.js is to run various build tools for JavaScript.**

### Node.js on Server
Node.js lets you run JavaScript on server. It allows a more efficient way to process requests in an asynchronous behavior to process more connections at a time. When the server is processing a request and encounters a blocking I/O operation, it will register a callback before continuing to process the next event. Once the i/o operation has finished, the server goes back and execute the callback and continue to work on the original request. Node.js uses the libuv library to implement the asynchronous behavior.

### Node.js Advantages
Some of the most valuable advantages of Node.js are it's speed, scalability, the fact that the codes are shareable between the server and the client, and it speaks JSON. JSON is the data exchange format on the Web. When using Node, data can flow between layers without the need to be reformatted. You can have one syntax from browser to server to database.