## **Table of Contents**
# 1. How to download and run application?

**Recommended Downloads** 

* IntelliJ :  https://www.jetbrains.com/idea/ 
* Visual StudioCode : https://code.visualstudio.com/
  
**Build Steps :**

1. **Git clone the repo** : command : git clone https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension.git

2. **Setting up the backend flow** : IDE : Import the project on IntelliJ/Eclipse and build the project using maven build configuration.<br />
   **Command** : cd Application/easyapply; ./mvnw clean install -Dmaven.javadoc.skip=true -B -V

4.  **Setting up the frontend flow** : command : cd frontend/easyapply; npm install; ng serve;

5. **Setting up the extension flow** : command : cd Extension/; npx nodemon;

**To run the extension : Follow the following steps**

1. Extensions—Sign in to your Google Account on a Chrome device or Chrome Browser on a Windows®, Mac®, or Linux® computer.
2. Save the app or extension folder on your test device.
3. Go to chrome://extensions/.
4. At the top right, turn on Developer mode.
5. Click Load unpacked.
6. Find and select the app or extension folder.
7. Open a new tab in Chrome and then click Apps and then click the app or extension. Make sure it loads and works correctly.
8. If needed, make changes in the manifest.json file, host the app folder, and retest it. Repeat until the app or extension works correctly.

For more details refer to. : https://support.google.com/chrome/a/answer/2714278?hl=en

# **Post Setup :**

**Logging in/Registration :**

If user is logging in, it can be done on the extension itself, where user can enter the email and password.  <br />

Like shown below : 

![](https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/akashsrikanth-Extension-yml/Resources/Screen%20Shot%202020-09-20%20at%2011.06.58%20PM.png)

If user is a new user there will be a button that links to registration which would open up the easy apply website where user can register.

**Using the application :**

* User can add several of their applications in the website and fill out forms specific to each role.

* Perform CRUD operations on my details in the application.

* Choose what parts of the application that I don’t want to be automatically filled for a specific application.

* Keep track of what roles applied to, using the extension.

* Check the job application status and job details using my dashboard

* The forms once filled will be available to the user for choosing on the extension button.

* The user can pick the form he wants to autofill the application with.


# **Code Design** 

**Api usage for backend call :** 

Refer to : https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/tree/master/Application/easyapply/src/main/java/com/example/easyapply/controllers - API documentation as comments on the file.

**Extension dependency and call flow :** 

Refer to : https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/master/Extension/manifest.json 

**Front end dependency and call flow :** 

Refer to : https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/master/frontend/easyapply/package.json


1. Database Design

### Database Design

We have two main tables:

1. UserDetails: This will have information related to login
1. Job Profile Details: This will have details required to populate an application. 

![](https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/master/Resources/Database.png)

