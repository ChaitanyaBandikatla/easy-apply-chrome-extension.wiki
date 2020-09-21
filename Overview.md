# Easy Apply

Easy Apply is an application to automate the work of applying to various job profiles for a candidate. For example, if a candidate in the Computer Science field decides to apply for Software Development, Data Science, and Networking job profiles, he will face the challenge of customizing his application to each of the job profiles. The projects and the professional experience related to that field must be filled for that job application. This is where EasyApply can make the candidate's life easier. The user can manage his profiles through a web application and autofill his job applications using a chrome extension.

## Table of Contents

**1. What is EasyApply?**

This application addresses the major pain point of job applicants (especially new-grads) who apply close to 200 applications per application season. As we see, almost all the applications have a similar structure which requires the applicant to provide details pertaining to work experience, graduation requirements, etc in addition to personal information. Since we see a common structure in the applications, it would be of great help to have a tool which provides the details in the application on our behalf. This is similar to the auto-fill feature of the browser.

We target to solve this problem by providing a portal where users can provide their details for each job application type, mapped to a key. When the applicant proceeds to fill out the application on the company portal, we enable the applicant to select the details that must be provided for that specific job application using the browser extension.

**2. Why Easy Apply?**

[![Watch the video](https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/master/Resources/Video_thumbnail.png)](https://youtu.be/IRP6AflOPCg)

3. **[How does Easy Apply work?](https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/wiki/How-Documentation)**

**Customers?**

Aspiring job seekers who fill out job applications.

**Use cases:**

* As a customer, I should be able to login and logout of the application.
* As a customer, I should be able to create personalized applications of different categories defined by me.
* As a customer, I should be able to select the application I want to use using the Chrome extension.
* As a customer, I should be able to perform CRUD operations on my details in the application.
* As a customer, I should be able to choose what parts of the application that I don’t want to be automatically filled for a specific application.
* As a customer, I should be able to keep track of what roles I have applied to, using the extension.
* As a customer, I should be able to check my job application status and job details using my dashboard.


## **Features**

The application will have three major components. A frontend component to receive the inputs from the user and allow them to customise the fields they want to populate and a google chrome extension to automatically populate the job application. The features that both the components will have are:

**Frontend Component:**

* Collects information about constant fields (such as Name, Date of Birth, Email, Gender, Phone Number, Veteran Status, Disability Information, etc.).
* Allows users to add location specific fields (such as address, relocation preferences).
* Allows users to add job keyword specific fields (such as projects, skills, etc.).

**Google Chrome Extension:**

* Allows users to pick parameters that determine their job application such as location, job keyword, etc.
* Based on the input, the job application will be auto populated.

**Backend component:**
* Allow users to Access stores data about the application filed out and stored fields particular to a job profile.
* Allow user to handle information about login and user information.

Machine Learning:

* Learning features to help identify fraudulent job application and report.
* Suggest similar and most relevant job profile to users.


# **Milestones**
	
* Familiarize ourselves with the process to publish custom chrome extensions
* Come up with a robust design and architecture of the application.
* Create a portal for the user to be able to input the various form elements for each application they want to save + the other general UI features for the application.
* Write up the code for storing the details given by the user in a central location like cloud/server..
* Work on converting the application into a deployable chrome extension and machine learning models.
* Integration testing on several chrome browsers on different Operating systems.
* Testing the chrome extension on job applications from several companies offering different application based systems.
* Publish as a production ready chrome extension.

![](https://github.com/ChaitanyaBandikatla/easy-apply-chrome-extension/blob/akashsrikanth-Extension-yml/Resources/milestones.png)


