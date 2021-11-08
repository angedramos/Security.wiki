_In this section, you're going to see how to protect against a CSRF Attack._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/CSRF/Protection_CSRF/_ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YZ9pHNz/n1.png" alt="n1" border="0"></a>

You can add a product with no trouble. The real thing is to prevent someone else can adding a product from other places different to
the excepted page.

4. Copy _**http://localhost/Security-main/CSRF/Protection_CSRF/hacker.php**_ on another browser tab, and you'll see a similar Web Application with remarkable differences.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/J5H0bVZ/n1.png" alt="n1" border="0"></a>

5. Add whatever you want (Both fields are required) and save it.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/8rzkRLc/n2.png" alt="n2" border="0"></a>

When you try to save it, the Web Application will show a message "CSRF Token Not Found" ¿Why?.
Because the token is the way to verify that all necessary data comes from the expected page and not from third ones. So, you won't be able to add data from that hacked web application.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6P3pKZN/4.png" alt="4" border="0"></a>

## **Applied code to protection**

We generate a random code-named "token"

<a href="https://imgbb.com/"><img src="https://i.ibb.co/y8WMmqG/5.png" alt="5" border="0"></a>

Now we put it in the respective HTML page with the attribute "hidden"

<a href="https://ibb.co/ZTXXBg1"><img src="https://i.ibb.co/Bs33y6K/5-5.png" alt="5-5" border="0"></a>

Finally, validate if the token exists and is equal to the generated one to execute the SQL Query.

<a href="https://ibb.co/FKFRpYp"><img src="https://i.ibb.co/g3xkYWY/codecsrf.png" alt="codecsrf" border="0"></a>
