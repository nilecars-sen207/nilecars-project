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



