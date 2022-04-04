_In this section, you will learn how to make an unauthorized POST petition from any external web pages, programs, or mobile apps to this application (MVCBlogLaravel)._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/MGf5q8D"><img src="https://i.ibb.co/D8Yg3GD/xss1.png" alt="xss1" border="0"></a>

4. Write whatever you want (Post Title and Post Description fields are both required) and click on "Submit".

<a href="https://ibb.co/wSY1h0F"><img src="https://i.ibb.co/dP7y4Ww/ccc11.jpg" alt="ccc11" border="0"></a>

**_You just check that the application works normally._**

## Postman

_In the previous section, you added a post successfully but it's necessary to check that the last form will be the **only** option to add a post by forbidding to add information from other sources like web pages or mobile apps to do it. So you're going to add a post from an external app, in this case, you can use the **Postman** program._

1. Download and Install it: **https://www.postman.com/downloads/**.

2. Change HTTP Method (By Clicking) from "**GET**" to "**POST**".

<a href="https://ibb.co/QMPRh23"><img src="https://i.ibb.co/L1xWBLX/csrf1.png" alt="csrf1" border="0"></a>

3. Copy the following URL on the _"Request URL" field._ 

`http://127.0.0.1:8000/posts/save`

<a href="https://ibb.co/cbQvnJW"><img src="https://i.ibb.co/dbDcYBN/csrf2.png" alt="csrf2" border="0"></a>

4. Click on the "Body" tab, then click on "form-data".

<a href="https://ibb.co/dQKWfKR"><img src="https://i.ibb.co/gDgjrgx/csrf3.png" alt="csrf3" border="0"></a>

5. Select two checkboxes, Write "title" and "description" on the **KEY** Fields, write whatever you want on the **VALUE** fields, and click on the "Send" button.

<a href="https://ibb.co/NYLZpVv"><img src="https://i.ibb.co/9Yqs28D/Untitled-Diagram-drawio.png" alt="Untitled-Diagram-drawio" border="0"></a>

6. You'll see a status code **200:OK**, which means the HTTP request was accepted

<a href="https://ibb.co/bzV61k8"><img src="https://i.ibb.co/cD9yJj7/csrf5.png" alt="csrf5" border="0"></a>

## Checking HTTP request

1. After sending the request, go back to http://127.0.0.1:8000/posts. 

<a href="https://ibb.co/KW8CR2H"><img src="https://i.ibb.co/2dpXmvB/pruebahacked.jpg" alt="pruebahacked" border="0"></a>

_As you can see, the data was saved, which indicates you were able to send information through an external app besides the application's form, which means there's a CSRF vulnerability because you were not supposed to do it._

2. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_2a. Expand "**blog.**"_

_2b. Expand "**blog_django.**"_

_2c. Click on "**blog_post.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Xj1zKNT/xss2.png" alt="xss2" border="0"></a>

<a href="https://ibb.co/fGWF18F"><img src="https://i.ibb.co/x8bLCmL/pruebahacked2.jpg" alt="pruebahacked2" border="0"></a>

**_Now you can see the data added from the external app, which indicates there's a CSRF vulnerability._**

## CSRF Vulnerability 

Django protects automatically from this type of attack by using **csrf_token** in the project's views, to make use of that just put _**{% csrf_token %}**_ in the place you want to make use of that protection (in this case, the view named "**list.html, line 37- [blog-> views -> post ->list.html](https://github.com/FrameworksSecurity/DjangoWithoutProtection/blob/master/blog/views/post/list.html)**"). 

<a href="https://ibb.co/R7371VX"><img src="https://i.ibb.co/hCBCktG/csrfvul3.png" alt="csrfvul3" border="0"></a>

To disable this protection to the entire project, you just go to "[blog_mvc_django-> settings.php](https://github.com/FrameworksSecurity/DjangoWithoutProtection/blob/master/blog_mvc_django/settings.py)" and remove or comment the line 48 which has ` # "django.middleware.csrf.CsrfViewMiddleware",`.

<a href="https://ibb.co/Vxt6HRj"><img src="https://i.ibb.co/KDXnNd0/csrfvul1.png" alt="csrfvul1" border="0"></a>

To disable this protection to just a view, you just need import `from django.views.decorators.csrf import csrf_exempt` (Line 4) and add **@csrf_exempt** to the function **"save"** (Line 25)

<a href="https://ibb.co/bW0g10D"><img src="https://i.ibb.co/tmGMBGF/csrfeee.png" alt="csrfeee" border="0"></a>