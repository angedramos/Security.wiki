First, make sure Wampserver is running and copy this link on your browser:

http://localhost/Security-main/XSS/Protection_XSS/

Click where WA indicaties:

<a href="https://ibb.co/tCwQ0vX"><img src="https://i.ibb.co/3h54xjz/n1.png" alt="n1" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/yBgsCtX/n2.png" alt="n2" border="0"></a>

Now try to enter a script on Description Field

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XY1qNHR/Capture.png" alt="Capture" border="0"></a>

If we save it and go to "All Registered Products", WA removed labels "<script>"

<a href="https://ibb.co/frb5Yxh"><img src="https://i.ibb.co/bNxZgKS/Capture2.png" alt="Capture2" border="0"></a>

**What's the Difference?**

We use this function **_strip_tags_** which will retire HTML and PHP labels from a string, in this case, from description field

<a href="https://ibb.co/XC61hGV"><img src="https://i.ibb.co/crR0Gsx/Capture3.png" alt="Capture3" border="0"></a>