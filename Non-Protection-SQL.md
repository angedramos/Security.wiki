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

We'll see one of our Database table has changed.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/FYLbRRz/sqlcambio.png" alt="sqlcambio" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/92LBr2q/sqlcambio3.png" alt="sqlcambio3" border="0"></a>