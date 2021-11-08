_In this section, you're going to see show how to protect the web application from SQL Injection._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/SQL_Injection/Protection_SQL_Injection/_ (Skip if you're already on this page)

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YZ9pHNz/n1.png" alt="n1" border="0"></a>

4. Copy the following commands on their respective fields:

Title Field

> **' or '1' ='1**

_In this case, you're doing a **Blind SQL Injection**, which asks the database true or false questions and determines the answer based on the application's response._

Description Field

> **'; ALTER TABLE product RENAME Hacked; SELECT * FROM `product` where '1'='1**

_By adding this sentence, it will execute more than one query, and one of those is to Rename a Database Table "product" to "Hacked"._

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vZVcmbP/n2.png" alt="n2" border="0"></a>

5. Click on Save.

6. _Click on "All Registered Products"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QC45CxH/n7.png" alt="n7" border="0"></a> 

<a href="https://ibb.co/3mJT7mq"><img src="https://i.ibb.co/RT5g9Tm/SEESL.jpg" alt="SEESL" border="0"></a>

**As you can see, the sentence was saved with many reversed bars, which doesn't allow the execution of the SQL Query to prevent external attacks.**

You can check it on the Database:

_Go to http://127.0.0.1/phpmyadmin/ (If there's inactivity just write in username **_root_** and click on "Go")._

_1. Expand "**products**"_

_2. Expand "**products_sql**"_

_3. Click on "**product**" (The last query did not change the table's name, so it's protected against SQL Injection)_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/KKmJsv0/vvvaca.png" alt="vvvaca" border="0"></a>

_You'll see the data_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/nnwBH8x/capturenew.jpg" alt="capturenew" border="0"></a>

## **Applied code to protection**

We use a function called _**mysqli_real_escape_string**_, which puts first reversed bars to many characters. This function should be used
to make data secure to send a SQL query.

<a href="https://ibb.co/F7DSkh3"><img src="https://i.ibb.co/NYy8gFC/codesql.png" alt="codesql" border="0"></a><