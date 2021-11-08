_In this section, you're going to see how vulnerable is this web application if the Web Application doesn't authenticate the real user._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/CSRF/NonProtection_CSRF/_ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YZ9pHNz/n1.png" alt="n1" border="0"></a>

You can add a product with no trouble. The real thing is to prevent someone else can adding a product from other places different to
the excepted page.

4. Copy _**http://localhost/Security-main/CSRF/NonProtection_CSRF/hacker.php**_ on another browser tab, and you'll see a similar Web Application with remarkable differences.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/J5H0bVZ/n1.png" alt="n1" border="0"></a>

_Now, Here start the identity theft:_

5. Write whatever you want (Both Fields are required) and click on Save

<a href="https://imgbb.com/"><img src="https://i.ibb.co/8rzkRLc/n2.png" alt="n2" border="0"></a>

6. Click on "**Add Product**", this will redirect you to the original form

<a href="https://imgbb.com/"><img src="https://i.ibb.co/df3sMBn/addproduct.jpg" alt="addproduct" border="0"></a>

7. Click on "**All Registered Products**".

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QC45CxH/n7.png" alt="n7" border="0"></a> 

As you can see, the data was saved, which indicates Web Application doesn't have a way the verify the real user.

<a href="https://ibb.co/pXncz7V"><img src="https://i.ibb.co/zfNpRM9/n8.jpg" alt="n8" border="0"></a>

You can check it on the Database:

_Go to http://127.0.0.1/phpmyadmin/ (If there's inactivity just write in username **_root_** and click on "Go")._

_1. Expand "**products**"_

_2. Expand "**products_csrf**"_

_3. Click on "**product**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/pJr2NYg/csrfd.png" alt="csrfd" border="0"></a>

You can see the data added from the hacked Web Application:

<a href="https://ibb.co/n0dDqMY"><img src="https://i.ibb.co/RSrCGTs/Untitled-Diagram-Page-2-drawio-3.png" alt="Untitled-Diagram-Page-2-drawio-3" border="0"></a>

**With this project, you were able to forge the Original User's Identity by adding data from another place.**