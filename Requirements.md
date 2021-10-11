## Wampserver
1. Get Visual C++ library: https://support.microsoft.com/es-es/topic/descargas-m%C3%A1s-recientes-compatibles-de-visual-c-2647da03-1eea-4433-9aff-95f26a218cc0, it’s recommended to install both versions (x86 and x64):

<a href="https://ibb.co/RydxFy2"><img src="https://i.ibb.co/FVCSrV6/Wamplibraries.png" alt="Wamplibraries" border="0"></a>

2. Download WampServer: https://www.wampserver.com/en/, and install it:

* Choose the language.
* Accept the license.
* Choose these components: PHP, MariaDB, and MySQL

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6bSd2Mc/val2.png" alt="val2" border="0"></a>

* Choose folder destination (it should be Local Disk C) and then install.

* Change the browser (**Optional step**): 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJR9chf/val3.png" alt="val3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/26QnW6Y/googlecapture.png" alt="googlecapture" border="0"></a>


3. Start WampServer and wait for a few minutes until all services are running (green color means it):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

_If it does not work, **restart all services** or use another program:_
Xampp -> https://www.apachefriends.org/es/download.html 

4. Go to http://127.0.0.1/phpmyadmin/ and write in username **_root_**, after clicking on "**Go**" we’ll get access:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/cQWLxkH/Imagen6.png" alt="Imagen6" border="0"></a>

5. To create a Database click on **New**.

<a href="https://ibb.co/mC78NXv"><img src="https://i.ibb.co/KjHwKLN/Imagen7.png" alt="Imagen7" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/HBjsdFJ/databases-creation.png" alt="databases-creation" border="0"></a>

And write a name to create it (You need to create 3 Databases with next 3 ones):

* **_products_xss_**

* **_products_sql_**

* **_products_csrf_**

It should look like this:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Z6RCWJz/listDB.png" alt="listDB" border="0"></a>

Now, there are 2 ways to create a table in a Database:

### _**First Way:**_

Click on Any Database created and go to SQL

<a href="https://imgbb.com/"><img src="https://i.ibb.co/yQq10sp/table-creation.png" alt="table-creation" border="0"></a>

_Now copy the next code_:

DROP TABLE IF EXISTS `product`;
CREATE TABLE IF NOT EXISTS `product` (
  `id` int NOT NULL AUTO_INCREMENT,
  `title` varchar(200) NOT NULL,
  `description` varchar(500) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

<a href="https://ibb.co/TbZbCvZ"><img src="https://i.ibb.co/4YcYQmc/table-creation2.png" alt="table-creation2" border="0"></a>

and click on "**Go**" to create a table (Repeat this process on the other Databases)

### _**Second Way:**_

Click on Any database, on structure write: "**product**" in name and #**Columns** = 3 

<a href="https://ibb.co/5L29gqp"><img src="https://i.ibb.co/Wfs34S8/table-creationlong.png" alt="table-creationlong" border="0"></a> 

Now, follow the next Image and create it (Repeat this process on the other Databases)

<a href="https://ibb.co/1TJw05v"><img src="https://i.ibb.co/FzqjhMx/table-creation2long.png" alt="table-creation2long" border="0"></a>

# Execution

1. Download de project from GitHub (Download it as a .zip): https://github.com/angedramos/Security 

<a href="https://ibb.co/6N5bngP"><img src="https://i.ibb.co/nRSfgzc/github1.png" alt="github1" border="0"></a>

**Note: The next steps can be used for all project's executions.**

2. Once you've unzipped it, Go to **_Local Disk C->WAMP64->WWW_** and create a folder. For example, **"xsstest"** (It's important to avoid spaces and remember your folder's name).

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJHrB0y/Capture5.png" alt="Capture5" border="0"></a>

3. Now choose any folder from the project you've downloaded it, each folder has two more within, double-click on any of them and copy everything what's inside and copy into "xsstest".

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XpFcWTC/Capture6-1.png" alt="Capture6-1" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/VV1YJvN/Capture6-2.png" alt="Capture6-2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zQVj9xT/Capture6-3.png" alt="Capture6-3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/rmHR2yg/Capture6-4.png" alt="Capture6-4" border="0"></a>

4. Finally write **localhost/<your folder's name>** on your browser and you'll see the web application 

<a href="https://ibb.co/XjsQ04p"><img src="https://i.ibb.co/n6cGd0f/Capture7.png" alt="Capture7" border="0"></a>

<a href="https://ibb.co/nPNvpyB"><img src="https://i.ibb.co/HhfsZyC/Capture7final.png" alt="Capture7final" border="0"></a>

