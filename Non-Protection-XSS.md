In this section, you're going to see how vulnerable is this web application by injecting Malicious Javascript code.

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/XSS/NonProtection_XSS/_ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Dkdgd96/n1.png" alt="n1" border="0"></a>

4. Write whatever you want on Title Field and copy the following code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

<a href="https://imgbb.com/"><img src="https://i.ibb.co/NLqyfB1/n2.png" alt="n2" border="0"></a>

5. Save and click on _"**All Registered Products**"._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/crKbH30/registered.jpg" alt="registered" border="0"></a>

You'll see this alert:

<a href="https://ibb.co/frm9j93"><img src="https://i.ibb.co/mhQ0f0n/Untitled.png" alt="Untitled" border="0"></a>

Click on "Ok"

<a href="https://imgbb.com/"><img src="https://i.ibb.co/2tXDZyz/nochange.jpg" alt="nochange" border="0"></a>

You'll see that script was executed which it's a considerable risk for this Web Application if manages sensitive data like Passwords, Credit Numbers, etc. 

This type of attack is a "_Stored XSS_" because the script is kept in the server, which means every time you click on _"**All Registered Products**"_ the script will always be executed.

So you need to delete that data stored in the Database.

_Go to http://127.0.0.1/phpmyadmin/ (If there's inactivity just write in username **_root_** and click on "Go")._

_1. Expand "**products**"_

_2. Expand "products_xss"_

_3. Click on "**product**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tBkS32F/nuevoxsspro.png" alt="nuevoxsspro" border="0"></a>

Finally, click on **Delete**

<a href="https://ibb.co/yqJbjpb"><img src="https://i.ibb.co/Wf1YJ0Y/deletexss2.png" alt="deletexss2" border="0"></a>


