First, make sure Wampserver is running and copy this link on your browser:

_http://localhost/Security-main/XSS/NonProtection_XSS/_

To start with the example just click where the WA(Web Application) indicates.

<a href="https://ibb.co/tCwQ0vX"><img src="https://i.ibb.co/3h54xjz/n1.png" alt="n1" border="0"></a>

You'll see a simple form where both inputs are required.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/yBgsCtX/n2.png" alt="n2" border="0"></a>

Now, Most of modern browsers are protected against XSS (as Chrome, Safari, etc...) but if you're using an old one, then XSS 
could be operational.

As you can see, we're trying to send a script where description input is.
 
<a href="https://imgbb.com/"><img src="https://i.ibb.co/SxqqLD6/n3.png" alt="n3" border="0"></a>

If we save it and go to "All registered products", we'll see that script was executed which it's a big risk for this WA if it manages sensitives data like Password, Credit Number, etc. This type of attack is an "Stored XSS" because the script is kept in server.

<a href="https://ibb.co/dGRN5bn"><img src="https://i.ibb.co/RzqXDhL/n4.png" alt="n4" border="0"></a>