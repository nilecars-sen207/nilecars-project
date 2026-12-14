# 3. Requirements Analysis and Modeling

## 3.1 Prioritization (MoSCoW Method)
  **The Must Have:**
  
   - A Profile Management System
   - A way to register and login for the profiles
   - Distinction between Driver and Customer profile
   - Ride Searching for passengers
   - Seat Booking Availability
   - Display for Ride details and qualities
   - Management system for Booking requests
   - Booking Cancellation Service
    
 **Should Have:**
 
   - Messaging feature between Driver and passengers
   - Booking Cancellation
   - User Review systems
   - Message/E-mail Notification
   - Refund Service System
    
 **Could Have:**
 
   - Cash/Online payment Availability
   - Google Maps Integration
   - Favorite Drivers Saves
   - Real Time Notifications
    
 **Won't Have:**
 
   - Automatic Vehicle tracking
   - Repetition of incompatible Drivers
   - Poor/Inefficient Routing Networks
   - Leniency on out of business payments
   - Capabilities of users to book multiple riders at once

## 3.2 Resolved Conflicts and Business Rules
**Resolved Conflicts;**

 - **Problem 1:** Drivers wanting to accept multiple passengers, passengers needing guaranteed
                  seats.
                  
       Solution: After booking is confirmed the web app updates the seat availability in real time

 - **Problem 2:** Drivers want stable records on passengers whilst passengers may need to change
             booking details.
             
       Solution: Booking changes require a fresh ride request.

-  **Problem 3:** Drivers wanting manual passenger approval,while passengers may want instant 
             confirmation of booking.
             
       Solution: System allows drivers to reject or accept booking requests.
  
## 3.3 Core Data Entities (Conceptual Model)

The conceptual data model defines the primary domain entities, key attributes and relationships that support **NileCars**'s ride-sharing, seat-reservation, trust and notification workflows.

### Entity Definitions & Key Attributes

- **User:** Represents any registered member of the Nile University community.
 - *Key Attributes:* `user_id`, `full_name`, `nile_email` (`@nileuniversity.edu.ng`), `matric_or_staff_id`, `phone_number`, `role_status`, `verification_status`, `created_at`.

- **Driver:** Represents a verified 'User' who offers available seats on campus commuters.
  - *Key Attributes:* 'driver_id', 'user_id', 'license_verified', 'average_rating', 'total_completed_rides'.
 
- **Passenger:** Represents a verified 'User' who searches for and reserves seats on available rides.
  - *Key Attributes:* 'passenger_id', 'user_id', 'preferred_pickup_area', 'average_rating', 'total_completed_trips'.
 
- **Vehicle:** Represents a car registered by a 'Driver' for sharing rides.
  - *Key Attributes:* 'vehicle_id', 'driver_id', 'make', 'model', 'color', 'plate_number', 'seat_capacity'.
 
- **Ride:** Represents a scheduled trip posted by a 'Driver' using a specific 'Vehicle'.
  - *Key Attributes:* 'ride_id', 'driver_id', 'vehicle_id', 'direction' (To Campus / From Campus), 'origin_landmark', 'destination_landmark', 'departure_datetime', 'total_seats', 'available_seats', 'fuel_contribution', 'status' ('Open', 'Full', 'In Progress', 'Completed', 'Cancelled').
 
- **Booking:** Represents a 'Passenger''s seat reservation on a specific 'Ride'.
  - *Key Attributes:* 'booking_id', 'ride_id', 'passenger_id', 'seats_reserved', 'booking_status', ('Pending', 'Confirmed', 'Cancelled', 'Completed'), 'booked_at'.
 
- **Review:** Represents post-trip feedback and rating submitted after a completed ride.
  - *Key Attributes:* 'review_id', 'ride_id', 'reviewer_user_id', 'reviewee_user_id', 'rating' (1-5), 'comment', 'created_at'.

- **Notification:** Represents an alert sent to a 'User' regarding booking requests, confirmations, cancellations, or trip updates.
  - *Key Atributes:* 'notification_id', 'recepient_user_id', 'related_ride_id', 'related_booking_id', 'message', 'is_read', 'created_at'.


### Key Conceptual Relationships

| Relationship | Cardinality | Description |
| :--- | :--- | :--- |
| **User -> Driver / Passenger** | `1 : 0..1` (each) | A `User` account can hold a `Driver` profile, a `Passenger` profile, or both. |
| **Driver -> Vehicle** | `1 : N` | A `Driver` can register one or more `Vehicle`s. |
| **Driver / Vehicle -> Ride** |`1 : N` | A `Driver` posts one or more `Ride`s, each associated with a `Vehicle`. |
| **Ride -> Booking** | `1 : N` | A `Ride` can receive multiple `Booking`s up to its available seat capacity. |
| **Passenger -> Booking** | `1 : N` | A `Passenger` can make multiple `Booking`s across different rides/dates. |
| **Ride / User -> Review** | `1 : N` | Completed rides allow participants to submit `Review`s for one another. |
| **User -> Notifications** | `1 : N` | A `User` receives `Notification`s for relevant booking and ride events. |

```mermaid
erDiagram
    USER ||--o| DRIVER : "can be"
    USER ||--o| PASSENGER : "can be"
    DRIVER ||--O{ VEHICLE : "registers"
    DRIVER ||--o{ RIDE : "posts"
    VEHICLE ||--o{ RIDE : "used for"
    RIDE ||--o{ BOOKING : "receives"
    PASSENGER ||--o{ BOOKING : "makes"
    RIDE ||--o{ REVIEW : "has"
    USER ||--o{ NOTIFICATION : "receives"
```
