# Software Requirements Specification (SRS) v1.0
## NileCars - Campus & Daily Commuter Shared-Ride Coordination System

**Course:** SEN 207 Group Project (2026/2027)

**Institution:** Nile University of Nigeria, Abuja

**Document Version:** v1.0

**Date:** 2026-12-16

### Role & Approval Sign-Off

| Role | Name | Student ID | Signature / Approval Date |
| :--- | :--- | :--- | :--- |
| Project & Requirements Manager | NDIOKWELU CHUKWUEBUKA | 252120012 | 2026-12-16 |
| Elicitation Lead | JEDIDIAH OBI-NWANKWO | 252120167 | 2026-12-16 |
| Domain & Documents Analyst | GODSPOWER IVAN | 252120239 | 2026-12-16 |
| Specification Editor | FORTUNE DENIS-EGBE | 252120188 | 2026-12-16 |
| Validation & Test Lead | NICHOLAS ILENIKHENA | 252120216 | 2026-12-16 |
| Developer / Architect | RHEMA NWAGURU | 252120068 | 2026-12-16 |

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional, data, interface, and quality requirements for **NileCars** (version 1.0), developed for the SEN 207 Group Project (2026/2027). It serves as the baseline specification for the NileCars development team, SEN 207 assessors, and consulted Nile University of Nigeria stakeholders.

### 1.2 Scope

#### 1.2.1 Problem Framing
Nile University of Nigeria is a private university in Abuja whose students and staff commute daily along fixed routes between surrounding residential districts and the campus. Currently, commuters rely on informal word-of-mouth and messaging channels to coordinate shared rides, resulting in unconfirmed identities, buried messages, double bookings, high commercial transport expenses, and empty seats in private vehicles.

Students and staff at Nile University of Nigeria who commute along fixed routes between residential districts and campus experience coordination failures-including unconfirmed identities, buried messages, and double bookings-when arranging shared riders informally. Consequently, commuters face high commercial transport costs while available seats in private vehicles go unused.

#### 1.2.2 Business Goals & Verification Criteria
* **Reduce commuter transport expenditure:** Lower the out-of-pocket daily transport costs paid by students and staff using shared rides.
  * *Verification:* Compare average daily or monthly commute costs reported by participating students and staff against baseline commercial transport costs before the change is introduced.

* **Increase vehicle seat occupancy:** Make better use of available seats in private vehicles traveling among campus commute routes.
  * *Verification:* Measure the average number of occupied seats per private commute trip along fixed routes compared to baseline seat occupancy.

 * **Improve ride coordination reliability:** Reduce coordination errors such as double bookings and buried or missed ride arrangements.
   * *Verification:* Track the rate of scheduling conflicts, double bookings, and unfulfilled ride arrangements against current informal coordination baselines.
  
* **Strengthen identity and safety assurance:** Ensure commuter identities are confirmed prior to travel according to stakeholder-agreed rules.
  * *Verification:* Track the proportion of trips taken with confirmed participant identity against baseline informal coordination.

### 1.3 Product Overview

#### 1.3.1 Product Perspective & System Boundary
NileCars coordinates shared rides along fixed routes between residential districts in Abuja and the Nile University of Nigeria campus.

* **Inside the system:**
  * Matching and scheduling shared rides along fixed routes between residential districts and the Nile University of Nigeria campus.
  * Recording commuter identities, route/landmark options, departure times, seat counts, cost details, and seat reservations as defined in validated requirements.
  * Maintaining ride schedule and seat availability state to prevent double bookings.
 
* **Outside the system, but interacts with it:**
  * **Commuters:** Verified students and daily commuters acting as drivers offering seats or riders reserving seats.
  * **Nile University of Nigeria administration / campus authorities**
  * **External communication channels**

 * **Outside the system and irrelevant:**
   * Commercial public transport operators' internal business operations and pricing models outside campus ride-sharing.
   * Residential district municipal infrastructure, road maintenance, and traffic engineering.
   * Academic curriculum, grading and non-commute campus operations.

#### 1.3.2 Product Functions
* Commuter registration and verification status handling.
* Browsing and publishing trips along fixed routes with available landmarks, departure times, available seats, and cost information.
* Reserving and managing seat allocations on active trips.

#### 1.3.3 User Characteristics
* **Verified Driver:** A student or daily commuter driving along a fixed route to/from Nile University who offers available seats, sets departure details/landmarks/cost, and manages trip availability.
* **Verified Rider:** A student or daily commuter traveling along a fixed route to/from Nile University who searches trips by route, landmark, departure time, seat availability, and cost, and reserves a seat.
* **Administrator / Moderator:** 

