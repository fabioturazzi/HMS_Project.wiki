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
<!--![Iteration 2 - Features](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/Schedule/ProjectSchedule-Iteration2.jpeg?raw=true)-->

***

## Iteration 3 - Manual Blackbox Tests
Following table provides a description about how to perform manual tests for all features of Hotel Management System.

<!--![Booking Room Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-BookingRoom.jpg?raw=true)-->

***

## Iteration 3 - Automated Blackbox Tests
Following images provide an overview for automated blackbox tests developed to check features of Iteration 3.

### Facilities Management
<!--![Booking Room Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-BookingRoom.jpg?raw=true)-->

***

### Generate Invoices
<!--![Delete Booking Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-DeleteBooking.jpg?raw=true)-->
***

### Booking Facilities Resources
<!--![Manage Room Types Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-ManageRoomTypes.jpg?raw=true)-->

***

## Iteration 3 - Use Cases
![Use Case](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/UseCase/UseCase.jpg?raw=true)

***

## Use Cases - Description:
### Facilities Management (Meeting Rooms and Restaurant)
* Actors: Staff
* Precondition: Staff must be logged in the system.
* Postcondition: Either new meeting Room or Restaurant created on the system OR a desired alteration on an existing facility resource (Meeting Room or Restaurant)
* Primary Path: When either a new meeting room or restaurant is available, Staff can create it on the system inserting a name, type (Meeting Room or Restaurant), and the capacity.
* Exception Path 1: Facility resource name should be unique, therefore it cannot insert a name that is already registered on the system.

### Searching/Booking Facilities (Meeting Rooms and Restaurant)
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


***

## Meeting Minutes
### Find attached the Meeting Minutes Report
MEETING MINUTES FILE
[Meeting Minutes PDF](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Meeting%20Minutes/Meeting%20Minutes.pdf "Meeting Minutes PDF")