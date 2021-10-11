First, make sure Wampserver is running and copy this link on your browser:

http://localhost/Security-main/SQL_Injection/Protection_SQL_Injection/

Click where the WA(Web Application) indicates.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zmCxB2R/1.png" alt="1" border="0"></a>

If we try to enter this:

Title Field

> **' or '1' ='1**

Description Field

> **'; ALTER TABLE product RENAME Hacked; SELECT * FROM `product` where '1'='1**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/gM5MR3G/sqlcambio2.png" alt="sqlcambio2" border="0"></a>

If we save the last sentence, go to **[PHPMyAdmin](http://127.0.0.1/phpmyadmin/)** and reload it, we'll see there is no recent changes.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Gd7mpb6/nuevo.png" alt="nuevo" border="0"></a>

What's the Difference?

We use a function called _**mysqli_real_escape_string**_ which puts first reversed bars to many characters, this function should be used
to make data secure to send a SQL query.

<a href="https://ibb.co/F7DSkh3"><img src="https://i.ibb.co/NYy8gFC/codesql.png" alt="codesql" border="0"></a><