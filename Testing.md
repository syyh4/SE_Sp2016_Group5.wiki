# User Acceptance Testing #
Users will test the software to make sure it can handle real world application and provide insight into the quality assurance of the project. 
**These tests include but are not limited to the following:**
* The user interface of the project must be effective
* The users must feel good about using the application
<br>
**Functionalities must be quality assured to work effectively by user testers:**
<br>
* Creating/deleting accounts
* Logging in/Logging out
* Editing account information
* adding posts
* adding contacts
* searching
* email verification 

##Test Suite: User Account Functionality##

**Creating accounts**
* Input: account details, name, email etc
* Output: The database creates the account and has all the same account details

**Deleting accounts**
* Input: User request to remove account
* Output: The database removes everything related with the account

**Logging in**
* Input: username and password
* Output: User is logged into the account and can view logged in pages

**Logging out**
* Input: User leaves site / clicks to log out
* Output: User can no longer view logged in pages

**Editing account information**
* Input: Account information changed on website by logged in user
* Output: Account information changed for user in the database


##Test Suite: Multi User Functionality##

**Sending/Receiving messages**
* Input: User sends a message to another user
* Output: The user that was sent a message receives the message
* Input: User attempts to send an empty message
* Output: An error appears informing the user that there must be data in the message


**Adding Posts**
* Input: User submits a post
* Output: Other users can view post

**Adding a contact**
* Input: User requests to be a contact with another user
* Output: The other user receives the request and can accept/deny the request


## Test Suite: Database Functionality

**Searching**
* Input: User submits a query
* Output: Database receives query and returns pertinent results

**Email verification**
* Input: An email address from creating/changing email addresses for an account
* Output: An email verification is sent to the email which provides a link to confirm

**Security of logged in pages**
* Input: A non-logged in user goes to a url of a logged in page
* Output: Access to view the page is denied


#Regression Testing#
**Description:** Regression testing is making sure that when adding new code and functionality to the project the previous project's functions still perform correctly after it was altered or interfaced with the changes. 
<br>**Our Regression Testing Plan:** We will make use of github to know how the project changes. The testing guy for each sprint will test daily all functionality of the project that was affected by changes. When our team meets up and works hard together adding a lot of changes we will collaboratively communicate what we are changing and we will be performing tests after we make significant changes.

#Integration Testing#
**Our Integration Testing Plan:** Our Integration Testing Plan: Our team will perform integration testing by checking that program components integrate and interact as expected. Using github we will be able to see the code for the separate components which will help us in performing our integration testing. 
<br>
**What needs to be integrated? When?** The model, view and controller of our project needs to be integrated together. The azure database needs to be integrated with the bootstrap made website. All of these components need to be integrated together whenever possible. Integrating the components into the project will make the project easier to test and will ensure that all the components of the project will work together flawlessly at the end of the project.

# Verification Tests and Validation Tests #
**Verification:**
* Creating/Deleting Accounts
* Logging in/ Logging out
* Editing Account Info
* Sending/Receiving messages
* Adding Posts
* Adding Contacts
* Searching 
* Email Verification
* Security of Logged in pages
* Tests checking if we are building the project right

<br>
**Validation Tests:** 
* Includes all regression testing
* Testing whether the software is fit for use and satisfies the business need
* Evaluating the final project to check if it meets the business needs
* Tests checking if we are building the right product

<br>
# Edge Cases #
* We have an idea of job filtering based off attributes of a city, including age demographics, housing market, etc. all as queries. An edge case for this type of enquiring these types of attributes could get too complicated and end up taking forever to compute.  
* We are only using one database on one server on a very limited scale. If left unattended, the database could grow too big and clog up memory. For example, the job suggestion algorithm would take an exponentially long period of time to calculate.
* Say our application starts to get so big that certain companies have the same or similar name. Our application might not let them join if they have the same name.