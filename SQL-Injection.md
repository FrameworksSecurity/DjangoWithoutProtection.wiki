_In this section, you will learn how to hack a Database through a post-type application by using a malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or the "**POSTS**" tab.

<a href="https://ibb.co/MGf5q8D"><img src="https://i.ibb.co/D8Yg3GD/xss1.png" alt="xss1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE blog_post RENAME hacked; (SELECT * FROM blog_post where '1'='1`

<a href="https://ibb.co/WGXxTQq"><img src="https://i.ibb.co/sb4mBhk/Django-1.jpg" alt="Django-1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/kxg3nLw"><img src="https://i.ibb.co/MsD8Tzt/Django-2-unprotected.jpg" alt="Django-2-unprotected" border="0"></a>

As you can see, there was an error in saving the data because the Web Application has shown that table "**blog_post**" doesn't exist because you had entered a SQL query to change the "blog_post" name to "hacked", this is a big and risky problem because the information was saved there before, by entering that SQL query you had made unable to save information from POSTS section. If you try to refresh the page, you will see the same error "**A table was not found**".

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_django.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/8cnCKtj/Django-3-unprotectedpng.png" alt="Django-3-unprotectedpng" border="0"></a>

_**The table "blog_post" has been changed to "hacked".**_

_2. Click on "**hacked**" table._

<a href="https://ibb.co/HF0PDC2"><img src="https://i.ibb.co/PmRWZMY/sqlinjectionunprotected3.png" alt="sqlinjectionunprotected3" border="0"></a>

**_You just see the data is almost empty, which means that the SQL query that you had sent from the form was executed and altered the database structure. Now it's time to change the table name manually._**

3. Click on the "Operations" tab.

<a href="https://ibb.co/VgXtTWp"><img src="https://i.ibb.co/QPsfMFj/sqlinjectionunprotected4.png" alt="sqlinjectionunprotected4" border="0"></a>

4. Scroll down until you see "**Table Options**", change the name "hacked" to "**blog_post**" and click on the "Go" button.

<a href="https://ibb.co/09jDyrW"><img src="https://i.ibb.co/bvgW5Xy/Django-4-unprotectedpng.png" alt="Django-4-unprotectedpng" border="0"></a>

_Now you have fixed the problem with the table name, check the database "**blog_django**" or go to "http://127.0.0.1:8000/posts"._

## SQL Injection Vulnerability

Django offers DTL when it comes to Database management. In this case, we used a library named _mysql.connector_, established a Database Connection, and used the method _cursor.execute()_ to save data and added a feature _multi=True_ in that method. you can check it on [blog-> Controllers-> PostController.py-> (Lines 6, 28, 29, 35 and 36)](https://github.com/FrameworksSecurity/DjangoWithoutProtection/blob/master/blog/Controllers/PostController.py).

<a href="https://ibb.co/HKz5QpK"><img src="https://i.ibb.co/7SWsFNS/Django-5-unprotectedpng.png" alt="Django-5-unprotectedpng" border="0"></a>