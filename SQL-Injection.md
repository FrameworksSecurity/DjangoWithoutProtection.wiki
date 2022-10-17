_In this section, you will learn how to hack a Database through a post-type application by using malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or the "**POSTS**" tab.

<a href="https://ibb.co/MGf5q8D"><img src="https://i.ibb.co/D8Yg3GD/xss1.png" alt="xss1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE posts RENAME hacked; (SELECT * FROM posts where '1'='1`

<a href="https://ibb.co/6H5NxZG"><img src="https://i.ibb.co/8rVXpBG/sqlinjection1.png" alt="sqlinjection1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/HKvDjGd"><img src="https://i.ibb.co/XWBZqF8/sqlinjectionunprotected1.png" alt="sqlinjectionunprotected1" border="0"></a>

As you can see, there was an error in saving the data because the Web Application has shown that table "**posts**" doesn't exist because you had entered a SQL query to change the "posts" name to "hacked", this is a big and risky problem because the information was saved there before, by entering that SQL query you had made unable to save information from POSTS section. If you try to refresh the page, you will see the same error "**A table was not found**".

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_laravel.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/kGHvJgP/sqlinjectionunprotected2.png" alt="sqlinjectionunprotected2" border="0"></a>

_**The table "posts" has been changed to "hacked".**_

_2. Click on "**hacked**" table._

<a href="https://ibb.co/HF0PDC2"><img src="https://i.ibb.co/PmRWZMY/sqlinjectionunprotected3.png" alt="sqlinjectionunprotected3" border="0"></a>

**_You just see the data is almost empty except for the title, which means that the SQL query that you had sent from the form was executed and altered the database structure. Now it's time to change the table name manually._**

3. Click on the "Operations" tab.

<a href="https://ibb.co/VgXtTWp"><img src="https://i.ibb.co/QPsfMFj/sqlinjectionunprotected4.png" alt="sqlinjectionunprotected4" border="0"></a>

4. Scroll down until you see "**Table Options**".

<a href="https://ibb.co/VLZYMBs"><img src="https://i.ibb.co/tHtpYC9/sqlinjectionunprotected5.png" alt="sqlinjectionunprotected5" border="0"></a>

5. Change the name "hacked" to "**posts**" and click on the "Go" button.

<a href="https://ibb.co/xz6HxBZ"><img src="https://i.ibb.co/gtJVkfY/sqlinjectionunprotected6.png" alt="sqlinjectionunprotected6" border="0"></a>

_Now you have fixed the problem with the table name, check the database "**blog_laravel**" or go to "http://127.0.0.1:8000/posts"._


## SQL Injection Vulnerability

Laravel offers eloquent when it comes to Database management. In this case, we are using [Raw Expressions](https://laravel.com/docs/9.x/queries#raw-expressions) to save data, so it's necessary to be extremely careful by using raw expressions to avoid creating SQL injection vulnerabilities. you can check it on [app-> Http-> Controllers-> PostController.php (Line 36)](https://github.com/FrameworksSecurity/LaravelWithoutProtection/blob/master/app/Http/Controllers/PostController.php).

<a href="https://ibb.co/2qcB0R2"><img src="https://i.ibb.co/y0gJmKT/sqlinjectionunprotected7.png" alt="sqlinjectionunprotected7" border="0"></a>