![GroupPhoto](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/GroupPhoto.png?raw=true)

# Hackermen Iteration 3 - Documentation
This page is dedicated to the documentation from the second release of Hackermen Hotel Management System. Access the video describing all our use cases in the link below:
* LINK TO ITERATION 3 VIDEO

This documentation covers:
* Developed Features
* Sequence Diagrams
* Complete Use cases
* Manual Blackbox Tests
* Automated Blackbox Tests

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
<!--![Use Case](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/UseCase/UseCase.jpg?raw=true)-->

***

## Use Cases - Description:
### Searching/Booking Rooms (Features - Searching Rooms / Booking Rooms / Cancelling Bookings)
* Actors: Customer, Staff 
* Preconditions: User has to be logged in.
* Postcondition: User booked a room.
* Primary Path: User searches for rooms, defining search filters like dates and room types. List of rooms available by type is displayed, to which user selects “Book” option, and submits. New reservation information is now listed on user’s profile.
* Exception Path 1: User browses search and does not find rooms available for the desired date.
* Exception Path 2: After a successful reservation, user selects the Cancel Booking option in the reservation information screen, removing the entry.

***

### Register Check-in/Check-out/Register Payment (Features - Manage Bookings)
* Actors: Staff.
* Preconditions: Corresponding customer has to have an active reservation. 
* Postcondition: Reservation status updated.
* Primary Path: Customer requests staff for check-in/check-out/register payment. Staff (user) searches for active reservations and updates status, including detailed information. Before check-out, system checks an additional rule to ensure payment has been registered.
* Exception Path: Customer requests check-out before registering payment. Staff (user) is not allowed to register check-out.

***

### Manage Rooms, Amenities, Room Types, Bookings (Features - Room Management / RoomType Management / Manage Bookings)
* Actors: Staff.
* Preconditions: User logged in with account possessing staff/admin privileges.
* Postcondition: Entries from system edited.
* Primary Path: Staff accesses interface to edit or consult entries from the system. Staff adds or edits rooms, amenities and bookings.
***

### File Systems Connection - Hotel Room Photo Upload
* Actors: Staff.
* Preconditions: User logged in with account possessing staff/admin privileges.
* Postcondition: Photo added to a RoomType in the system.
* Primary Path: Staff accesses Manage RoomType interface. Staff uploads a photo from File System and the system registers it for a Room Type.

***

## Meeting Minutes
### Find attached the Meeting Minutes Report
MEETING MINUTES FILE
[Meeting Minutes PDF](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Meeting%20Minutes/Meeting%20Minutes.pdf "Meeting Minutes PDF")