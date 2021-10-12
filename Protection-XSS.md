In this section we're gonna show how to protect against XSS so all our data is safe.

## Execution

1. Make sure Wampserver or Xampp is running

2. Copy this link on your browser: http://localhost/Security-main/XSS/Protection_XSS/

3. You'll see a simple form about adding a product.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Dkdgd96/n1.png" alt="n1" border="0"></a>

4. Write whatever you want on Title Field and copy the next code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

5. Save and click on _"All Registered Products"_

<a href="https://ibb.co/frb5Yxh"><img src="https://i.ibb.co/bNxZgKS/Capture2.png" alt="Capture2" border="0"></a>

As you can see, Web application removed labels "**<script>**"

**What's the Difference?**

We use this function **_strip_tags_** which will retire HTML and PHP labels from a string, in this case, from description field

<a href="https://ibb.co/7CjntJS"><img src="https://i.ibb.co/2hWv37F/codexss.png" alt="codexss" border="0"></a>