In this section we'll show how vulnerable is this web application by injecting SQL Code.

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/SQL_Injection/NonProtection_SQL_Injection/_

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YZ9pHNz/n1.png" alt="n1" border="0"></a>

4. Copy the next commands on its respective blank:

Title Field

> **' or '1' ='1**

Description Field

> **'; ALTER TABLE product RENAME Hacked; SELECT * FROM `product` where '1'='1**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vZVcmbP/n2.png" alt="n2" border="0"></a>

5. Click on Save.

_Note: If you click on "All Registered Products" you'll see this error_

<a href="https://ibb.co/fr5nzp9"><img src="https://i.ibb.co/P1n9vhM/n3.png" alt="n3" border="0"></a>

This happens because you just rename the table from _"product"_ to _"hacked"_

6. Go to **http://127.0.0.1/phpmyadmin/** and check the Database "products_sql".

<a href="https://imgbb.com/"><img src="https://i.ibb.co/92LBr2q/sqlcambio3.png" alt="sqlcambio3" border="0"></a>

We'll see the table named "**product**" has changed to "**hacked**", Now Changes its name back.

7.

_Tip: if you want change the table's name back, click on table "hacked":_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/92LBr2q/sqlcambio3.png" alt="sqlcambio3" border="0"></a>

Go to operations

<a href="https://ibb.co/njGzrDD"><img src="https://i.ibb.co/RcFz2CC/rename1.png" alt="rename1" border="0"></a>

and write "**_product_**" in rename table to

<a href="https://ibb.co/cJjXJwc"><img src="https://i.ibb.co/31nY1vy/rename2.png" alt="rename2" border="0"></a>


In this case, we're doing a Blind SQL Injection, which means that asks the database true or false questions and determines the answer based on the applications response.

By adding this sentence it will executed more than one query and one of those is Rename a Database Table "product" to "Hacked".