#### 1.3.4 Limitations
* NileCars does not have unilateral authority over Nile University students/staff records or campus security enforcement unless formally authorized.
* Any numerical targets or operational policies not confirmed by stakeholders are marked as `TARGET_TO_BE_AGREED` rather than invented.

### 1.4 Definitions, Acronyms, and Abbreviations
* **Fixed Route:** A recurring commute path between a residential area/district and Nile University of Nigeria.
* **Landmark:** A recognizable pickup or drop-off point along a fixed route.
* **MoSCoW:** Prioritization scale consisting of **Must**, **Should**, **Could**, and **Won't**.
* **RTM:** Requirements Traceability Matrix.
* **SRS:** Software Requirements Specification.
* **TARGET_TO_BE_AGREED:** A requirement parameter or target metric that requires explicit confirmation from stakeholders before being finalized.

---

## 2. References

### 2.1 Normative & Project References
* ISO/IEC/IEEE 29148:2018, *Systems and software engineering - Life cycle processes - Requirements engineering*.
* SEN 207 Group Project (2026/2027) Specification and Marking Guide.
* 02_Requirements_Traceability_Matrix.xlsx (NileCars Group Bundle).
* 03_Elicitation_Evidence_Pack.pdf (NileCars Group Bundle).
* 04_Analysis_Pack.pdf (NileCars Group Bundle).
* 05_Validation_Pack.pdf (NileCars Group Bundle).
* 06_Acceptance_Test_Register.xlsx (NileCars Group Bundle).

---

## 3. Specific Requirements

### 3.1 External Interfaces

## 3.2 Functional Requirements

### 3.2.1 Must Have

#### FR-01: Post available rides
* **Statement:** The system shall allow an authenticated driver to create and publish a ride offer by entering the destination, departure date and time, and available seats.
* **Source Trace:** `SH-02 CR-04`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver selects the option to post a ride. |
| **Precondition** | Driver is authenticated and has access to the ride-posting function. |
| **Behaviour** | The system shall accept the destination, departure date, departure time and available-seat information and validate the required fields. |
| **Output / Effect** | A successfully submitted ride shall appear in the list of available rides with its details. |
| **Exception** | If mandatory information is missing or invalid, the system shall reject the submission and identify the fields requiring correction. |

#### FR-02: Search for available rides
* **Statement:** The system shall allow an authenticated passenger to search for available rides using a specified destination and travel date.
* **Source Trace:** `SH-01 CR-04; SH-02 CR-03`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger submits a ride-search request. |
| **Precondition** | Passenger is authenticated and the ride-search function is available. |
| **Behaviour** | The system shall compare the search criteria against published rides and identify matching available rides. |
| **Output / Effect** | The system shall display matching rides with their available ride details. |
| **Exception** | If no matching rides exist, the system shall display a message indicating that no available rides match the search criteria. |

#### FR-03: Respond to ride offers
* **Statement:** The system shall allow an authenticated passenger to submit a response to an available ride offer.
* **Source Trace:** `SH-02 CR-04`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger selects a published ride and submits a response. |
| **Precondition** | Passenger is authenticated and the selected ride is published and available. |
| **Behaviour** | The system shall record the passenger's response and associate it with the selected ride. |
| **Output / Effect** | The system shall display confirmation of the submitted response and make the response available to the driver. |
| **Exception** | If the ride is no longer available or the response cannot be submitted, the system shall notify the passenger and shall not record a successful response. |

#### FR-04: Agree on pickup points
* **Statement:** The system shall allow a driver and a passenger to propose and confirm a pickup point for a selected ride.
* **Source Trace:** `SH-01 CR-07; SH-02 CR-07`

| Part | Specification |
| :--- | :--- |
| **Trigger** | A driver or passenger submits a proposed pickup point for a ride. |
| **Precondition** | The ride exists and the driver and passenger are associated with the ride. |
| **Behaviour** | The system shall allow the proposed pickup point to be communicated to the other party and allow either party to confirm or propose an alternative. |
| **Output / Effect** | The system shall display the mutually confirmed pickup point to both parties. |
| **Exception** | If the parties have not agreed on a pickup point, the system shall indicate that the pickup point remains unconfirmed. |

