_In this section, you're going to see show how vulnerable is this web application by injecting SQL Code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/SQL_Injection/Protection_SQL_Injection/_ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YZ9pHNz/n1.png" alt="n1" border="0"></a>

4. Copy the following commands on their respective fields:

Title Field

> **' or '1' ='1**

Description Field

> **'; ALTER TABLE product RENAME Hacked; SELECT * FROM `product` where '1'='1**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vZVcmbP/n2.png" alt="n2" border="0"></a>

5. Click on Save.

6. Go to **http://127.0.0.1/phpmyadmin/** and check the Database "products_sql".

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Gd7mpb6/nuevo.png" alt="nuevo" border="0"></a>

## **Applied code to protection**

We use a function called _**mysqli_real_escape_string**_, which puts first reversed bars to many characters. This function should be used
to make data secure to send a SQL query.

<a href="https://ibb.co/F7DSkh3"><img src="https://i.ibb.co/NYy8gFC/codesql.png" alt="codesql" border="0"></a><