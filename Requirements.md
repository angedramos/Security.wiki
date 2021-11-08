# Introduction

_In this section, you're going to set up all necessary programs to run the projects._
It's needed to use **Wampserver** or **Xampp** as a Database Manager.

# Installation

_Note_: _Install Wampserver or Xampp, It's not recommended to have both_

## Xampp

1. To install Xampp, click on this link: https://www.apachefriends.org/es/download.html and search the installer for your current O.S (The projects will be using version 7.3)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/RPQt9qy/xampp1.png" alt="xampp1" border="0"></a>

2. Once you've downloaded it, execute it and click on Next:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/fMn6LrQ/xampp0.png" alt="xampp0" border="0"></a>

3. Click on next (Make sure that everything is selected)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/q98GTnw/xampp2.png" alt="xampp2" border="0"></a>

4. Select the installation folder.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/yqfSjDJ/xampp3.png" alt="xampp3" border="0"></a>

5. Finally, select the language and click on Next to Install

<a href="https://imgbb.com/"><img src="https://i.ibb.co/17cgLFN/xampp02.png" alt="xampp02" border="0"></a>

_Note: If the firewall blocks any component, just allow access._

6. Find on your taskbar the Xampp icon (it may be on hidden icons) or write Xampp on your searcher and open it:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/kSnCfqf/xampp4medio.png" alt="xampp4medio" border="0"></a>

<a href="https://ibb.co/vdw6Kmf"><img src="https://i.ibb.co/5jMgfvC/xampp4nuevofin.png" alt="xampp4nuevofin" border="0"></a>

7. Active Apache and MySQL by clicking on **Start** 

<a href="https://ibb.co/Y3KwWQv"><img src="https://i.ibb.co/SP1Gxyq/xampp4.png" alt="xampp4" border="0"></a>

Note: Make sure **Apache** and **MySQL** are colored green once you've clicked Start so wait for seconds.

<a href="https://ibb.co/SvpspDN"><img src="https://i.ibb.co/h8v7vxs/xamppcheck.png" alt="xamppcheck" border="0"></a>

To check if it's working, copy this link: http://localhost/dashboard/ on your browser to see the dashboard provided by Xampp.

So, this is what it must show:

<a href="https://ibb.co/3CHZHBQ"><img src="https://i.ibb.co/Vq84825/finally.png" alt="finally" border="0"></a>

## Wampserver

1. Get Visual C++ library: https://support.microsoft.com/es-es/topic/descargas-m%C3%A1s-recientes-compatibles-de-visual-c-2647da03-1eea-4433-9aff-95f26a218cc0, it’s recommended to install both versions (x86 and x64):

<a href="https://ibb.co/RydxFy2"><img src="https://i.ibb.co/FVCSrV6/Wamplibraries.png" alt="Wamplibraries" border="0"></a>

2. Download WampServer: https://www.wampserver.com/en/, and install it:

* Choose the language.
* Accept the license.
* Choose these components: PHP, MariaDB, and MySQL.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6bSd2Mc/val2.png" alt="val2" border="0"></a>

* Choose folder destination and then install.

* Change the browser (**Optional step**): 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJR9chf/val3.png" alt="val3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/26QnW6Y/googlecapture.png" alt="googlecapture" border="0"></a>

3. Finish the Installation.

4. Find the Wampserver icon on your taskbar or searcher.

<a href="https://ibb.co/VSXFDDV"><img src="https://i.ibb.co/gTs0wwy/wamp1.png" alt="wamp1" border="0"></a>

Click on the icon, then click on "**Start All Services**" and wait for a few minutes until all services are running (green color means it):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

_If it does not work, **Restart all services**_.

To check if it's working, copy http://localhost/ on your browser. This is what it must show:

<a href="https://ibb.co/94ykMCw"><img src="https://i.ibb.co/dpkwhzb/wampcheck.png" alt="wampcheck" border="0"></a>

## Databases and Tables Creation

_In this section, you're going to create Databases and tables to store all data that it's necessary to test the projects_

1. Go to http://127.0.0.1/phpmyadmin/ and write in username **_root_*.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/k5ZW9H7/phpmyadmin.png" alt="phpmyadmin" border="0"></a>

2. Click on "Go".

3. To create a Database, click on **New**, write the name, and click on **create** (Leave the other fields as you see).

_Note: You need to create three Databases with these names:_

* **_products_xss_**

* **_products_sql_**

* **_products_csrf_**

<a href="https://ibb.co/BTwHRsT"><img src="https://i.ibb.co/ZcNRCTc/createdatabsse.png" alt="createdatabsse" border="0"></a>

After creating 3 Databases, It should look like this on the Left Side of PhpMyAdmin:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Z6RCWJz/listDB.png" alt="listDB" border="0"></a>

Now, there are two ways to create a table in a Database:

