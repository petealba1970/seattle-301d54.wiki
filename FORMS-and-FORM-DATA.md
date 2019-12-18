                                  FORMS

BUTTON defines a clickable button.

NAME defines the unique identifier for that button within the form. It allows the server to access each button's value when submitted. ex"submit_button"

The name value must be unique within the context of a <form> container.
It can only contain alphanumeric characters a-z A-Z 0-9 and some special characters like - _… but no space.

TYPE defines the button type.
"submit"
The button sends the form data to the server.

"reset"
The button resets the form.

FIELDSET defines a group of controls within a form.

ACTION defines which URL the form's information is sent to when submitted.  "/contact"

METHOD defines the HTTP method used when submitting the form. ex.  "get"   "post"

NAME The form's name when sent to the server. Useful when multiple forms are present on the same web page.
"sign_up_form"
                                
                                          SENDING FORM DATA
On the client side, an HTML form is nothing more than a convenient user-friendly way to configure an HTTP request to send data to a server. This enables the user to provide information to be delivered in the HTTP request.

The ACTION attribute defines where the data gets sent. Its value must be a valid relative or absolute URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form; the current page.
In this example, the data is sent to an absolute URL — https://example.com: 
                                              <form action="https://example.com">

The METHOD attribute
The method attribute defines how data is sent. The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common HTTP request methods are the GET method and the POST method.

The GET method is the method used by the browser to ask the server to send back a given resource: "Hey server, I want to get this resource." 

The POST method is a little different. It's the method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request: "Hey server, take a look at this data and send me back an appropriate result." If a form is sent using this method, the data is appended to the body of the HTTP request.

If you need to send a password (or any other sensitive piece of data), never use the GET method or you risk displaying it in the URL bar, which would be very insecure.
If you need to send a large amount of data, the POST method is preferred because some browsers limit the sizes of URLs. In addition, many servers limit the length of URLs they accept.