
## Team-2

## Task1: 
### Create and manage user authentication in MEAN stack application by considering the following features: 
### a.Let a user register
### b.Save their data
### c.Let the returning user log in
### d.Keep a logged in user's session alive between page visits
### e.Have some pages that can only be seen by logged in users
### f.Change output to the screen depending on logged in status (e.g. a "login" button or a "my profile" button)

Steps:
1. Run the server.js file
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-1.png)

2. Open the index.html file which is the first page of the application
Registration page:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-7.png)

Successful registration:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-8.png)

Registration details added to mongodb:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-9.png)

User is redirected to login once he registers successfully
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-10.png)

Once he logs in, his details are displayed (similar to my profile button):
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-11.png)

Updating user details once he logs in:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-12.png)

Same is reflected in the database:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-13.png)

Returning user log in:
Details from mongodb:

![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-2.png)

Login page:

![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-3.png)

After logging in, user details are displayed. We can also update/delete user details.

![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-4.png)

Deleting user details:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-5.png)

Same is reflected in the mongo database
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-6.png)

Page only visible to logged in users:
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/1-14.png)

## Task2:
### Create a mobile application by considering the following features. The application should have good UI/UX.
### a.Include features such as login, signup, and social login
### b.After login, the application should display a welcome message with user details (e.g., username, gender, university, branch, profile image etc.). No limit on user details, you can use your creativity on this screen.
### c.It should have a logout button

Opening page of the application
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/signup.jpeg)

We enabled the facebook login for this app by creating API keys from facebook developers account and embedding them in the code
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/2-4.jpeg)

![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/2-3.jpeg)

If the account is already logged in, the user is redirected directly to the facebook profile.
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/2-5.jpeg)

Once the user is logged in, the user details are displayed in the page. The logout button is also displayed
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/2-1.jpeg)

![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/profile.jpeg)
Once the user clicks on logout button, he's redirected to the first activity of the application.
![](https://github.com/Samhitha1193/WEB-Summer2019/blob/master/LAB-2/DOCUMENTATION/2-2.jpeg)







