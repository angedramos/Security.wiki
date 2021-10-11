First, make sure Wampserver is running and copy this link on your browser:

http://localhost/Security-main/SQL_Injection/NonProtection_SQL_Injection/

Click where the WA(Web Application) indicates.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zmCxB2R/1.png" alt="1" border="0"></a>

Now, Testing if this WA is protected against SQL Injection we try this simple command:

Title Field

> **' or '1' ='1**

In this case, we're doing a Blind SQL Injection, which means that asks the database true or false questions and determines the answer based on the applications response.

Description Field

> **'; ALTER TABLE product RENAME Hacked; SELECT * FROM `product` where '1'='1**

By adding this sentence it will executed more than one query and one of those is Rename a Database Table "product" to "Hacked".
If we save it and go to **http://127.0.0.1/phpmyadmin/** (_if it's necessary, write **root** in username and access_) and reload.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/gM5MR3G/sqlcambio2.png" alt="sqlcambio2" border="0"></a>

We'll see the table named "**product**" has changed to "**hacked**" in the Database "**products_sql**".

<a href="https://imgbb.com/"><img src="https://i.ibb.co/92LBr2q/sqlcambio3.png" alt="sqlcambio3" border="0"></a>

_Tip: if you want change the table's name back, click on table "hacked":_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/92LBr2q/sqlcambio3.png" alt="sqlcambio3" border="0"></a>

Go to operations

<a href="https://ibb.co/njGzrDD"><img src="https://i.ibb.co/RcFz2CC/rename1.png" alt="rename1" border="0"></a>

and write "**_product_**" in rename table to

<a href="https://ibb.co/cJjXJwc"><img src="https://i.ibb.co/31nY1vy/rename2.png" alt="rename2" border="0"></a>