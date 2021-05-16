![GroupPhoto](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/GroupPhoto.png?raw=true)

# Hackermen Iteration 2 - Documentation
This page is dedicated to the documentation from the second release of Hackermen Hotel Management System. Access the video describing all our use cases in the link below:
* https://youtu.be/qf_ric2dLe8

This documentation covers:
* Developed Features
* Sequence Diagrams
* Complete Use cases
* Risk Register
* Unit Testing / Iteration Testing / System Testing

***

## Iteration 2 - Developed Features
![Iteration 2 - Features](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/Schedule/ProjectSchedule-Iteration2.jpeg?raw=true)

***

## Iteration 2 - Sequence Diagrams
### Booking Room
![Booking Room Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-BookingRoom.jpg?raw=true)

***

### Delete Booking
![Delete Booking Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-DeleteBooking.jpg?raw=true)
***

### Manage Room Types
![Manage Room Types Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-ManageRoomTypes.jpg?raw=true)

***

### Manage Rooms
![Manage Room Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-ManageRooms.jpg?raw=true)

***

### Search Rooms
![Search Rooms Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-SearchRooms.jpg?raw=true)

***

### See Booking
![See Booking Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-SeeBooking.jpg?raw=true)

***

### Upload Photos
![Upload Photos Sequence Diagram](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-UploadPhotos.jpg?raw=true)

***

### Manage Bookings

![View all Bookings (Staff)](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-Show%20Bookings%20(Staff).PNG)

***

### Create Bookings (Staff)

![Create Booking (Staff)](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-Create%20Booking%20(Staff).PNG)

***

### Delete Room Booking (Staff)

![Delete Booking (Staff)](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-Delete%20Booking%20(Staff).PNG)

***

### Edit Bookings (Staff)

![Edit Booking (Staff)](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/SequenceDiagrams/SD-Edit%20Booking%20(Staff).PNG)

***

## Iteration 2 - Use Cases
![Use Case](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/UseCase/UseCase.jpg?raw=true)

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

## Iteration 2 - Unit, Integration and System Testing
To validate the developed features, testing was performed using JUnit to assert correct behavior and interaction between classes. First, Unit Testing was performed on all model classes developed for this iteration, testing their methods and outputs:
  
![Unit Testing](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/Test%20Results/Unit%20Testing.png?raw=true)
  
Since the communication between classes was implemented in the database logic, to test the Integration of Room and RoomType, JUnit tests were performed on the RoomDAOImpl class, checking the correct addition of Rooms and Room Types. Similarly, by testing BookingDAOImpl class, we tested the integration between Users, Bookings, Rooms, and Room Types, since they are all referenced in a Booking entry.
  
Lastly, the tests from BookingDAOImpl also contemplated a System Test (seen on the sysTestingBookingWorkflow() result below). For this one, we plotted the complete workflow of a User attempting to add a Booking on an unavailable date, then scheduling a Booking on an available date. Boundaries were also testing to verify date ranges during the availability checks the system does.
  
![Integration and System Testing](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/Test%20Results/Iteration%20and%20System%20Testing.png?raw=true)
  
From this testing process, the following issues were identified and added to Github:
* Null pointer exception when trying to edit a booking that has already checked out
* Boundaries of range of dates in the booking verification should be inclusive

***

## Iteration 2 - Risk Management

![Risk Table](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RiskTable.jpg?raw=true)

***

![RMMM-1](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RMMM-1.jpg?raw=true)

***

![RMMM-2](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RMMM-2.jpg?raw=true)

***

![RMMM-3](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RMMM-3.jpg?raw=true)

***

![RMMM-4](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RMMM-4.jpg?raw=true)

***

![RMMM-5](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Iteration%202/RiskRegister/RMMM-5.jpg?raw=true)

***

## Meeting Minutes
### Find attached the Meeting Minutes Report
MEETING MINUTES FILE
[Meeting Minutes PDF](https://github.com/fabioturazzidouglas/Hackermen_Project/blob/master/wikiImages/Meeting%20Minutes/Meeting%20Minutes.pdf "Meeting Minutes PDF")