#### FR-05: Share passenger locations
* **Statement:** The system shall allow an authenticated passenger to submit their current location to the driver associated with a selected ride for pickup coordination.
* **Source Trace:** `SH-02 CR-07`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger selects the option to share their location. |
| **Precondition** | Passenger is authenticated, associated with the selected ride and has granted the necessary location permission. |
| **Behaviour** | The system shall obtain or accept the passenger's location and make it available to the associated driver. |
| **Output / Effect** | The driver shall be able to view the shared passenger location. |
| **Exception** | If location permission is denied or location information cannot be obtained, the system shall notify the passenger and allow another location-sharing method, if supported. |

> **Clarification required:** `SH-02` described sending location details through text messages. Confirm whether the intended system must provide GPS-based location sharing, manually entered locations, or both.

#### FR-06: Agree on transportation costs
* **Statement:** The system shall allow a driver to propose a transportation cost for a ride and allow the associated passenger to accept or reject the proposed cost before departure.
* **Source Trace:** `SH-01 CR-12; SH-02 CR-11`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver submits a proposed transportation cost. |
| **Precondition** | A ride has been created and a passenger has expressed interest in joining it. |
| **Behaviour** | The system shall display the proposed cost and allow the passenger to accept or reject it. |
| **Output / Effect** | The system shall record the cost agreement status and make it visible to both parties. |
| **Exception** | If the passenger rejects the proposed cost or no agreement is reached, the system shall indicate that the cost remains unconfirmed. |

#### FR-09 (Parent Requirement): Display driver and vehicle information
* **Statement:** The system shall display the driver's profile picture, vehicle registration number, vehicle colour and vehicle type on the ride details screen before the passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-10; CR-13–CR-16`
* **Note:** Parent requirement encompassing child requirements `FR-07`, `FR-08`, `FR-14`, and `FR-15` (not double-counted in feature totals).

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger opens the details of an available ride. |
| **Precondition** | The ride is associated with a driver and a registered vehicle record. |
| **Behaviour** | The system shall retrieve and display the available driver and vehicle information. |
| **Output / Effect** | The passenger shall be able to view the driver's profile picture and the specified vehicle information before confirming a seat request. |
| **Exception** | If any required information is missing, the system shall identify the missing information and prevent confirmation until the required information is available. |

##### FR-07 (Child of FR-09): Display vehicle registration numbers
* **Statement:** The system shall display the registration number associated with a driver's vehicle on the ride details screen before the passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-13`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger opens the details of an available ride. |
| **Precondition** | The ride has an associated vehicle registration number. |
| **Behaviour** | The system shall retrieve and display the vehicle registration number. |
| **Output / Effect** | The passenger shall be able to view the registration number before confirming the seat request. |
| **Exception** | If the registration number is unavailable, the system shall indicate that the vehicle identification information is incomplete and prevent the ride from being confirmed until the required information is provided. |

