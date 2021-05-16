![GroupPhoto](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/GroupPhoto.png?raw=true)

# Hackermen Iteration 1 - Documentation
This page is dedicated to the documentation from the first release of Hackermen Hotel Management System. Access the video describing all our use cases in the link below:
* https://www.youtube.com/watch?v=b8wrqpD4RzQ&feature=youtu.be&ab_channel=FabioTurazzi

This documentation covers:
* Developed Features
* Activity Diagrams
* Complete Use cases


## Iteration 1 - Developed Features
![Iteration 1 - Features](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/Iteration%201%20-%20Features.png?raw=true)

## Iteration 1 - Activity Diagrams
### Sign Up (Registration)
![Sign Up Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/AD-Sign%20Upv1.1.png?raw=true)

### Authentication
![Authentication Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/AD-Authentication.jpg?raw=true)

### Forgot Password
![Forgot Password Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/AD-ForgotPassword.jpg?raw=true)

### Manage Customers (Account Management)
![Manage Customer Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/AD-Manage%20Customer%20v1.1.png?raw=true)

### Manage Staff (Account Management)
![Manage Staff Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/AD-Manage%20Staff%20v1.1.png?raw=true)

### View/Edit Profile
![View/Edit Profile Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/ViewEdit%20AD.png)

### Reset Password
![Reset Password Activity Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%201/ResetPass%20From%20Prof%20AD.png)

## Iteration 1 - Use Cases
![General Use Case](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Proposal/UseCase.png?raw=true)

## Use Cases - Description:

### Registration/Sign Up
**Primary Actors:** Customer.

**Secondary Actors:** Staff.

**Preconditions:** System has been set to accept and register new customers with intent to access it.

**Postcondition:** User registered with profile information.

**Primary Path:** User selects Register/Sign up option, inputs profile information, submits, triggering a new registration.

**Alternate Path:** Staff/admin accesses restricted account management interface and adds new user. This path is necessary for the creation of accounts with staff privileges.

****Data created:****

* Customer personal, username, password, and recovery information.

* Staff data, username, password, and recovery information.

***

### Login (Authentication and Forgot Password)
**Primary Actor:** Customers, Staff.

**Preconditions:** User must be registered on the System. System should be prepared to check information provided (Username and password), compare with data stored, and return a status.

**Postconditions:** User authenticated on the system, or not allowed to access until provides a valid username and password.

**Primary Path:** User input username and password previous registered to have access on the System.

**Exception Path 1:** User put wrong username and/or password and receives a message on screen that it does not have access to the System.

**Exception Path 2:** User does not remember its password and needs to reset it. System is prepared to reset user password based on the username and recovery information.

**Data acquired:**

* Username and password.

***

### Customer Profile (View and edit)
**Primary Actors:** Customer.

**Preconditions:** User logged in and has intention to change profile information.

**Postcondition:** User logged in with new profile information.

**Primary Path:** User selects Edit Profile option, inputs new information, and submits.

**Alternate Path:** User selects reset password option, inputs old and new password, and submits.

**Data updated:**

* Customer personal, username, password, and recovery information.

* Staff data, username, password, and recovery information. 

***

### Staff Management
**Primary Actor:** Staff.

**Preconditions:** User logged in with account possessing staff/admin privileges. System prepared with access control over services and resources.

**Postcondition:** New staff user added or existing entry of staff user altered.

**Primary Path:** Staff/administrator accesses interface to edit or consult entries from the system, then adds or edits information for other staffs to access the system.

**Data acquired, updated, deleted, and created:**

* Staff account information.

***

### Customers Management
**Primary Actor:** Staff.

**Preconditions:** User logged in with account possessing staff/admin privileges. System prepared with access control over services and resources.

**Postcondition:** New customer user added or existing entry of customer user altered.

**Primary Path:** Staff/administrator accesses interface to edit or consult entries from the system, then adds or edits information for customers.

**Data acquired, updated, deleted, and created:**

* Customer account information.

***

# Meeting Minutes
## Find attached the Meeting Minutes Report

[Meeting Minutes PDF](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Meeting%20Minutes/Meeting%20Minutes.pdf "Meeting Minutes PDF")