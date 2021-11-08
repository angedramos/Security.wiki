_In this section, you're going to see how vulnerable is this web application by injecting SQL Code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://localhost/Security-main/SQL_Injection/NonProtection_SQL_Injection/_ (Skip if you're already on this page)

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

_Note: If you click on "All Registered Products", you'll see this error_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/q5gw34R/sqlnonss.jpg" alt="sqlnonss" border="0"></a>

<a href="https://ibb.co/fr5nzp9"><img src="https://i.ibb.co/P1n9vhM/n3.png" alt="n3" border="0"></a>

This happens because you renamed the table from _"product"_ to _"hacked"._ Which it's a big risk that anyone can modify the Web application's data and structure from the client-side (The form). 

_So, for this project, you need to rename the table:_

_Go to http://127.0.0.1/phpmyadmin/ (If there's inactivity just write in username **_root_** and click on "Go")._

_1. Expand "**products**"_

_2. Expand "products_sql"_

_3. Click on "**hacked**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/TtjVBC7/nosqlqq.png" alt="nosqlqq" border="0"></a>

Click on **Operations** Tab

<a href="https://ibb.co/Ch9vccg"><img src="https://i.ibb.co/r4pMjjY/new33334.png" alt="new33334" border="0"></a>

Search for a section named "**Table Options**", inside that section look for "**Rename table to**",  erase the name "**hacked**" and write "**product**", then click on "**Go**."

<a href="https://ibb.co/bzfN2BB"><img src="https://i.ibb.co/zGkP7RR/new333345.png" alt="new333345" border="0"></a>