_(You'll need to repeat the process in the other Databases you've just created (products_sql, products_xss, products_csrf)_

### _**First Way:**_

1. Click on one of the three Databases you created and go to SQL Tab

<a href="https://ibb.co/1M9tbyH"><img src="https://i.ibb.co/3v09k6t/Capturefirst.png" alt="Capturefirst" border="0"></a>

2. Now copy the following code:

***

DROP TABLE IF EXISTS `product`;
CREATE TABLE IF NOT EXISTS `product` (
  `id` int NOT NULL AUTO_INCREMENT,
  `title` varchar(200) NOT NULL,
  `description` varchar(500) NOT NULL,
  PRIMARY KEY (`id`)
);

***

3. Paste it here:

<a href="https://ibb.co/wYG8d4p"><img src="https://i.ibb.co/M9wKg7P/nuevo.png" alt="nuevo" border="0"></a>

4. Click on "**Go**" to create a table

<a href="https://ibb.co/52vs2d4"><img src="https://i.ibb.co/kM0qMpB/adam2.png" alt="adam2" border="0"></a>

### _**Second Way:**_

1. Click on one of the three Databases created, on the "Structure" tab, search for a section named "Create table" and write: "**product**" in the name field and #**Columns** = 3, finally click on "**Go**" 

<a href="https://ibb.co/Y0JG8Tb"><img src="https://i.ibb.co/MBKLp59/longway.png" alt="longway" border="0"></a>

2. Fill the blanks based on the Next Image and save it.

`1.id`
`2.INT`
`3.title`
`4.VARCHAR`
`5.description`
`6.VARCHAR`
`7.200`
`8.500`
`9. Click on A_I`
`10.Click on "Save"`

<a href="https://ibb.co/FK3LrcF"><img src="https://i.ibb.co/564g0CP/longway2.png" alt="longway2" border="0"></a>

# Projects' Execution

_Note: Check [Installation](https://github.com/angedramos/Security/wiki/Requirements) to run projects_

1. Go to https://github.com/angedramos/Security, click on **_Code_** and click on **Download ZIP**: 

<a href="https://ibb.co/VMV9Xfk"><img src="https://i.ibb.co/Dw4W30j/githubss.png" alt="githubss" border="0"></a>

2. Unzipped the project, copy the folder named "_**Security-main**_" and go to the folder where you installed one of the Database Managers you're using:

### Wampserver

* _Look for a folder named **wamp64** and double-click on it_

<a href="https://ibb.co/DrdXjMw"><img src="https://i.ibb.co/PDkpVW1/wamp64.jpg" alt="wamp64" border="0"></a>

* _Look for a folder named **www** and double-click on it_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jvBHsPV/www.jpg" alt="www" border="0"></a>

* _Copy the folder "**Security-main**" inside_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/n7qBgMW/security-mainnew.jpg" alt="security-mainnew" border="0"></a>

## Xampp

* _Look for a folder named **xampp** and double-click on it_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/mhwDL8w/xamppimage.jpg" alt="xamppimage" border="0"></a>

* _Look for a folder named **htdocs** and double-click on it_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/ns5CGZX/htdocs.jpg" alt="htdocs" border="0"></a>

* _Copy the folder "**Security-main**" inside_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/ncvtcbJ/Security-mainxampp.jpg" alt="Security-mainxampp" border="0"></a>

3. Now, you can test any project (Make sure Wampserver or Xampp is running); To try any project, copy one of the following URLs on your browser, each link has its guide which tells you what and how to use the project

***
_Link:_
**_http://localhost/Security-main/XSS/NonProtection_XSS/_**

_Guide:_
**_[Non-Protection-XSS](https://github.com/angedramos/Security/wiki/Non-Protection-XSS)_**

***

_Link:_
**_http://localhost/Security-main/XSS/Protection_XSS/_**

_Guide:_
**_[Protection-XSS](https://github.com/angedramos/Security/wiki/Protection-XSS)_**

***

_Link:_
**_http://localhost/Security-main/SQL_Injection/NonProtection_SQL_Injection/_**

_Guide:_
**_[Non-protection-SQLInjection](https://github.com/angedramos/Security/wiki/Non-Protection-SQL)_**

***

_Link:_
**_http://localhost/Security-main/SQL_Injection/Protection_SQL_Injection/_**

_Guide:_
**_[Protection-SQLInjection](https://github.com/angedramos/Security/wiki/Protection-SQL)_**

***

_Link:_
**_http://localhost/Security-main/CSRF/NonProtection_CSRF/_**

_Guide:_
**_[Non-protection-CSRF](https://github.com/angedramos/Security/wiki/Non-Protection-CSRF)_**

***

_Link:_
**_http://localhost/Security-main/CSRF/Protection_CSRF/_**

_Guide:_
**_[Protection-CSRF](https://github.com/angedramos/Security/wiki/Protection-CSRF)_**

***

# Stop Services

If you are no longer using the Database Manager then stop it like this:

### Wampserver

Click on the icon, then click on "**Stop All Services**":

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

Then, right-click on that icon (again) and click on "**exit**"

<a href="https://imgbb.com/"><img src="https://i.ibb.co/sRRjFCh/iconwamp.png" alt="iconwamp" border="0"></a>

### Xampp

Find on your taskbar the Xampp icon (it may be on hidden icons) or write Xampp on your searcher and open it:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/kSnCfqf/xampp4medio.png" alt="xampp4medio" border="0"></a>

<a href="https://ibb.co/vdw6Kmf"><img src="https://i.ibb.co/5jMgfvC/xampp4nuevofin.png" alt="xampp4nuevofin" border="0"></a>

First, click on "Stop" the active services, then click on "Quit"

<a href="https://ibb.co/s6TW4Bq"><img src="https://i.ibb.co/WPrVXTf/stopxampp.png" alt="stopxampp" border="0"></a> 