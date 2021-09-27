We saw an CSRF Attack, now we'll see how we can protect our WA against that.
We'll do exactly what we did in [Non Protection CSRF](https://github.com/angedramos/Security/wiki/Non-Protection-CSRF)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1f0cPyr/1.png" alt="1" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/D8jyc8r/2.png" alt="2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YjQdJsX/3.png" alt="3" border="0"></a>

When we try to save it, WA will show a message "CSRF Token Not Found", ¿Why?.
Because this is the way to verify that all necessary data comes from the expected page and not from third ones.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6P3pKZN/4.png" alt="4" border="0"></a>

We generate a random code named "token"

<a href="https://imgbb.com/"><img src="https://i.ibb.co/y8WMmqG/5.png" alt="5" border="0"></a>

Now we put it in the respective HTML page with attribute "hidden"

<a href="https://ibb.co/ZTXXBg1"><img src="https://i.ibb.co/Bs33y6K/5-5.png" alt="5-5" border="0"></a>

Finally validate if token exists and is equal to the generated one to execute the SQL Query.

<a href="https://ibb.co/YW7hDKJ"><img src="https://i.ibb.co/wLN4Jb8/6.png" alt="6" border="0"></a>
