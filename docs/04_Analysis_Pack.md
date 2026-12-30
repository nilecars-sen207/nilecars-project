# Analysis Pack - NileCars (v1.0)

* **Course / Project:** SEN 207 Group Project (2026/27) - NileCars
* **Source Evidence:** 03_Elicitation_Evidence_Pack

---

## 1. Classification Rules & Candidate Requirement Set

### 1.1 Classification Decision Rules
| Classification | Decision Rule |
| :--- | :--- |
| **Functional Requirement (FR)** | Describes a service, action, or behavior the system must provide. |
| **Quality / Non-Functional Requirement (NFR)** | Describes how well the system must perform or a quality it must possess. |
| **Constraint** | Restricts the solution through an external condition, standard, law, technology, or organizational limitation. |
| **Business Rule** | Defines a policy, calculation, or condition governing the business process. |
| **Design Decision** | Specifies how the system will be implemented or the particular solution chosen. |
| **Not a Requirement** | Describes an experience, observation, assumption, or vague statement without establishing a verifiable system need. |

### 1.2 Documentary Candidate Requirements (DOC-01 - DOC-03)
| Candidate | Source | Classification | Reason |
| :--- | :--- | :--- | :--- |
| Student ID Number | `DOC-03` | Not a requirement yet (Data Item) | Verification of university affiliation is proposed, pending confirmed investigation. |
| Lecture Start/End Time | `DOC-01` | Not a requirement yet (Data Item) | Contextual timetable data; supports scheduling but is not itself a system obligation. |
| Vehicle Parking Permit Status | `DOC-02` | Business rule (provisional) | Suggests campus-entry eligibility rule; university authority must confirm if mandatory. |


### 1.3 Stakeholder Candidate Requirements (`SH-01` & `SH-02`)

| ID | Source | Initial Classification | Final Verdict | Rule & Explanation |
| :--- | :--- | :--- | :--- | :--- |
| `CR-01` | `SH-01` | Functional | Functional | System supports different transportation options. |
| `CR-02` | `SH-01` | Not a requirement | Not a requirement | Traffic difficulty describes a problem, not a specified system function. |
| `CR-03` | `SH-01` | Functional | Functional | Coordinating departure times is a candidate system service. |
| `CR-04` | `SH-01` | Functional | Functional | Finding and sharing rides with friends is a system capability. |
| `CR-05` | `SH-01` | Functional | Functional | Handling cancelled rides and alternative arrangements describes system behaviour. |
| `CR-06` | `SH-01` | Design decision (provisional) | **Functional** *(reclassified)* | Supporting location identification via landmarks specifies system behaviour, not a technical/UI implementation. |
| `CR-07` | `SH-01` | Functional | Functional | Agreeing on meeting points is a system-supported activity. |
| `CR-08` | `SH-01` | Not a requirement yet | Not a requirement yet | *"It depends"* is too vague to establish a clear system obligation. |
| `CR-09` | `SH-01` | Functional | Functional | Identifying potential passengers is a system capability. |
| `CR-10` | `SH-01` | Quality (safety), with functional elements | Quality (safety) + Functional | Safety/trust is a quality objective; supporting checks/info/reviews maps to functional requirements. |
| `CR-11` | `SH-01` | Business rule | Business rule | Equal sharing of total transport cost among passengers states a cost-allocation policy. |
| `CR-12` | `SH-01` | Business rule | Business rule | Cost arrangements must be acceptable to both parties. |
| `CR-13` | `SH-01` | Design decision | **Functional** *(reclassified)* | Displaying a vehicle registration number is system behaviour/information provision, not an implementation choice. |
| `CR-14` | `SH-01` | Design decision | **Functional** *(reclassified)* | Displaying vehicle colour is system information provision. |
| `CR-15` | `SH-01` | Design decision | **Functional** *(reclassified)* | Displaying vehicle type is system information provision. |
| `CR-16` | `SH-01` | Design decision | **Functional** *(reclassified)* | Displaying a driver profile picture is system information provision. |
| `CR-17` | `SH-01` | Functional | Functional | Providing driver reviews is a system capability. |
| `CR-01` | `SH-02` | Functional | Functional | Supporting lecture-related commuting schedules is a system capability. |
| `CR-02` | `SH-02` | Not a requirement | Not a requirement | Traffic and fuel expenses describe problems rather than a specified system function. |
| `CR-03` | `SH-02` | Functional | Functional | Supporting ride-sharing with familiar campus contacts is a system capability. |
| `CR-04` | `SH-02` | Functional | Functional | Broadcasting ride availability and receiving responses describes system behaviour. |
| `CR-05` | `SH-02` | Functional | Functional | Allowing a driver to continue a journey independently after cancellation describes system behaviour. |
| `CR-06` | `SH-02` | Not a requirement yet | Not a requirement yet | Maitama is contextual journey data, not a standalone system obligation. |
| `CR-07` | `SH-02` | Functional | Functional | Sharing passenger locations and determining meeting points describes system behaviour. |
| `CR-08` | `SH-02` | Not a requirement yet | Not a requirement yet | *"Whenever I'm bored"* describes personal behaviour, not a defined system requirement. |
| `CR-09` | `SH-02` | Business rule | Business rule | Restricting passengers to known contacts states an eligibility policy. |
| `CR-10` | `SH-02` | Business rule | Business rule | Offering free rides or charging by distance states alternative pricing policies. |
| `CR-11` | `SH-02` | Business rule | Business rule | Requiring mutual agreement on cost before departure states a transaction condition. |
| `CR-12` | `SH-02` | Business rule | Business rule | Restricting passenger acceptance to connected people states an eligibility policy (with solo travel as a related capability). |


---

## 2. Duplicate Consolidation & Compound Requirements

### 2.1 Duplicates & Overlapping Requirements

