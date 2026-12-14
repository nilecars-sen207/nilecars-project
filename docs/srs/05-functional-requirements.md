# 5. Functional Requirements
## 5.1 User Authentication and Campus Verification.

• NFR-1.1: The system shall allow a user to register with a university email address.

• NFR-1.2: The system shall send a verification code to that email and activate the account only after the code is entered.

• NFR-1.3: The system shall reject registration from email addresses outside the university domain.

• NFR-1.4: The system shall let a user log in with their email and password and log out.

• NFR-1.5: The system shall let a user reset a forgotten password through their university email.

• NFR-1.6: The system shall let a user choose a role: driver, passenger, or both.

• NFR-1.7: The system shall let a user create and edit a profile with name, photo and phone number.

• NFR-1.8: The system shall let a user upload a student or staff ID for campus verification.

• NFR-1.9: The system shall let an admin approve or reject an ID submission.

• NFR-1.10: The system shall require a driver to enter license and vehicle details (model, colour, plate number) before posting a ride.

• NFR-1.11: The system shall stop unverified users from posting or booking rides.

• NFR-1.12: The system shall let an admin suspend or reactivate a user account.


## 5.2 Ride Posting and Management


• NFR-2.1: The system shall let a verified driver post a ride with origin, destination, date, time, number of available seats and price per seat.

• NFR-2.2: The system shall reject a ride with a past date or fewer than one seat.

• NFR-2.3: The system shall let a driver choose a pickup point from a list of campus locations.

• NFR-2.4: The system shall let a driver add ride rules, such as no smoking, luggage allowed.

• NFR-2.5: The system shall let a driver edit the details of a ride they posted.

• NFR-2.6: The system shall let a driver cancel a ride and shall mark all its bookings as cancelled.

• NFR-2.7: The system shall reduce the seat count automatically when a booking is confirmed and restore it when one is cancelled.

• NFR-2.8: The system shall show a driver the list of passengers booked on each ride.

• NFR-2.9: The system shall let a driver accept or decline each booking request.

• NFR-2.10: The system shall let a driver mark a ride as completed.



## 5.3 Seat Search and Reservation

• NFR-3.1: The system shall let a passenger search for rides by origin, destination, date and number of seats needed.

• NFR-3.2: The system shall display for each result the driver's name, departure time, pickup point, price.

• NFR-3.3: The system shall let a passenger filter results by time and price, and sort them by time, price or driver rating.

• NFR-3.4: The system shall let a passenger view the full details of a ride and the driver's profile.

• NFR-3.5: The system shall let a passenger request a seat on a ride.

• NFR-3.6: The system shall prevent a booking when no seats are left.

• NFR-3.7: The system shall prevent a passenger from booking the same ride twice.

• NFR-3.8: The system shall show each booking's status as pending, confirmed, declined or cancelled.

• NFR-3.9: The system shall let a passenger cancel a booking before departure.

• NFR-3.10: The system shall let a passenger and a driver rate each other after a completed trip.



## 5.4 Notification and Trip History

• NFR-4.1: The system shall notify a driver when a passenger requests a seat on their ride.

• NFR-4.2: The system shall notify a passenger when their booking is confirmed, declined or cancelled.

• NFR-4.3: The system shall notify all booked passengers when a driver edits or cancels a ride.

• NFR-4.4: The system shall send a reminder to the driver and passengers before a ride departs.

• NFR-4.5: The system shall deliver notifications in the app and by email.

• NFR-4.6: The system shall let a user choose which notifications they receive.

• NFR-4.7: The system shall let a user mark notifications as read.

• NFR-4.8: The system shall keep a trip history for each user, listing upcoming and past trips.

• NFR-4.9: The system shall record for each trip the date, route, status and participants.

• NFR-4.10: The system shall let a user filter their trip history by date and status.

• NFR-4.11: The system shall let a user report another user or a trip from the trip history page.
