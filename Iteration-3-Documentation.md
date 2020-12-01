![GroupPhoto](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/GroupPhoto.png?raw=true)

# Hackermen Iteration 3 - Documentation
This page is dedicated to the documentation from the second release of Hackermen Hotel Management System. Access the video describing all our use cases in the link below:
* LINK TO ITERATION 3 VIDEO

This documentation covers:
* Developed Features
* Complete Use cases
* Manual Blackbox Testing
* Automated Blackbox Testing

***

## Iteration 3 - Developed Features
![Iteration 3 - Features](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%203/Features/DevelopedFeatures.jpg?raw=true)

***

## Iteration 3 - Manual Blackbox Tests
Following table provides a description about the tests that we performed for all the features and also how to perform manual tests on Hotel Management System.

![Manual Blackbox Testing 1](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%203/ManualBBTesting/ManualBlackBoxTesting-it1-page-001.jpg?raw=true)

![Manual Blackbox Testing 2](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%203/ManualBBTesting/ManualBlackBoxTesting-it2-page-002.jpg?raw=true)

![Manual Blackbox Testing 3](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%203/ManualBBTesting/ManualBlackBoxTesting-it3-page-003.jpg?raw=true)

***

## Iteration 3 - Automated Blackbox Tests
In order to check the features developed for Iteration 3, we have created some automated tests using Selenium and importing it to the project. Please, find below the description for each test.

### Facilities Management
Test creates a facility resource, asserting that the resource was created in the table.

***

### Generate Invoices
Test selects option to generate an invoice, asserting that the file was created in the directory.
***

### Booking Facilities Resources
Test edits values on the first entry on the database, asserting that the information is changed after submitted.

***

## Iteration 3 - Use Cases
![Use Case](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/UseCase/UseCase.jpg?raw=true)

***

## Use Cases - Description:
### Facilities Management (Meeting Rooms and Restaurant)
* Actors: Staff
* Precondition: Staff must be logged in the system.
* Postcondition: A new meeting Room or Restaurant created on the system OR a desired alteration on an existing facility resource (Meeting Room or Restaurant)
* Primary Path: When a new meeting room or restaurant is available, Staff can create it on the system inserting a name, type (Meeting Room or Restaurant), and the capacity.
* Exception Path 1: Facility resource name should be unique, therefore it cannot insert a name that is already registered on the system.

### Booking Facilities Management (Meeting Rooms and Restaurant)
* Actors: Staff
* Preconditions: Customer must have an active reservation for the date.
* Postcondition: Customer has a reservation to use a facility. 
* Primary Path: After customer request, Staff searches for facilities, defining search filters like schedule, capacity, and facility type. List of facilities available by type is displayed, to which user selects “Book” option, and submits. New reservation information is now listed on user’s profile.
* Exception Path 1: User browses search and does not find facilities available for the desired schedule.
* Exception Path 2: After a successful reservation, user selects the Cancel Booking option in the reservation information screen, removing the entry.

***

### Generate Invoice
* Actors: Staff.
* Preconditions: Customer has an active reservation with payment pending.
* Postcondition: Customer invoice generated.
* Primary Path: Customer requests staff for an invoice. Staff (user) searches for active reservations and selects the Generate Invoice option, inputting the province. The system generates an invoice with calculated tax information.

## Iteration 4 - Maintenance Planning
### Find below the link to the Iteration 4 - Maintenance Planning Wiki page.
https://github.com/fabioturazzidouglas/Hackermen_Project/wiki/Iteration-4---Maintenance-Planning


***

## Meeting Minutes
### Find attached the Meeting Minutes Report
MEETING MINUTES FILE
[Meeting Minutes PDF](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Meeting%20Minutes/Meeting%20Minutes.pdf "Meeting Minutes PDF")