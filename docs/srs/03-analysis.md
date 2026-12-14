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

**The Data Entities:**

  a.User; The individuals using the platform,system enables them to book rides and maintains user info
  
  b.Driver; A user who offers transportation in the system and publishing their availability.
  
  c.Passengers; A user picked up and carried by drivers and searches for available rides.
  
  d.Vehicle; Mode of transportation utilized by drivers.
  
  e.Ride; The established journey between current and location and destination.
  
  f.Booking; The act of establishing a ride by the passenger and accepting it by the driver.
  
  g.Review; Represents the users opinions and feedback after utilizing and having the ride.
  
  h.Notification; Small but noticeable popups of useful info concerning the ride.