| Consolidated ID | Source Requirements | Relationship | Recommended Action |
| :--- | :--- | :--- | :--- |
| `CONS-01` | `SH-01 CR-04` and `SH-02 CR-03` | Both concern sharing rides with friends or familiar campus contacts. | Consolidate into one requirement, retaining both stakeholder references. |
| `CONS-02` | `SH-01 CR-07` and `SH-02 CR-07` | Both concern agreeing on meeting points; `SH-02` adds passenger location sharing. | Consolidate into one meeting-point requirement and include location-sharing capability. |
| `CONS-03` | `SH-01 CR-09` and `SH-02 CR-09` | Both concern identifying or selecting familiar passengers. | Consolidate, while preserving the difference in how restrictive each stakeholder's preference is. |
| `CONS-04` | `SH-01 CR-11` and `SH-02 CR-10` | Both concern transportation cost arrangements. | Consolidate under cost management, with separate pricing policies pending resolution. |
| `CONS-05` | `SH-01 CR-12` and `SH-02 CR-11` | Both require agreement between driver and passenger on costs. | Consolidate into one cost-agreement requirement. |
| `CONS-06` | `SH-01 CR-03` and `SH-01 CR-08` | Both concern flexible departure arrangements. | Merge after clarifying what circumstances influence departure times. |
| `CONS-07` | `SH-01 CR-05` and `SH-02 CR-05` | Both concern what happens when ride arrangements change. | Treat as related requirements, not exact duplicates: one concerns the passenger finding another ride, the other concerns the driver continuing independently. |
| `CONS-08` | `SH-01 CR-10` and `SH-02 CR-09` | Both express a concern about trust and familiarity. | Treat as related requirements, not duplicates: one concerns passenger safety, the other establishes driver eligibility rules. |

### 2.2 Compound Statements Split into Atomic Requirements

| Original ID | Separate Atomic Requirements |
| :--- | :--- |
| **`SH-01 CR-01`** | 1. Support bus transportation.<br>2. Support Bolt transportation.<br>3. Support bike transportation.<br>4. Support keke transportation. |
| **`SH-01 CR-10`** | 1. Provide driver trust information.<br>2. Provide information supporting passenger safety decisions. |
| **`SH-01 CR-11`** | 1. Calculate the total transportation cost.<br>2. Divide the cost equally among passengers. |
| **`SH-02 CR-01`** | 1. Support weekday commuting.<br>2. Support morning departures.<br>3. Support afternoon/evening returns.<br>4. Accommodate lecture schedules. |
| **`SH-02 CR-02`** | 1. Help users manage traffic difficulties.<br>2. Help users address transportation expenses arising from fuel costs. |
| **`SH-02 CR-04`** | 1. Allow drivers to publish departure times.<br>2. Allow drivers to publish destinations.<br>3. Allow interested passengers to respond. |
| **`SH-02 CR-05`** | 1. Allow drivers to continue their journeys after a cancellation.<br>2. Allow drivers to proceed without passengers. |
| **`SH-02 CR-07`** | 1. Allow passengers to share their current locations.<br>2. Allow drivers to use those locations to determine meeting points. |
| **`SH-02 CR-10`** | 1. Allow drivers to offer free rides.<br>2. Allow drivers to charge fares.<br>3. Calculate fares using distance from the vehicle's current location. |
| **`SH-02 CR-12`** | 1. Allow drivers to accept connected passengers.<br>2. Allow drivers to reject unconnected passengers.<br>3. Allow drivers to travel alone when no passenger requests a seat. |

> **Note:** `SH-01 CR-13`, `CR-14`, `CR-15`, and `CR-16` are already properly separated into atomic requirements (four distinct vehicle/driver attributes) and should not be merged into one untestable statement.
---

## 3. Conflict Log

