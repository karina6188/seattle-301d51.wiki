## Client Side
< form >
attributes: action & method

**action attribute**
This attribute defines where the data gets sent. A valid URL must be provided. When sending data to the server, we use a relative URL on the server. 

For example: < form action="/searches" >

**method attribute**
The most common methods are **GET** method and **POST** method.
Each time you want to reach a resource on a website, the browser sends a request to a URL to get it.

**GET vs POST**

Get is asking the server to get something for the browser. In this case, the browser sends an empty body. Because the body is empty, if a form is sent using this method the data sent to the server is appended to the URL.

Post is asking the server to _look at the request_ it got then send back an appropriate result. By using POST method, the data is appended to the body of the HTTP request (request.body). The data sent with this method will be included in request body instead of being appended to URL.

That being said, if you want to send a password or content-sensitive data, do not use GET method because the data is appended to the URL.

## Server Side

**Handling data**
The server receives a string that will be parsed in order to get the data as a list of key/value pairs.

### Data sent in a form
**button**
Defines a clickable button.

**fieldset**
This defines a group of controls within a form.

**form**
Defines an interactive form with controls.

**< form action attribute >**
Defines which URL the form's information is sent to when submitted. When sending data from front end to back end, the URL for action attribute is usually a route URL on the server.

**< form method attribute >**
Defines the HTTP method used when submitting the form. Usually it is GET or POST method.

**< form name attribute >**
The form's name when sent to the server. This is useful when multiple forms are present on the same web page.

**input**
Defines an interactive control within a web form. The type of the form input is required to be specified. The input type can be text, email, number, checkbox, radio, submit, and name.

**< input name attribute >**
The name attribute for input tags is required and useful when you want to select information to grab from the data sent from front end. 
In the server, you can grab information by targeting the names of the input tags. For example: request.body.search, this means you want to grab data from request body with the input tag name attribute to be "search".

**legend**
Defines a caption for a parent's content.

**textarea**
Defines a multi-line text box within a web form.