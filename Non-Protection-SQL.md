To start with the example just click where the WA(Web Application) indicates.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zmCxB2R/1.png" alt="1" border="0"></a>

Now, Testing if this WA is protected against SQL Injection we try this simple command:

Title Field

> **' or '1' ='1**

In this case, we're doing a Blind SQL Injection, which means that asks the database true or false questions and determines the answer based on the applications response.

Description Field

> **'; ALTER TABLE modernproducts RENAME Hacked; SELECT * FROM `oldproducts` where '1'='1**

By adding this sentence it will executed more than one query and one of those is Rename a Database Table "modernproducts" to "Hacked".
If we save it and go to **http://127.0.0.1/phpmyadmin/** (_if it's necessary, write **root** in username and access_) and reload.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YDjpcc5/2.png" alt="2" border="0"></a>

We'll see one of our Database table has changed.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zm2b04s/3.png" alt="3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/4fF5ZWH/4.png" alt="4" border="0"></a>