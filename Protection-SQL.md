We saw an SQL Injection Attack, now we'll see how we can protect our WA against that.
We'll do exactly what we did in [Non Protection SQL Injection](https://github.com/angedramos/Security/wiki/Non-Protection-SQL)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YDjpcc5/2.png" alt="2" border="0"></a>

If we save the last sentence, go to **[PHPMyAdmin](http://127.0.0.1/phpmyadmin/)** and reload it, we'll see there is no recent changes.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/qrdXCLm/2.png" alt="2" border="0"></a>

What's the Difference?

We use a function called _**mysqli_real_escape_string**_ which puts first reversed bars to many characters, this function should be used
to make data secure to send a SQL query.

<a href="https://ibb.co/yR1psHk"><img src="https://i.ibb.co/kyfJcND/3.png" alt="3" border="0"></a>