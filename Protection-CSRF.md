First, make sure Wampserver is running and copy this link on your browser:

http://localhost/Security-main/CSRF/Protection_CSRF/

Click where the WA(Web Application) indicates.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zmCxB2R/1.png" alt="1" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1f0cPyr/1.png" alt="1" border="0"></a>

On your browser copy _**http://localhost/Security-main/CSRF/Protection_CSRF/hacker.php**_ and try to add a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/D8jyc8r/2.png" alt="2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YjQdJsX/3.png" alt="3" border="0"></a>

When we try to save it, WA will show a message "CSRF Token Not Found", ¿Why?.
Because this is the way to verify that all necessary data comes from the expected page and not from third ones.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6P3pKZN/4.png" alt="4" border="0"></a>

_**What's the Difference?**_

We generate a random code named "token"

<a href="https://imgbb.com/"><img src="https://i.ibb.co/y8WMmqG/5.png" alt="5" border="0"></a>

Now we put it in the respective HTML page with attribute "hidden"

<a href="https://ibb.co/ZTXXBg1"><img src="https://i.ibb.co/Bs33y6K/5-5.png" alt="5-5" border="0"></a>

Finally validate if token exists and is equal to the generated one to execute the SQL Query.

<a href="https://ibb.co/FKFRpYp"><img src="https://i.ibb.co/g3xkYWY/codecsrf.png" alt="codecsrf" border="0"></a>