| Conflict ID | Sources | Position A | Position B | Conflict Type | Resolution Owner | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CF-01` | `SH-01 CR-11` vs `SH-02 CR-10` | Total cost divided equally among passengers | Fare calculated by distance from vehicle location | Conflict of values / business policy | Project owner + `SH-01`, `SH-02` | Unresolved |
| `CF-02` | `SH-02 CR-10` vs `SH-01 CR-11` | Free rides for friends, optional charging | Shared expenses divided among passengers | Potential conflict of values | Project owner + `SH-01`, `SH-02` | Unresolved |
| `CF-03` | `SH-01 CR-09` vs `SH-02 CR-09/12` | Same department and residential area | Known contacts / friends of close friends only | Potential conflict of values | Project owner + `SH-01`, `SH-02` | Unresolved |
| `CF-04` | `SH-01 CR-03/08` vs `SH-02 CR-01/08` | Flexible, passenger-dependent departures | Lecture-schedule or driver-preference departures | Possible operational priority conflict | Product owner + `SH-01`, `SH-02` | Needs validation |
| `CF-05` | `SH-01 CR-01` vs `SH-02 CR-04/10` | Buses, Bolt, bikes, keke | Private-car seat sharing only | Potential conflict of scope / priorities | Project owner | Resolved |

---

## 4. Provisional MoSCoW Prioritization

### 4.1 Must / Should / Could / Won't Table

#### Must Have
| Requirement | Reason |
| :--- | :--- |
| `SH-01 CR-04` – Find and share rides. | Core purpose of the application. |
| `SH-02 CR-04` – Drivers publish ride availability and receive responses. | Essential for connecting drivers and passengers. |
| `SH-01 CR-07` – Agree on meeting points. | Needed to coordinate a journey. |
| `SH-02 CR-07` – Share passenger locations. | Supports pickup coordination. |
| `SH-01 CR-11` – Calculate shared costs. | Supports the stated cost-sharing purpose, subject to pricing-policy agreement. |
| `SH-02 CR-11` – Agree on costs before departure. | Prevents uncertainty about payment arrangements. |
| `SH-01 CR-13` – Display vehicle registration number. | Supports vehicle identification. |
| `SH-01 CR-15` – Display vehicle type. | Helps passengers identify their intended vehicle. |
| `SH-01 CR-10` – Support passenger trust and safety. | Important for a system involving shared journeys. |

#### Should Have
| Requirement | Reason |
| :--- | :--- |
| `SH-01 CR-01` – Different transportation options. | Useful, but depends on the agreed project scope. |
| `SH-01 CR-03` – Coordinate departure times. | Improves journey coordination. |
| `SH-01 CR-05` – Handle ride cancellations. | Improves reliability. |
| `SH-01 CR-09` – Identify other passengers. | Helps users make informed matching decisions. |
| `SH-01 CR-14` – Display vehicle colour. | Provides additional vehicle identification. |
| `SH-01 CR-16` – Display driver's profile picture. | Supports identification and confidence. |
| `SH-01 CR-17` – Display driver reviews. | Helps passengers evaluate drivers. |
| `SH-02 CR-01` – Support lecture-related schedules. | Useful for the university commuting context. |
| `SH-02 CR-05` – Allow drivers to continue independently after cancellations. | Supports driver flexibility. |
| `SH-02 CR-09` – Restrict passengers to known contacts. | Important to the interviewed driver's preferred operating policy, but requires scope agreement. |

#### Could Have
| Requirement | Reason |
| :--- | :--- |
| `SH-01 CR-06` – Identify pickup points using landmarks. | An additional location-identification option. |
| `SH-01 CR-12` – Flexible cost communication arrangements. | Could improve communication, although agreement itself should be retained. |
| `SH-02 CR-03` – Support sharing rides with familiar campus contacts. | Useful enhancement, overlapping with `SH-01 CR-04`. |
| `SH-02 CR-08` – Flexible driver-determined departures. | Could accommodate non-routine journeys. |
| `SH-02 CR-10` – Free rides and distance-based charging. | Depends on the final pricing policy. |
| `SH-02 CR-12` – Driver control over seat availability. | Useful additional control, subject to the passenger eligibility policy. |

#### Won't Have (for the current scope)
| Candidate | Reason |
| :--- | :--- |
| `SH-01 CR-02` – Manage traffic difficulties. | The interview establishes traffic as a problem, but does not establish a specific solution. |
| `SH-02 CR-02` – Manage traffic and fuel costs. | Requires further investigation before a system capability can be defined. |
| `SH-02 CR-06` – Maitama route identification. | A particular origin location is not necessarily a general system requirement. |
| `SH-01 CR-08` – "It depends." | Too vague to prioritise as a requirement. |
| `SH-02 CR-08` – "Whenever I'm bored." | Personal behaviour rather than an established system need. |

### 4.2 Prioritization Decisions NOT Ours to Make

| Decision | Who Should Decide? |
| :--- | :--- |
| Whether rides are free, equally shared, or distance-based | SH-01, SH-02, and project sponsor / product owner |
| Whether passengers must be known contacts | Project sponsor / product owner, drivers, and passenger representatives |
| Whether the application supports multiple transport modes | Project sponsor / product owner |
| Whether driver reviews and profile photographs are mandatory | Product owner and relevant stakeholders, considering privacy and safety |
| Whether traffic management is included | Project sponsor / product owner, based on scope and feasibility |
| Whether lecture timetable integration is essential | Students, university representatives, and product owner |
| Whether location sharing is mandatory or optional | Passengers, drivers, and product owner, considering privacy |
| Whether parking permit verification is mandatory | University / campus administration |
| Whether university identity verification is mandatory | University administration and project sponsor |
| Whether a feature can be delivered within the available budget and time | Project sponsor and development team |

---

## 5. Orphan Requirements & Unverified Gaps

| Candidate | Source | Why Stakeholder Ownership Is Missing | Action Taken |
| :--- | :--- | :--- | :--- |
| Student ID Number | `DOC-03` | Does not identify who requested verification | |
| Lecture Start/End Time | `DOC-01` | Does not identify who requires timetable integration | |
| Vehicle Parking Permit Status |` DOC-02` | Responsible university authority not named | Kept Provisional |
| Traffic / Fuel Management | `SH-01 CR-02`,` SH-02 CR-02` | Problem reported, but solution inferred by analyst | Deleted from committed scope |
| Vague Statements | `SH-01 CR-08`, `SH-02 CR-08` | *"It depends"* / *"Whenever I'm bored"* | Excluded - insufficient requirement |

---

## 6. Stage 8 Interrogation & Review Notes
* **Reclassifications made:** Overrode AI's initial *"Design decision"* labels on `SH-01 CR-06` (landmarks) and `CR-13` - `CR-16` (vehicle plate, color, type, driver photo) to **Functional Requirements** because displaying/identifying required information is system behavior, not an implementation choice.
* **Traceability preserved:** All consolidated items retain their original IDs.

---

---

## 7. Use Cases (`UC-01` – `UC-14`) — Stage 10

* **Traceability Rule:** Every use case, precondition, flow step, exception, and postcondition links back to `FR-01`–`FR-23` or `NFR-01`–`NFR-04`.

### UC-01: Post an Available Ride
* **Requirement Trace:** `FR-01`, `FR-20`, `FR-22`, `FR-23`
* **Primary Actor:** Driver
* **Preconditions:**
  * The driver is authenticated (`FR-01`).
  * The driver can access the ride-posting function (`FR-01`).
* **Main Success Scenario:**
  1. The driver selects *Post a Ride* (`FR-01`).
  2. The system displays the ride-posting fields (`FR-01`).
  3. The driver enters the destination, departure date, departure time, and available seats (`FR-01`, `FR-22`, `FR-23`).
  4. The driver selects whether the ride is free or paid (`FR-20`).
  5. The system validates the required information (`FR-01`).
  6. The system publishes the ride and displays it among available rides (`FR-01`).
* **Exception Paths:**
  * **E1:** If mandatory ride information is missing or invalid, the system rejects the submission and identifies the fields requiring correction (`FR-01`).
  * **E2:** If the driver does not select a free or paid pricing category, the system requests the missing selection before publication (`FR-20`).
  * **E3:** If the departure date or time does not satisfy agreed scheduling rules, the system rejects the entry and requests correction (`FR-23`).
* **Postcondition:** A successfully submitted ride is published with its ride details (`FR-01`, `FR-20`, `FR-22`, `FR-23`).

### UC-02: Search for Available Rides
* **Requirement Trace:** `FR-02`, `FR-11`, `FR-19`
* **Primary Actor:** Passenger
* **Preconditions:**
  * The passenger is authenticated (`FR-02`).
  * The ride-search function is available (`FR-02`).
* **Main Success Scenario:**
  1. The passenger opens the ride-search function (`FR-02`).
  2. The passenger enters a destination and travel date (`FR-02`).
  3. The passenger enters or selects a travel time corresponding to their schedule, where applicable (`FR-11`).
  4. The passenger selects a supported transportation option, where applicable (`FR-19`).
  5. The system compares the search criteria with published rides (`FR-02`).
  6. The system displays matching available rides (`FR-02`, `FR-11`).
* **Exception Paths:**
  * **E1:** If no published ride matches the search criteria, the system displays a no-matching-rides message (`FR-02`, `FR-11`).
  * **E2:** If the selected transportation option is unsupported, the system notifies the passenger and requests another selection (`FR-19`).
* **Postcondition:** Matching available rides are displayed, or the system displays that no matching rides were found (`FR-02`, `FR-11`, `FR-19`).

### UC-03: Respond to a Ride Offer
* **Requirement Trace:** `FR-03`, `FR-22`
* **Primary Actor:** Passenger
* **Supporting Actor:** Driver
* **Preconditions:**
  * The passenger is authenticated (`FR-03`).
  * The selected ride is published and available (`FR-03`).
* **Main Success Scenario:**
  1. The passenger selects an available ride (`FR-03`).
  2. The passenger submits a response to the ride offer (`FR-03`).
  3. The system records the response against the selected ride (`FR-03`).
  4. The system confirms the response to the passenger (`FR-03`).
  5. The system makes the response available to the driver (`FR-03`).
  6. The driver reviews the response and accepts or rejects the passenger request, subject to available seats and eligibility rules (`FR-22`).
* **Exception Paths:**
  * **E1:** If the ride is no longer available, the system notifies the passenger and does not record a successful response (`FR-03`).
  * **E2:** If the response cannot be submitted, the system notifies the passenger and does not display a successful submission (`FR-03`).
  * **E3:** If the request exceeds the remaining available seats or violates the approved eligibility rules, the system prevents the driver from accepting it (`FR-22`).
* **Postcondition:** The passenger's response is recorded and its status is available to the driver. If accepted, the system updates the available-seat count (`FR-03`, `FR-22`).

### UC-04: Agree on a Pickup Point
* **Requirement Trace:** `FR-04`, `FR-13`
* **Primary Actors:** Driver and Passenger
* **Preconditions:**
  * The ride exists (`FR-04`).
  * The driver and passenger are associated with the ride (`FR-04`).
* **Main Success Scenario:**
  1. Either party proposes a pickup point (`FR-04`).
  2. The proposing party enters a location or recognised landmark (`FR-13`).
  3. The system communicates the proposed pickup point to the other party (`FR-04`).
  4. The other party confirms the point or proposes an alternative (`FR-04`).
  5. The parties agree on the pickup point (`FR-04`).
  6. The system displays the mutually confirmed point to both parties (`FR-04`).
* **Exception Paths:**
  * **E1:** If the entered location is incomplete or cannot be accepted, the system requests a valid location entry (`FR-13`).
  * **E2:** If the parties do not agree, the system indicates that the pickup point remains unconfirmed (`FR-04`).
* **Postcondition:** A mutually confirmed pickup point is recorded and displayed to both parties, or the pickup point remains unconfirmed (`FR-04`, `FR-13`).

### UC-05: Share a Passenger's Location
* **Requirement Trace:** `FR-05`, `NFR-04`
* **Primary Actor:** Passenger
* **Supporting Actor:** Associated Driver
* **Preconditions:**
  * The passenger is authenticated and associated with the selected ride (`FR-05`).
  * The passenger has granted the necessary location permission if GPS is used (`FR-05`).
* **Main Success Scenario:**
  1. The passenger selects *Share Location* (`FR-05`).
  2. The system obtains or accepts the passenger's location (`FR-05`).
  3. The system makes the location available to the driver associated with the ride (`FR-05`, `NFR-04`).
  4. The associated driver views the shared location (`FR-05`).
* **Exception Paths:**
  * **E1:** If location permission is denied, the system notifies the passenger (`FR-05`).
  * **E2:** If the location cannot be obtained, the system notifies the passenger and offers another supported sharing method, if available (`FR-05`).
  * **E3:** If an unrelated or unauthenticated user attempts to access the location, the system denies access (`NFR-04`).
* **Postcondition:** The shared location is available to authorised users associated with the ride only (`FR-05`, `NFR-04`).

### UC-06: Agree on Transportation Costs
* **Requirement Trace:** `FR-06`, `FR-20`, `FR-21`
* **Primary Actors:** Driver and Passenger
* **Preconditions:**
  * A ride has been created (`FR-06`).
  * A passenger has expressed interest in joining the ride (`FR-06`).
* **Main Success Scenario:**
  1. The driver enters a proposed transportation cost (`FR-06`).
  2. The system displays the proposed cost to the passenger (`FR-06`).
  3. The passenger accepts the proposed cost (`FR-06`).
  4. The system records the cost agreement status (`FR-06`).
  5. The system makes the agreed status visible to both parties (`FR-06`).
* **Exception Paths:**
  * **E1:** If the passenger rejects the proposed cost, the system records that the cost has not been agreed (`FR-06`).
  * **E2:** If no agreement is reached before departure, the system continues to display the cost as unconfirmed (`FR-06`).
  * **E3:** If a distance-based fare is requested but the location information or approved fare rule is unavailable, the system does not generate a calculated fare (`FR-21`).
* **Postcondition:** The transportation cost is recorded as agreed or remains unconfirmed (`FR-06`).

### UC-07: View Driver and Vehicle Information
* **Requirement Trace:** `FR-07`, `FR-08`, `FR-09`, `FR-14`, `FR-15`, `NFR-01`, `NFR-02`
* **Primary Actor:** Passenger
* **Precondition:** The passenger opens the details of an available ride (`FR-09`).
* **Main Success Scenario:**
  1. The passenger opens the ride details (`FR-09`).
  2. The system retrieves the driver's profile picture (`FR-09`, `FR-15`).
  3. The system retrieves the vehicle registration number (`FR-07`).
  4. The system retrieves the vehicle type (`FR-08`).
  5. The system retrieves the vehicle colour (`FR-14`).
  6. The system displays the available driver and vehicle information before the passenger confirms a seat request (`FR-09`, `NFR-01`).
* **Exception Paths:**
  * **E1:** If the registration number is unavailable, the system identifies the missing vehicle information and prevents confirmation until the required information is supplied (`FR-07`).
  * **E2:** If the vehicle type or colour is unavailable, the system displays an information-unavailable message (`FR-08`, `FR-14`).
  * **E3:** If the driver's profile picture is unavailable, the system displays a placeholder and indicates that the picture is unavailable (`FR-15`).
* **Postcondition:** The passenger has access to the available driver and vehicle identification information before confirming a seat request (`FR-09`, `NFR-01`, `NFR-02`).

### UC-08: View Driver Reviews
* **Requirement Trace:** `FR-16`, `NFR-02`
* **Primary Actor:** Passenger
* **Precondition:** The passenger has opened the selected driver's information or ride details (`FR-16`).
* **Main Success Scenario:**
  1. The passenger selects the driver's reviews option (`FR-16`).
  2. The system retrieves the reviews associated with the driver (`FR-16`).
  3. The system displays the available reviews (`FR-16`, `NFR-02`).
* **Exception Paths:**
  * **E1:** If the driver has no submitted reviews, the system displays a message indicating that no reviews are available (`FR-16`).
  * **E2:** If the reviews cannot be retrieved, the system informs the passenger that the reviews are temporarily unavailable (`FR-16`).
* **Postcondition:** The passenger can view the available reviews or is informed that none are available (`FR-16`, `NFR-02`).

### UC-09: Identify Potential Passengers
* **Requirement Trace:** `FR-12`
* **Primary Actor:** Driver
* **Precondition:** At least one passenger has responded to the driver's ride offer (`FR-12`).
* **Main Success Scenario:**
  1. The driver opens the passenger responses for a ride (`FR-12`).
  2. The system retrieves the responding passengers' available identification and university-affiliation information (`FR-12`).
  3. The system displays the responding passengers and their available information to the driver (`FR-12`).
* **Exception Paths:**
  * **E1:** If no passenger has responded, the system displays an empty-response message (`FR-12`).
  * **E2:** If identifying information is unavailable for a responding passenger, the system indicates that the information is unavailable (`FR-12`).
* **Postcondition:** The driver can view the available identification information for responding passengers (`FR-12`).

### UC-10: Coordinate Departure Times
* **Requirement Trace:** `FR-10`, `FR-11`, `FR-23`
* **Primary Actors:** Driver and Passenger
* **Preconditions:**
  * A ride has been published (`FR-10`).
  * A passenger has expressed interest in the ride (`FR-10`).
* **Main Success Scenario:**
  1. The driver or passenger proposes a departure time (`FR-10`).
  2. The system communicates the proposed time to the other party (`FR-10`).
  3. The other party confirms the time or proposes an alternative (`FR-10`).
  4. The parties agree on a departure time (`FR-10`).
  5. The system displays the agreed time to the driver and participating passengers (`FR-10`).
* **Exception Paths:**
  * **E1:** If no agreement is reached, the system indicates that the departure time remains unconfirmed (`FR-10`).
  * **E2:** If the entered date or time is invalid or violates the agreed scheduling rules, the system rejects it and requests correction (`FR-23`).
* **Postcondition:** The agreed departure time is displayed, or the departure time remains unconfirmed (`FR-10`, `FR-23`).

### UC-11: Cancel a Passenger's Ride Arrangement
* **Requirement Trace:** `FR-17`, `FR-18`
* **Primary Actor:** Passenger
* **Supporting Actor:** Driver
* **Precondition:** The passenger has an accepted ride arrangement that has not yet started (`FR-17`).
* **Main Success Scenario:**
  1. The passenger selects the cancel-ride option (`FR-17`).
  2. The system updates the passenger's ride status to cancelled (`FR-17`).
  3. The system notifies the associated driver (`FR-17`).
  4. The system retains the driver's active ride offer unless the driver cancels it (`FR-18`).
  5. The driver views the updated ride status and can continue with the journey (`FR-18`).
* **Exception Paths:**
  * **E1:** If the ride has already started, the system rejects the cancellation request and displays the reason (`FR-17`).
  * **E2:** If cancellation is not permitted under the applicable rules, the system rejects the request and displays the reason (`FR-17`).
  * **E3:** If the driver cancels the ride, the system updates the ride status and notifies affected passengers (`FR-18`).
* **Postcondition:** The passenger's cancellation is recorded and the driver is notified; the driver's ride remains active unless the driver cancels it (`FR-17`, `FR-18`).

### UC-12: Select a Transportation Option
* **Requirement Trace:** `FR-19`
* **Primary Actor:** User (Driver or Passenger)
* **Precondition:** The user is authenticated and the transportation-selection function is available (`FR-19`).
* **Main Success Scenario:**
  1. The user starts creating a ride or searching for a journey (`FR-19`).
  2. The system displays the transportation options supported by the application (`FR-19`).
  3. The user selects an option (`FR-19`).
  4. The system associates the selected option with the ride or search request (`FR-19`).
* **Exception Paths:**
  * **E1:** If the selected option is unsupported, the system notifies the user (`FR-19`).
  * **E2:** If the user does not select an option where one is required, the system requests a selection (`FR-19`).
* **Postcondition:** The selected transportation option is associated with the ride or search request (`FR-19`).

### UC-13: Calculate a Distance-Based Fare
* **Requirement Trace:** `FR-21`
* **Primary Actor:** Driver
* **Preconditions:**
  * The driver has initiated a distance-based fare calculation (`FR-21`).
  * The vehicle's current location, passenger's destination, and approved fare-calculation rule are available (`FR-21`).
* **Main Success Scenario:**
  1. The driver requests a distance-based fare calculation (`FR-21`).
  2. The system determines the relevant distance between the vehicle's current location and the passenger's destination (`FR-21`).
  3. The system applies the approved fare-calculation rule (`FR-21`).
  4. The system displays the proposed fare to the driver (`FR-21`).
* **Exception Paths:**
  * **E1:** If the vehicle's current location is unavailable, the system does not calculate the fare and notifies the driver (`FR-21`).
  * **E2:** If the passenger's destination is unavailable, the system does not calculate the fare and notifies the driver (`FR-21`).
  * **E3:** If the approved fare-calculation rule is unavailable, the system does not generate a calculated fare (`FR-21`).
* **Postcondition:** A proposed fare is displayed to the driver, or the system reports why it could not calculate one (`FR-21`).

### UC-14: Manage Passenger Seats and Requests
* **Requirement Trace:** `FR-22`
* **Primary Actor:** Driver
* **Supporting Actor:** Passenger
* **Preconditions:**
  * The driver is authenticated (`FR-22`).
  * The driver has an active ride offer (`FR-22`).
* **Main Success Scenario:**
  1. The driver specifies the number of available passenger seats (`FR-22`).
  2. A passenger submits a request to join the ride (`FR-03`, `FR-22`).
  3. The driver reviews the request (`FR-22`).
  4. The driver accepts or rejects the request (`FR-22`).
  5. If accepted, the system updates the available-seat count (`FR-22`).
  6. The system displays the passenger's request status (`FR-22`).
* **Exception Paths:**
  * **E1:** If the request exceeds the remaining available seats, the system prevents acceptance (`FR-22`).
  * **E2:** If the passenger violates the approved eligibility rules, the system prevents acceptance (`FR-22`).
* **Postcondition:** The passenger request has an updated status and the available-seat count reflects accepted requests (`FR-22`).

## 8. Concrete Scenarios — Stage 10

> **Illustrative Note:** The particulars below are realistic illustrative examples for modelling and walkthroughs; they do not represent real-world claims about actual users or trips.

### Scenario 1: A Driver Posts an Available Ride (`UC-01`)
* **Requirement Trace:** `FR-01`, `FR-20`, `FR-22`, `FR-23`

| Field | Details |
| :--- | :--- |
| **Driver** | Chinedu Okafor, a student driver |
| **Destination** | Nile University of Nigeria, Abuja |
| **Departure Date** | 12 January 2027 |
| **Departure Time** | 07:30 WAT |
| **Available Seats** | 3 |
| **Pricing Category** | Paid |

* **Scenario Description:** Chinedu logs into the NileCars application and selects **Post a Ride**. He enters *Nile University of Nigeria, Abuja* as his destination and selects *12 January 2027* at *07:30 WAT* as his departure date and time. He indicates that *3* passenger seats are available and selects the **Paid** pricing category. The system validates the required information and publishes the ride so it appears in the available-rides list for passengers to find.
* **Expected Result:** The ride is successfully published with its destination, departure date, departure time, available seats, and paid-ride category (`FR-01`, `FR-20`, `FR-22`, `FR-23`).

### Scenario 2: A Passenger Searches for an Available Ride (`UC-02`)
* **Requirement Trace:** `FR-02`, `FR-11`, `FR-19`

| Field | Details |
| :--- | :--- |
| **Passenger** | Amaka Eze, a student passenger |
| **Destination** | Nile University of Nigeria, Abuja |
| **Travel Date** | 12 January 2027 |
| **Preferred Travel Time** | 07:30 WAT |
| **Transportation Option** | Private car ride (if supported by final scope) |

* **Scenario Description:** Amaka logs into the application and opens the ride-search function. She enters *Nile University of Nigeria, Abuja* as her destination and selects *12 January 2027* as her travel date. She enters *07:30 WAT* as her preferred travel time and selects the supported car transportation option. The system compares her search criteria against published ride offers, finds Chinedu's ride matching her destination and date, and displays the available ride details.
* **Expected Result:** Chinedu's ride appears in Amaka's search results because it matches the specified destination, date, and supported criteria (`FR-02`, `FR-11`, `FR-19`).

### Scenario 3: A Passenger Responds to a Ride Offer (`UC-03`)
* **Requirement Trace:** `FR-03`, `FR-06`, `FR-09`, `FR-22`

| Field | Details |
| :--- | :--- |
| **Passenger** | Amaka Eze, a student passenger |
| **Driver** | Chinedu Okafor, a student driver |
| **Selected Ride** | Chinedu's ride to Nile University of Nigeria, Abuja |
| **Departure Date** | 12 January 2027 |
| **Departure Time** | 07:30 WAT |

* **Scenario Description:** After finding Chinedu's ride, Amaka opens the ride details. Before confirming her request, she views the driver's profile picture, vehicle registration number, vehicle type, and vehicle colour. Amaka submits a response indicating that she wants to join the ride, and the system records her response and makes it available to Chinedu. Chinedu reviews the request and accepts it because a seat is available and the request satisfies the applicable eligibility rules. He proposes a transportation cost, which the system displays to Amaka. Amaka accepts the proposed cost, and the system records the cost agreement.
* **Expected Result:** Amaka's response is recorded, Chinedu can view it, the passenger request is accepted (updating available seats from 3 to 2), and the transportation cost is recorded as agreed (`FR-03`, `FR-06`, `FR-09`, `FR-22`).

---

## 9. Conceptual Data Model & Relationships — Stage 10

> **Data-Model Qualification:** The entity structures, attributes, and relationship cardinalities below are proposed modelling choices derived from `FR-01`–`FR-23` and `NFR-01`–`NFR-04`. Technical record identifiers (`*ID`) and unverified structural choices (such as whether a driver may register multiple vehicles) are explicitly flagged in **Section 11.1 (`Elements with No Requirement`)** rather than treated as approved requirements.

### 9.1 Entity Definitions

#### 1. User Entity
Stores information about people who use the application as drivers or passengers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `UserID` | Identifies each user record. | No explicit requirement; see Section 11.1. |
| `UserRole` | Identifies whether the user is acting as a driver or passenger. | `FR-01`, `FR-02`, `FR-03` |
| `AuthenticationStatus` | Indicates whether the user is authenticated. | `FR-01`, `FR-02`, `FR-03`, `FR-19`, `FR-22` |
| `UniversityAffiliation` | Stores the user's available university affiliation information. | `FR-12` |
| `ProfilePicture` | Stores the driver's profile picture. | `FR-09`, `FR-15` |

#### 2. Vehicle Entity
Stores vehicle details associated with a driver and ride.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `VehicleID` | Identifies each vehicle record. | No explicit requirement; see Section 11.1. |
| `DriverID` | Identifies the driver associated with the vehicle. | `FR-09` |
| `RegistrationNumber` | Stores the vehicle registration number. | `FR-07`, `FR-09`, `NFR-01` |
| `VehicleType` | Stores the type of vehicle. | `FR-08`, `FR-09`, `NFR-01` |
| `VehicleColour` | Stores the registered vehicle colour. | `FR-14`, `FR-09`, `NFR-01` |

#### 3. Ride Entity
Stores information about rides published by drivers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `RideID` | Identifies each ride offer. | No explicit requirement; see Section 11.1. |
| `DriverID` | Identifies the driver who publishes the ride. | `FR-01`, `FR-09` |
| `Destination` | Stores the intended ride destination. | `FR-01`, `FR-02` |
| `DepartureDate` | Stores the planned departure date. | `FR-01`, `FR-02`, `FR-11`, `FR-23` |
| `DepartureTime` | Stores the planned departure time. | `FR-01`, `FR-10`, `FR-11`, `FR-23` |
| `AvailableSeats` | Stores the number of passenger seats available. | `FR-01`, `FR-22` |
| `PricingCategory` | Indicates whether the ride is free or paid. | `FR-20` |
| `RideStatus` | Indicates whether the ride is available, active, or cancelled. | `FR-03`, `FR-17`, `FR-18` |

#### 4. Passenger Response Entity
Stores passenger responses to published ride offers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `ResponseID` | Identifies each passenger response. | No explicit requirement; see Section 11.1. |
| `RideID` | Identifies the ride being responded to. | `FR-03` |
| `PassengerID` | Identifies the passenger submitting the response. | `FR-03`, `FR-12` |
| `ResponseStatus` | Records the response or request status. | `FR-03`, `FR-22` |
| `CancellationStatus` | Records whether the passenger has cancelled an accepted ride arrangement. | `FR-17` |
| `ResponseDateTime` | Records when the response was submitted. | No explicit requirement; see Section 11.1. |

#### 5. Pickup Point Entity
Stores proposed and confirmed pickup information.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `PickupPointID` | Identifies each pickup-point record. | No explicit requirement; see Section 11.1. |
| `RideID` | Identifies the ride associated with the pickup point. | `FR-04` |
| `ProposedLocation` | Stores the location proposed by the driver or passenger. | `FR-04`, `FR-13` |
| `Landmark` | Stores a recognised landmark entered as the pickup location. | `FR-13` |
| `ConfirmationStatus` | Indicates whether the pickup point has been mutually confirmed. | `FR-04` |

#### 6. Shared Location Entity
Stores location information submitted by passengers for pickup coordination.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `LocationID` | Identifies each shared-location record. | No explicit requirement; see Section 11.1. |
| `PassengerID` | Identifies the passenger sharing the location. | `FR-05` |
| `RideID` | Identifies the associated ride. | `FR-05` |
| `LocationDetails` | Stores the passenger's submitted location information. | `FR-05` |
| `AuthorisedDriverID` | Identifies the driver authorised to view the shared location. | `FR-05`, `NFR-04` |

#### 7. Cost Agreement Entity
Stores proposed transportation costs and passenger agreement.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `CostAgreementID` | Identifies each cost-agreement record. | No explicit requirement; see Section 11.1. |
| `RideID` | Identifies the ride associated with the proposed cost. | `FR-06` |
| `DriverID` | Identifies the driver proposing the cost. | `FR-06` |
| `PassengerID` | Identifies the passenger responding to the proposed cost. | `FR-06` |
| `ProposedCost` | Stores the transportation cost proposed by the driver. | `FR-06` |
| `AgreementStatus` | Indicates whether the passenger accepted or rejected the proposed cost, or whether it remains unconfirmed. | `FR-06` |

#### 8. Driver Review Entity
Stores reviews associated with drivers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `ReviewID` | Identifies each review record. | No explicit requirement; see Section 11.1. |
| `DriverID` | Identifies the driver being reviewed. | `FR-16` |
| `ReviewContent` | Stores the submitted review. | `FR-16` |
| `ReviewAvailability` | Indicates whether reviews are available for display. | `FR-16`, `NFR-02` |

#### 9. Transportation Option Entity
Stores the transportation options supported by the application.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `TransportOptionID` | Identifies each transportation option. | No explicit requirement; see Section 11.1. |
| `TransportOptionName` | Stores the name of the selected transportation option. | `FR-19` |

#### 10. Fare Calculation Entity
Stores information used to calculate a distance-based proposed fare.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| `FareCalculationID` | Identifies each fare-calculation record. | No explicit requirement; see Section 11.1. |
| `RideID` | Identifies the ride associated with the calculation. | `FR-21` |
| `VehicleCurrentLocation` | Stores the vehicle's current location used in the calculation. | `FR-21` |
| `PassengerDestination` | Stores the passenger's specified destination. | `FR-21` |
| `RelevantDistance` | Stores the distance determined by the system. | `FR-21` |
| `CalculatedFare` | Stores the calculated proposed fare. | `FR-21` |
| `FareCalculationRule` | Identifies the approved rule applied to calculate the fare. | `FR-21` |

---

### 9.2 Entity Relationship Diagram (ERD) And Explanations

* One driver can publish many rides (`FR-01`).
* A user acting as a driver can be associated with a vehicle record (`FR-09`).
* One ride can receive many passenger responses (`FR-03`).
* One passenger can submit responses to different rides (`FR-03`).
* One ride can have proposed pickup-point records before a point is confirmed (`FR-04`).
* A passenger can share location information for an associated ride (`FR-05`).
* A ride can have cost-agreement records involving its driver and interested passengers (`FR-06`).
* A driver can have multiple submitted reviews (`FR-16`).
* A ride or search request can be associated with a transportation option (`FR-19`).
* A ride can have a distance-based fare calculation (`FR-21`).

> **Scope Note:** The cardinalities and table splits above are conceptual design proposals. The requirements establish the data and behaviour needed, not the final database schema or whether a driver may register multiple vehicles. These points must be validated during detailed system design.

```mermaid
erDiagram
    USER ||--o{ RIDE : publishes
    USER ||--o| VEHICLE : associated_with
    RIDE ||--o{ PASSENGER_RESPONSE : receives
    USER ||--o{ PASSENGER_RESPONSE : submits
    RIDE ||--o{ PICKUP_POINT : has
    RIDE ||--o{ SHARED_LOCATION : involves
    USER ||--o{ SHARED_LOCATION : shares
    RIDE ||--o{ COST_AGREEMENT : has
    USER ||--o{ COST_AGREEMENT : participates_in
    USER ||--o{ DRIVER_REVIEW : receives
    RIDE }o--o| TRANSPORT_OPTION : uses
    RIDE ||--o{ FARE_CALCULATION : has
```
---

## 10. User Stories with Given–When–Then Acceptance Criteria — Stage 10

### User Story 1: Posting an Available Ride
* **Requirement Trace:** `FR-01`, `FR-20`, `FR-22`, `FR-23`
* **Story:** As a student driver, I want to publish a ride with my destination, departure date, departure time, available seats, and pricing category so that interested passengers can find and respond to my ride.
* **Acceptance Criteria:**
  1. **Successful ride publication (`FR-01`):** **Given** the driver is authenticated, **When** the driver enters a valid destination, departure date, departure time, and available-seat count and submits the ride, **Then** the system shall publish the ride and display its details in the available-rides list.
  2. **Pricing category selection (`FR-20`):** **Given** the driver is creating a ride, **When** the driver selects either the free or paid pricing category, **Then** the system shall record and display the selected category in the ride details.
  3. **Missing mandatory information (`FR-01`):** **Given** the driver has not entered all mandatory ride information, **When** the driver attempts to publish the ride, **Then** the system shall reject the submission and identify the fields requiring correction.

### User Story 2: Searching for Available Rides
* **Requirement Trace:** `FR-02`, `FR-11`, `FR-19`
* **Story:** As a student passenger, I want to search for rides using my destination, travel date, preferred travel time, and supported transportation option so that I can identify rides that match my travel requirements.
* **Acceptance Criteria:**
  1. **Searching for rides (`FR-02`):** **Given** the passenger is authenticated, **When** the passenger enters a destination and travel date and submits a search, **Then** the system shall display published rides matching the specified criteria.
  2. **Using preferred travel time (`FR-11`):** **Given** the passenger enters or selects a travel time, **When** the passenger submits the search, **Then** the system shall use the specified travel time when identifying matching rides.
  3. **No matching rides (`FR-02`):** **Given** no published rides match the passenger's search criteria, **When** the search is completed, **Then** the system shall display a message indicating that no matching rides are available.
  4. **Unsupported transportation option (`FR-19`):** **Given** the passenger selects a transportation option, **When** the selected option is not supported by the application, **Then** the system shall notify the passenger and request another selection.

### User Story 3: Responding to a Ride Offer
* **Requirement Trace:** `FR-03`, `FR-06`, `FR-09`, `FR-22`
* **Story:** As a student passenger, I want to view the available ride and driver information, submit a request to join the ride, and agree on the transportation cost so that I can arrange my journey with the driver.
* **Acceptance Criteria:**
  1. **Responding to a ride offer (`FR-03`):** **Given** the passenger is authenticated and has selected an available ride, **When** the passenger submits a response to the ride offer, **Then** the system shall record the response and make it available to the driver.
  2. **Viewing driver and vehicle information (`FR-09`):** **Given** the passenger opens the ride details, **When** the ride information is retrieved, **Then** the system shall display the available driver profile picture, vehicle registration number, vehicle type, and vehicle colour before seat confirmation.
  3. **Accepting a passenger request (`FR-22`):** **Given** the driver has received a passenger request and has an available seat, **When** the driver accepts the request, **Then** the system shall update the passenger's request status and the available-seat count.
  4. **Agreeing on transportation costs (`FR-06`):** **Given** the driver has proposed a transportation cost, **When** the passenger accepts or rejects the proposed cost, **Then** the system shall record the cost agreement status and make it visible to both parties.

---

## 11. Unjustified Model Elements & New Questions Raised — Stage 10

### 11.1 Elements with No Requirement Behind Them

The following elements were introduced to make the Stage 10 use cases and conceptual data model workable, but they are not explicitly justified by `FR-01`–`FR-23` or `NFR-01`–`NFR-04`. For each item, the team must decide whether to add a supporting requirement or remove the element before finalizing the SRS.

| No. | Element Introduced | Where It Appears | Why No Requirement Currently Supports It | Team Decision (Add Req / Remove / Keep as Technical Design) |
| :- | :--- | :--- | :--- | :--- |
| 1 | `UserID` | User entity | The requirements do not explicitly specify a unique user identifier. | *To be decided (Technical identifier / Add Req)* |
| 2 | `VehicleID` | Vehicle entity | The requirements request vehicle information but do not specify a unique vehicle record identifier. | *To be decided* |
| 3 | `RideID` | Ride entity & related entities | The requirements imply rides must be distinguishable, but do not explicitly require a unique ride identifier. | *To be decided* |
| 4 | `ResponseID` | Passenger response entity | No requirement specifies a unique identifier for each response. | *To be decided* |
| 5 | `ResponseDateTime` | Passenger response entity | No requirement specifies storing the timestamp of when a passenger submits a response. | *To be decided* |
| 6 | `PickupPointID` | Pickup point entity | No requirement specifies a unique pickup-point identifier. | *To be decided* |
| 7 | `LocationID` | Shared location entity | No requirement specifies a unique shared-location identifier. | *To be decided* |
| 8 | `CostAgreementID` | Cost agreement entity | No requirement specifies a unique cost-agreement identifier. | *To be decided* |
| 9 | `ReviewID` | Driver review entity | No requirement specifies a unique review identifier. | *To be decided* |
| 10 | `TransportOptionID` | Transportation option entity | No requirement specifies a unique transportation-option identifier. | *To be decided* |
| 11 | `FareCalculationID` | Fare calculation entity | No requirement specifies a unique fare-calculation identifier. | *To be decided* |
| 12 | `RideStatus` | Ride entity | Requirements refer to available, active, and cancelled rides, but do not define a complete status model or permitted values. | *Add Req / Define status list* |
| 13 | `UserRole` | User entity | The system has driver and passenger actors, but no requirement explicitly specifies a stored role attribute or role-management function. | *To be decided* |
| 14 | `ConfirmationStatus` | Pickup point entity | `FR-04` requires confirmation of a pickup point, but does not state it must be stored as a separate database attribute. | *To be decided* |
| 15 | `ReviewAvailability` | Driver review entity | `FR-16` requires showing a message when no reviews exist, but does not specify a separate availability attribute. | *To be decided (Derive from empty query instead)* |
| 16 | `SearchRequest` entity | Search function | `FR-02` and `FR-11` require searching, but do not specify saving search history as stored records. | *Remove unless search history is requested* |
| 17 | `Notifications` entity | Response, cancellation & other use cases | `FR-03`, `FR-17`, and `FR-18` require notifying users, but do not specify a notification-history database. | *Remove or add Req* |
| 18 | Separate driver–vehicle association | User & Vehicle entities | `FR-09` refers to a vehicle associated with a driver, but does not define whether drivers can register multiple vehicles or how that link is maintained. | *Confirm with stakeholder* |

### 11.2 New Questions & Clarifications Raised by Modelling

| Issue | Relevant Requirement | Clarification Needed | Authority / Stakeholder to Confirm | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Passenger identification** | `FR-12` | Which identity and university-affiliation fields should the driver see? | Project sponsor / Product owner & `SH-02` | Pending |
| **Location sharing** | `FR-05`, `NFR-04` | Should passengers share GPS locations, manually entered locations, or both? | Project sponsor / Product owner & `SH-01`, `SH-02` | Pending |
| **Fare calculation** | `FR-21` | What distance source, fare rate, and calculation formula should the system use? | Project sponsor / Product owner & `SH-02` | Pending |
| **Transport options** | `FR-19` | Are bus, Bolt, bike, and keke all within the application scope, or only private cars? | Project sponsor / Product owner | Pending |
| **Passenger eligibility** | `FR-12`, `FR-22` | Who qualifies to join a ride (all campus members vs. known contacts), and how will eligibility be checked? | Project sponsor, `SH-01`, `SH-02` & university reps | Pending |
| **Ride status** | `FR-17`, `FR-18` | What exact statuses should a ride and a passenger request have? | Product owner & Specification Editor | Pending |
| **Driver & vehicle information** | `FR-07`–`FR-09` | Must all identification fields be present before a ride is published, or only before a passenger confirms a seat? | Project sponsor & `SH-01` | Pending |
| **Cost sharing** | `FR-06` | Does the system need to calculate equal cost-sharing between passengers (`SH-01 CR-11`), or only record a driver's proposed cost? | Project sponsor, `SH-01` & `SH-02` | Pending |

> **Important Requirement Gap:** `SH-01 CR-11` specifically mentioned dividing shared transport costs equally by the number of passengers. Because the current `FR-06` only covers a driver proposing a cost and a passenger accepting or rejecting it, automatic equal cost-sharing has **not** been assumed in the data model or user stories. Adding it requires a revised or new requirement confirmed by stakeholders.