##### FR-08 (Child of FR-09): Display vehicle types
* **Statement:** The system shall display the type of vehicle associated with an available ride on the ride details screen before the passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-15`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger opens an available ride's details. |
| **Precondition** | The ride has an associated vehicle type. |
| **Behaviour** | The system shall retrieve and display the vehicle type. |
| **Output / Effect** | The passenger shall be able to identify the vehicle type before confirming a seat request. |
| **Exception** | If vehicle type information is unavailable, the system shall display an appropriate information-unavailable message. |

---

### 3.2.2 Should Have

#### FR-10: Coordinate departure times
* **Statement:** The system shall allow drivers and passengers associated with a ride to propose and agree on a departure time before the ride begins.
* **Source Trace:** `SH-01 CR-03`

| Part | Specification |
| :--- | :--- |
| **Trigger** | A driver or passenger submits a proposed departure time. |
| **Precondition** | A ride has been published and passengers have expressed interest. |
| **Behaviour** | The system shall communicate the proposed departure time to the other associated party and allow confirmation or submission of an alternative time. |
| **Output / Effect** | The system shall display the agreed departure time to the driver and participating passengers. |
| **Exception** | If no agreement is reached, the system shall indicate that the departure time remains unconfirmed. |

#### FR-11: Support lecture-related travel schedules
* **Statement:** The system shall allow users to enter or select travel times corresponding to their lecture schedules when searching for or publishing rides.
* **Source Trace:** `SH-02 CR-01`

| Part | Specification |
| :--- | :--- |
| **Trigger** | A driver or passenger enters travel-schedule information. |
| **Precondition** | The user is authenticated and has access to the ride-posting or searching function. |
| **Behaviour** | The system shall accept the specified travel date and time and use them when identifying or publishing matching rides. |
| **Output / Effect** | The system shall display rides matching the specified travel schedule. |
| **Exception** | If no rides match the specified schedule, the system shall display a no-matching-rides message. |

> **Clarification required:** The interview supports lecture-related schedules but does not establish automatic access to university timetables. This version therefore uses manually entered or selected times.

#### FR-12: Identify potential passengers
* **Statement:** The system shall allow a driver to view the identity and university affiliation information of passengers who have responded to the driver's ride offer, subject to the agreed passenger eligibility rules.
* **Source Trace:** `SH-01 CR-09; SH-02 CR-09`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver opens the passenger responses associated with a ride. |
| **Precondition** | At least one passenger has responded to the ride offer. |
| **Behaviour** | The system shall retrieve and display the available identifying information for each responding passenger. |
| **Output / Effect** | The driver shall be able to view the list of responding passengers and their available identification information. |
| **Exception** | If no passengers have responded, the system shall display an empty-response message. |

> **Clarification required:** The original requirement does not establish which identity details should be displayed or whether passengers should be restricted to friends, classmates or friends of friends.

#### FR-13: Identify pickup points using landmarks
* **Statement:** The system shall allow users to enter a recognised landmark as a pickup location when proposing a meeting point.
* **Source Trace:** `SH-01 CR-06`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver or passenger enters a pickup location. |
| **Precondition** | A ride exists and the user is authorised to propose a pickup point. |
| **Behaviour** | The system shall accept and store the landmark entered as the proposed pickup location. |
| **Output / Effect** | The proposed landmark shall be displayed in the ride's pickup-point information. |
| **Exception** | If the location cannot be accepted or is incomplete, the system shall request a valid location entry. |

##### FR-14 (Child of FR-09): Display vehicle colours
* **Statement:** The system shall display the registered colour of the vehicle associated with an available ride before a passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-14`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger opens the ride details. |
| **Precondition** | The ride has an associated vehicle record containing its colour. |
| **Behaviour** | The system shall retrieve and display the vehicle colour. |
| **Output / Effect** | The passenger shall be able to view the vehicle colour before confirming a seat request. |
| **Exception** | If the colour is unavailable, the system shall indicate that the information is unavailable. |

