First, make sure Wampserver is running and copy this link on your browser:

http://localhost/Security-main/CSRF/NonProtection_CSRF/

Click where the WA(Web Application) indicates.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/zmCxB2R/1.png" alt="1" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/gTxsYWs/1.png" alt="1" border="0"></a>

You can add a product with no trouble, the real thing is to prevent someone else can add a product from other place different to
the excepted Page. So, on your browser write _**http://localhost/Security-main/CSRF/NonProtection_CSRF/hacker.php**_ and we'll see a similar WA with remarkable differences.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/D8jyc8r/2.png" alt="2" border="0"></a>

If you add a product from this Page, you'll be able see it in your database and **THAT'S A PROBLEM** because someone has forged the original user and
server didn't notice.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/FxRNQd1/3.png" alt="3" border="0"></a>

<a href="https://ibb.co/XYnMgTg"><img src="https://i.ibb.co/Y05wMGM/4.png" alt="4" border="0"></a>