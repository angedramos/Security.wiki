In this section, you're going to see how to protect against XSS, so all our data will be safe.

## Execution

1. Make sure Wampserver or Xampp is running

2. Copy this link on your browser: http://localhost/Security-main/XSS/Protection_XSS/ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Dkdgd96/n1.png" alt="n1" border="0"></a>

4. Write whatever you want on Title Field and copy the next code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

<a href="https://imgbb.com/"><img src="https://i.ibb.co/NLqyfB1/n2.png" alt="n2" border="0"></a>

5. Save and click on _"All Registered Products"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/crKbH30/registered.jpg" alt="registered" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Fm4mwmg/Capture3.png" alt="Capture3" border="0"></a>

As you can see, the Web application removed the labels "**<script>**". This will help to protect the Web Application against XSS because script labels will not be executed both in the form or database".

Check it on the Database:

_Go to http://127.0.0.1/phpmyadmin/ (If there's inactivity just write in username **_root_** and click on "Go")._

_1. Expand "**products**"_

_2. Expand "products_xss"_

_3. Click on "**product**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tBkS32F/nuevoxsspro.png" alt="nuevoxsspro" border="0"></a>

_You'll see the data_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/ZVKdxct/444.png" alt="444" border="0"></a>

**_You don't have any script stored in the database._**

## **Applied code to protection**

We used this function **_strip_tags_** which will retire HTML and PHP labels from a string, in this case, from the description field

<a href="https://ibb.co/7CjntJS"><img src="https://i.ibb.co/2hWv37F/codexss.png" alt="codexss" border="0"></a>