##### FR-15 (Child of FR-09): Display drivers' profile pictures
* **Statement:** The system shall display the profile picture associated with a driver on the ride details screen before the passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-16`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger opens an available ride's details. |
| **Precondition** | The driver has an associated profile picture. |
| **Behaviour** | The system shall retrieve and display the driver's profile picture. |
| **Output / Effect** | The passenger shall be able to view the driver's profile picture. |
| **Exception** | If the profile picture is unavailable, the system shall display an appropriate placeholder and indicate that the picture is unavailable. |

#### FR-16: View driver reviews
* **Statement:** The system shall allow passengers to view submitted reviews associated with a driver before confirming a seat request.
* **Source Trace:** `SH-01 CR-17`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger selects the driver's reviews option. |
| **Precondition** | The driver has at least one submitted review. |
| **Behaviour** | The system shall retrieve and display the reviews associated with the selected driver. |
| **Output / Effect** | The passenger shall be able to read the available driver reviews. |
| **Exception** | If the driver has no reviews, the system shall display a message indicating that no reviews are available. |

#### FR-17: Manage ride cancellations and alternative arrangements
* **Statement:** The system shall allow a passenger to cancel an accepted ride arrangement and record the cancellation status.
* **Source Trace:** `SH-01 CR-05`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Passenger selects the cancel-ride option. |
| **Precondition** | The passenger has an accepted ride arrangement that has not yet started. |
| **Behaviour** | The system shall update the passenger's ride status to cancelled and notify the associated driver. |
| **Output / Effect** | The system shall display the updated cancellation status and make the driver aware of the cancellation. |
| **Exception** | If the ride has already started or cancellation is not permitted under the applicable rules, the system shall reject the request and display the reason. |

> **Clarification required:** Finding an alternative ride is a separate function. The interviewee indicated she finds her own ride, so automatic alternative-ride matching is excluded pending further stakeholder confirmation.

#### FR-18: Allow drivers to continue journeys after cancellations
* **Statement:** The system shall allow a driver to retain an active ride offer or proceed with the journey after a passenger cancels their participation, provided the driver has not cancelled the ride.
* **Source Trace:** `SH-02 CR-05`

| Part | Specification |
| :--- | :--- |
| **Trigger** | A passenger cancels their participation in a ride. |
| **Precondition** | The driver has an active ride and the journey has not been cancelled by the driver. |
| **Behaviour** | The system shall update the affected passenger's status without automatically cancelling the driver's ride. |
| **Output / Effect** | The driver shall be able to view the updated ride status and continue with the journey. |
| **Exception** | If the driver cancels the ride or the journey cannot proceed under the applicable rules, the system shall update the ride status and notify affected passengers. |

---

### 3.2.3 Could Have

#### FR-19: Support different transportation options
* **Statement:** The system shall allow users to select a transportation option from the transport modes supported by the application when creating or searching for a journey.
* **Source Trace:** `SH-01 CR-01`

| Part | Specification |
| :--- | :--- |
| **Trigger** | User selects the transportation option when creating or searching for a journey. |
| **Precondition** | User is authenticated and the transportation-selection function is available. |
| **Behaviour** | The system shall display the supported transportation options and allow the user to select one. |
| **Output / Effect** | The selected transportation option shall be associated with the journey or search request. |
| **Exception** | If the selected option is not supported, the system shall notify the user and request another selection. |

> **Clarification required:** The interview mentions bus, Bolt, bike and keke. The project sponsor must confirm whether all four modes are within the application's scope.

#### FR-20: Allow drivers to offer free or paid rides
* **Statement:** The system shall allow a driver to specify whether a published ride is free or paid when creating a ride offer.
* **Source Trace:** `SH-02 CR-10`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver selects the ride-pricing option when creating a ride. |
| **Precondition** | Driver is authenticated and has initiated the ride-posting process. |
| **Behaviour** | The system shall allow the driver to select either free or paid and record the selected pricing category. |
| **Output / Effect** | The selected pricing category shall be displayed in the published ride details. |
| **Exception** | If the driver does not select a pricing category, the system shall request the missing information before publishing the ride. |

#### FR-21: Calculate distance-based fares
* **Statement:** The system shall calculate the proposed transportation fare using the distance between the vehicle's current location and the passenger's specified destination, based on an approved fare-calculation rule.
* **Source Trace:** `SH-02 CR-10`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver requests a distance-based fare calculation. |
| **Precondition** | The vehicle's current location, passenger's destination and approved fare-calculation rule are available. |
| **Behaviour** | The system shall determine the relevant distance and apply the approved fare-calculation rule. |
| **Output / Effect** | The system shall display the calculated proposed fare to the driver for review and communication to the passenger. |
| **Exception** | If location information or the approved fare-calculation rule is unavailable, the system shall not generate a calculated fare and shall notify the driver. |

> **Clarification required:** The interview identifies distance as a basis for charging but does not specify a rate per kilometre, minimum fare or pricing formula. These must be agreed before this requirement can be fully verified.

#### FR-22: Control passenger acceptance and available seats
* **Statement:** The system shall allow a driver to specify the number of available passenger seats and accept or reject passenger requests for those seats.
* **Source Trace:** `SH-02 CR-12`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver creates a ride or receives a passenger request. |
| **Precondition** | Driver is authenticated and has an active ride offer. |
| **Behaviour** | The system shall allow the driver to specify available seats and accept or reject passenger requests, subject to the approved passenger eligibility rules. |
| **Output / Effect** | The system shall update the available-seat count and display the passenger request status. |
| **Exception** | If a request exceeds the remaining available seats or violates the eligibility rules, the system shall prevent acceptance and notify the driver. |

#### FR-23: Support flexible departure times
* **Statement:** The system shall allow a driver to specify a departure date and time of their choice when publishing a ride offer, rather than requiring the departure time to follow a fixed lecture schedule.
* **Source Trace:** `SH-02 CR-08`

| Part | Specification |
| :--- | :--- |
| **Trigger** | Driver enters the departure details when creating a ride. |
| **Precondition** | Driver is authenticated and has initiated the ride-posting process. |
| **Behaviour** | The system shall accept a valid departure date and time specified by the driver. |
| **Output / Effect** | The selected departure date and time shall be displayed in the published ride details. |
| **Exception** | If the departure date or time is invalid or does not satisfy the agreed scheduling rules, the system shall reject the entry and request correction. |

> **Clarification required:** "Whenever I'm bored" does not establish a specific scheduling rule. Validate this broader interpretation of driver-controlled departure times with `SH-02`.

---

## 3.4 Quality (Non-Functional) Requirements

#### NFR-01: Safety (Must Have)
* **Statement:** The system shall make the required driver and vehicle identification information available to passengers before they confirm a seat request.
* **Source Trace:** `SH-01 CR-10, CR-13–CR-16`

| Element | Specification |
| :--- | :--- |
| **Quality Attribute** | Safety |
| **Metric** | Percentage of eligible ride listings displaying all mandatory driver and vehicle identification fields. |
| **Target Value** | `TARGET_TO_BE_AGREED` |
| **Measurement Condition** | Test all eligible ride listings before seat confirmation and verify the presence of the required identification information. |

#### NFR-02: Trust and Transparency (Must Have)
* **Statement:** The system shall make available the driver's verified identification information and submitted driving reviews, where available, before a passenger confirms a seat request.
* **Source Trace:** `SH-01 CR-10, CR-17`

| Element | Specification |
| :--- | :--- |
| **Quality Attribute** | Trust and transparency |
| **Metric** | Percentage of eligible driver profiles for which the required identification and available review information can be successfully retrieved and displayed. |
| **Target Value** | `TARGET_TO_BE_AGREED` |
| **Measurement Condition** | Test a representative sample of driver profiles, including profiles with reviews and profiles without reviews, before seat confirmation. |

#### NFR-03: Usability (Should Have)
* **Statement:** The system shall enable users to complete the ride-posting, ride-searching and ride-response tasks using the available interface without requiring assistance from another person.
* **Source Trace:** `SH-01; SH-02`

| Element | Specification |
| :--- | :--- |
| **Quality Attribute** | Usability |
| **Metric 1** | Percentage of users who successfully complete each specified task without assistance. |
| **Metric 2** | Time taken to complete each specified task. |
| **Target Value** | `TARGET_TO_BE_AGREED` (for both metrics) |
| **Measurement Condition** | Conduct usability tests with representative student drivers and passengers performing ride posting, ride searching and ride responding. |

#### NFR-04: Privacy and Access Control (Should Have)
* **Statement:** The system shall restrict access to passengers' shared location information to the driver associated with the relevant ride and other users explicitly authorised to access that information.
* **Source Trace:** `SH-02 CR-07`

| Element | Specification |
| :--- | :--- |
| **Quality Attribute** | Privacy and access control |
| **Metric 1** | Number of successful unauthorised attempts to access passenger location information. |
| **Metric 2** | Percentage of authorised location-access requests successfully processed. |
| **Target Value** | `TARGET_TO_BE_AGREED` (for both metrics) |
| **Measurement Condition** | Conduct access-control tests using authorised drivers, unrelated drivers, unrelated passengers and unauthenticated users attempting to access shared location information. |

---

## 3.8.1 `TARGET_TO_BE_AGREED` Register

| Req ID | Quality Attribute | Metric | Requirement Target | Suggested Range (Suggestion Only) | Stakeholder Authority to Set It | Evidence to Bring | Confirmed? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `NFR-01` | Safety | Complete driver/vehicle info displayed | `TARGET_TO_BE_AGREED` | 95%–100% | Project sponsor / product owner; passenger reps; campus security | `SH-01` statements; `DOC-02` parking policy; passenger feedback | Pending |
| `NFR-02` | Trust | Required driver info & reviews displayed | `TARGET_TO_BE_AGREED` | 90%–100% | Project sponsor / product owner; `SH-01`; drivers | `SH-01` exact trust quote; proposed profile/review fields | Pending |
| `NFR-03` | Usability | Unassisted task completion rate | `TARGET_TO_BE_AGREED` | 85%–95% | Project sponsor / product owner; `SH-01`, `SH-02`; usability testers | Pilot usability tests; current messaging workflow | Pending |
| `NFR-03` | Usability | Task completion time (search / post / respond) | `TARGET_TO_BE_AGREED` | 30–90s / 1–3m / 15–60s | Project sponsor / product owner; `SH-01`, `SH-02`; usability testers | Pilot usability tests; prototype walkthrough | Pending |
| `NFR-04` | Privacy | Successful unauthorised access attempts | `TARGET_TO_BE_AGREED` | 0 successful attempts in defined test suite | Project sponsor / product owner; passengers; campus IT/security | `SH-02` location-sharing flow; role/access matrix; DFD | Pending |
| `NFR-04` | Privacy | Successful authorised access requests | `TARGET_TO_BE_AGREED` | 95%–100% | Project sponsor / product owner; passengers; campus IT/security | `SH-02` location-sharing flow; role/access matrix; DFD | Pending |


## 4. Verification (Acceptance Criteria)

### 4.1 Verification Matrix
