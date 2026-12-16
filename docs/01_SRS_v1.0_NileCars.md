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
  * **Nile University of Nigeria administration / campus authorities:**
  * **External communication channels:**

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
* **Administrator / Moderator:** GAP.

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

#### 3.1.1 User Interfaces 

#### 3.1.2 Hardware Interfaces

#### 3.1.3 Software Interfaces

#### 3.1.4 Communications Interfaces

### 3.2 Functional Requirements

#### 3.2.1 Identity & Verification

#### 3.2.2 Route, Landmark & Schedule Management

#### 3.2.3 Trip Posting & Seat Availability

#### 3.2.4 Cost Display & Seat Reservation

#### 3.2.5 Cancellation & Updates

### 3.3 Usability Requirements

### 3.4 Performance Requirements

### 3.5 Logical Database Requirements

### 3.6 Design Constraints

### 3.7 Software System Attributes

#### 3.7.1 Reliability & Availabilty

#### 3.7.2 Security & Privacy

#### 3.7.3 Maintainability & Portability

### 3.8 Supporting Information & Open Gaps

#### 3.8.1 Honest Gaps & TARGET_TO_BE_AGREED Register

---

## 4. Verification (Acceptance Criteria)

### 4.1 Verification Matrix
