# Requirements
* Wampserver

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

4. Create a database, go to http://127.0.0.1/phpmyadmin/ and write in username **root** and we’ll get access:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/cQWLxkH/Imagen6.png" alt="Imagen6" border="0"></a>

5. Click on **New**, write the name **products** and create it.

<a href="https://ibb.co/mC78NXv"><img src="https://i.ibb.co/KjHwKLN/Imagen7.png" alt="Imagen7" border="0"></a>

6. Click on "products", then click (Below products) on "New":

<a href="https://imgbb.com/"><img src="https://i.ibb.co/R0Q1gxP/Capture2.png" alt="Capture2" border="0"></a>

7. Create table named "modernproducts" by clicking on save after filling necessary blank as Image shows next (This table will be used for XSS Example):

<a href="https://ibb.co/N9dqF25"><img src="https://i.ibb.co/F5L1h42/Capture3.png" alt="Capture3" border="0"></a>

8. Repeat the process from "6." and create a new table name "oldproducts" as Image shows next(This table will be used for SQL Injection Example):

<a href="https://ibb.co/J7LZJD5"><img src="https://i.ibb.co/PhpkHqw/Capture4.png" alt="Capture4" border="0"></a>

# Execution

1. Download de project from GitHub (Download it as a .zip): https://github.com/angedramos/Security 

<a href="https://ibb.co/s5mMnRN"><img src="https://i.ibb.co/CJ1Tg8Y/Capture1.png" alt="Capture1" border="0"></a>

2. Once you've unzipped it, 
