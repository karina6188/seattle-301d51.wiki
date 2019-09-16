# Deploying a Simple Blog to Heroku
Use Node.js to build server-side and networking applications, then use Heroku cloud application platform to turn this local server into a world-wide server.
Once you create your own local server, you should be able to access it using http://localhost:PORT or http://your-local-IP-address-within-the-network.
Then use Heroku to deploy your server online to make it a world-wide server.

The whole process of creating a local server can be broken down into these steps:

1) Make sure you have Node.js installed on your computers or laptops.

2) Build out the scaffold of your server folder. This should include server.js, package.json, and HTML and CSS if you like.

3) Inside server.js, declare some variables including:

      var http = require("http");

      var fs = require("fs");

      var path = require("path");

      var mime = require("mime");

4) In package.json file, fill in with proper information. For example:

       { 

         "name" : "blog",

         "version" : "0.0.1",

         "description" : "My minimalistic blog",

         "dependencies" : {

         "mime" : "~1.2.7"

          }

       }

5) Run command [npm install] in your terminal. This will create node_modules folder and place all the files inside of it to resolve our dependencies.

6) Declare a function to handle error of 404, which should show an error message of 404 when the server can't find a page.

7) Declare a function to write the header and send the contents of the file when a page is found.

8) Create the HTTP server, which is to define the filepath to link to the file location inside of your server folder.

9) To start the server, we tell the server to listen to the port number. However, since we will use Heroku to deploy our server, we need to handle the port number to be either the port number Heroku dynamically assigned or the port number we assigned (in this case 3000).

10) Once the server is set up, edit your HTML, CSS, and/or JavaScript files.

11) To start your server locally, run this command in your terminal: node server.js (that will be node your-server-file-name)

12) When everything is done, we can now deploy this through Heroku.
    Here are the steps:

      a. In terminal, run [git init], this will initialize empty git repo in .git/folder.

      b. Run git A-C to commit the changes

      c. Then run [heroku create] to create an app in Heroku. Heroku will randomly generates a name for your app, and you can always change it later.


13) Now we are ready to deploy the project. Run [git push] to push all the files into the app you just created on Heroku.

14) Once it's deployed, run [heroku ps:scale web=1] to make sure at least one instance of app is running.

15) If you want to change the name of your app, run [heroku apps:rename put-new-app-name-here].

16) Now it's done! Open your Heroku app in your web browser by running this command [heroku open].

# Heroku: Getting Started with Node
Heroku is a cloud platform that lets companies build, deliver, monitor and scale apps.
First is to create an app on Heroku using your terminal. This creates a link between your local files to Heroku repo that will receive your source code. Heroku randomly generates a name for your app. You can change that to whatever you want.
Now your code is deployed. Make sure at least one instance of the app is running.

A URL link is generated for your app.
To see all the log history, type heroku logs --tail in your terminal.
To stop streaming the logs, press Control + C.
Procfile is a text file in the root directory of your app. You can declare commands you want to use to execute to start your app. Multiple commands can be specified in the procfile.

By default, Heroku deploys you app on a free dyno, which goes to sleep after a half hour of inactivity. You can upgrade to other dyno types to avoid dyno sleeping.
Run [npm init --yes], [npm install].
To start you app locally use [heroku local] command.
