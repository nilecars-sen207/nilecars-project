# Numbered prompts & responses by order
## Prompt #01
* **Date & Time:** 2026-12-16, 08:56 AM
* **Stage & Role:** Stage 1, Projects & Requirements Manager
* **Group Member:** NDIOKWELU CHUKWUEBUKA
* **AI Tool Used:** Gemini
* **Status:**

**Prompt Issued:**
>
My group is working on the following: Nile University of Nigeria is a private university in Abuja whose students and staff commute daily along fixed routes between surrounding residential districts and the campus. Currently, commuters rely on informal word-of-mouth and messaging channels to coordinate shared rides, resulting in unconfirmed identities, buried messages, double bookings, high commercial transport expenses, and empty seats in private vehicles.
Help me frame this as a requirements problem rather than a software problem.

(a) State the business problem in two sentences, with no mention of software.

(b) List the business goals a system would serve here, and for each one state how the organisation would know it had been achieved.

(c) Draw the system boundary: what is inside the system, what is outside but interacts with it, and what is outside and irrelevant.

(d) List everything I have told you that is actually a solution decision rather than a need, and restate each as the need underneath it.

(e) List every question you would need answered before this framing could be trusted.

**AI Response:**
>

(a) Business Problem

Students and staff at Nile University of Nigeria who commute along fixed routes between residential districts and campus experience coordination failures—including unconfirmed identities, buried messages, and double bookings—when arranging shared rides informally. Consequently, commuters face high commercial transport costs while available seats in private vehicles go unused.

(b) Business Goals and Verification

* Reduce commuter transport expenditure: Lower the out-of-pocket daily transport costs paid by students and staff using shared rides. 

Verification: Compare average daily or monthly commute costs reported by participating students and staff against baseline commercial transport costs before the change is introduced.

* Increase vehicle seat occupancy: Make better use of available seats in private vehicles traveling along campus commute routes. 

Verification: Measure the average number of occupied seats per private commute trip along fixed routes compared to baseline seat occupancy.

* Improve ride coordination reliability and safety assurance: Reduce coordination errors (such as double bookings and missed or buried ride arrangements) and ensure commuter identities are confirmed prior to travel. 

Verification: Track the rate of scheduling conflicts/double bookings, unfulfilled ride arrangements, and trips taken without confirmed participant identity against current informal coordination baselines.

(c) System Boundary

Inside the system [ASSUMPTION: refers to the planned coordination mechanism/system to be defined in requirements, not yet specifying software]: 

* Matching and scheduling shared rides along fixed routes between residential districts and the Nile University of Nigeria campus.

* Recording and verifying commuter identities and seat allocations/bookings for those rides.

* Managing route and schedule visibility so ride details are not lost or double-booked.

Outside the system, but interacts with it: 

* Commuters (students and staff): Drivers offering seats and riders seeking shared rides along campus routes.

* Nile University of Nigeria administration / campus authorities: [ASSUMPTION: may govern campus access, commuter eligibility, safety/vetting rules, or institutional policies; confirmed or refuted by stakeholder/policy interviews with university leadership.]

* Existing external communication channels: [ASSUMPTION: external messaging tools previously used informally may still exist outside the boundary even if replaced or supplemented; confirmed or refuted by observing how commuters interact with external tools during or after rollout.]

Outside the system and irrelevant: 

* Commercial public transport operators' internal business operations and pricing models outside campus ride-sharing.

* Residential district municipal infrastructure, road maintenance, and traffic engineering.

* Academic curriculum, grading, and non-commute campus operations.

(d) Solution Decisions vs. Underlying Needs

Solution decision: Coordinating shared rides through "messaging channels" (and replacing informal word-of-mouth/messaging coordination). 

* Underlying need: Commuters need a reliable, structured way to discover available rides, communicate trip details without losing information, and confirm seat availability without double bookings.

Solution decision: Structuring rides around "fixed routes" between residential districts and campus. 

* Underlying need: Commuters need predictable, repeatable travel arrangements that match regular origin-destination patterns between home districts and campus.

Solution decision: Relying on "private vehicles" with empty seats. 

* Underlying need: Commuters need sufficient seating capacity along commute paths at lower cost than current commercial options.

(Note: "Unconfirmed identities," "buried messages," "double bookings," "high commercial transport expenses," and "empty seats in private vehicles" are problem symptoms/conditions rather than solution decisions.)

(e) Questions Needed Before Trusting This Framing

* Who are the exact stakeholder groups involved (e.g., undergraduates, postgraduates, faculty, administrative staff, security/transport office), and what are their respective priorities and constraints?

* What constitutes a "confirmed identity" in this context, and what business rules or institutional policies govern who may offer or take a shared ride?

* Which surrounding residential districts and fixed routes are in scope, and how do commute schedules vary across days, semesters, or arrival/departure times?

* What financial model or business rules apply to shared rides (e.g., free carpooling, cost-splitting, or payment caps), and are there legal or university rules affecting cost-sharing?

* What current baseline metrics exist (e.g., how many students/staff commute daily, average current commercial transport spend, current seat utilization, and frequency of double bookings or unconfirmed riders)?

* What constraints (such as budget, institutional policy, safety/liability rules, or operational ownership) bound what the university or group can put in place?

* What are the target quality attributes (such as reliability, availability during peak commute hours, security/privacy of commuter data, and ease of use) that matter most to stakeholders?

Items From General Knowledge [NOT FROM YOUR EVIDENCE]

* The framing of system boundary categories (inside the system, outside interacting, outside irrelevant) and the distinction between problem symptoms, solution decisions, and underlying needs come from general requirements engineering practice rather than your provided text.
---

## Prompt #02
* **Date & Time:** 2026-12-16, 11:04 AM
* **Stage & Role:** Stage 1, Projects & Requirements Manager
* **Group Member:** NDIOKWELU CHUKWUEBUKA
* **AI Tool Used:** Gemini
* **Status:**

**Prompt Issued:**
>
Your response contains three [ASSUMPTION] tags (and additional unverified claims about university authority and baseline metrics). Following Stage 1 rules, which three statements across your entire response are you least sure of, and why? Do not guess or fill the gaps—just identify the three weakest statements so we can verify them with our Nile University stakeholders.

**AI Response:**
>

Here are the three statements from my previous response that I am least sure of, along with why they are weak:

​1. Nile University of Nigeria administration / campus authorities as an external interacting actor [ASSUMPTION: whether campus authorities will govern eligibility, safety rules, or institutional policies for shared rides; confirmed or refuted by stakeholder interviews and institutional policy records with Nile University leadership].

​* Why it is weak: Your prompt mentions the university and its students and staff, but does not state whether university administration or campus authorities play any formal role or impose a constraint on ride coordination.

​2. Framing "fixed routes" and "private vehicles" solely as solution decisions rather than potential constraints or business rules [ASSUMPTION: whether fixed routes or private-vehicle participation are design choices or fixed constraints set by the domain or stakeholders; confirmed or refuted by stakeholder requirements and university or group scope definitions].

​* Why it is weak: Without stakeholder input, it is unclear whether a fixed route structure or private vehicle use is an chosen design decision, a business rule, or a constraint imposed from outside the system.

​3. Treating "improving ride coordination reliability and safety assurance" as a single combined business goal [ASSUMPTION: whether Nile University stakeholders treat coordination reliability and safety assurance as one shared business goal or separate goals with different priorities; confirmed or refuted by stakeholder goal prioritization and validation criteria].

​* Why it is weak: Your prompt lists unconfirmed identities, buried messages, and double bookings together, so grouping reliability and safety into one goal is an unverified interpretation of stakeholder intent rather than confirmed business goals.

​Items From General Knowledge [NOT FROM YOUR EVIDENCE]

* Distinguishing whether a statement reflects a design decision, a business rule or a constraint, and separating combined goals based on stakeholder priority, comes from general requirements engineering practice rather than your provided evidence
---

## Prompt #03
* **Date & Time:** 2026-12-16, 5:38PM
* **Stage & Role:** Stage 2, Elicitation Lead
* **Group Member:** Jedidiah Obi-Nwankwo
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
>
Here is my domain framing:
Nile University of Nigeria is a private university in Abuja whose students and staff commute daily along fixed routes between surrounding residential districts and the campus. Currently, commuters rely on informal word-of-mouth and messaging channels to coordinate shared rides, resulting in unconfirmed identities, buried messages, double bookings, high commercial transport expenses, and empty seats in private vehicles.

Business Goals:
1. Reduce commuter transport expenditure compared to baseline commercial transport costs.
  
2. Increase vehicle seat occupancy along campus commute routes.

3. Improve ride coordination reliability (reducing double bookings and buried arrangements) and ensure commuter identity confirmation prior to travel.
   
System Boundary:
Inside the system: Coordinating shared rides along fixed routes between surrounding Abuja residential districts and Nile University campus; verifying commuter identities within the service; managing route schedules, landmarks, costs, and seat reservations.

Outside the system, interacting: Student and staff drivers, student and staff riders, and any institutional rules/policies governing campus access or student/staff verification.

Outside the system and irrelevant: Commercial transport operators' internal pricing/operations, municipal road/traffic infrastructure, and non-commute academic/campus administration.
(a) Identify the stakeholders under each of these categories: users; customer or sponsor; operators and support; maintainers; regulators; domain experts; negative stakeholders (those whose interests the system damages); and those affected but unlikely to be consulted. 

(b) For each stakeholder state what they want from the system, what they fear about it, and one requirement they would supply that no other stakeholder would. 

(c) Place each on an influence–interest grid and give the engagement strategy for each quadrant. 

(d) Tell me which categories I am most likely to be unable to reach in four weeks, and what I should do about that rather than simply omitting them. Use role descriptions only. 

Do not invent names or job titles, and mark any role you are not certain exists in a Nigerian organisation of this kind with [ASSUMPTION].

**AI Response:**
 STAKEHOLDER IDENTIFICATION AND ANALYSIS

## 3.3.1 Identification of Stakeholders

Stakeholders are individuals or groups who interact with, influence, maintain, regulate or are affected by the proposed Nile Campus Carpool and Computer Web Application.

Based on the project's objectives and system boundary, stakeholders are classified into eight categories.

### 1. Users
- Student drivers: Students who offer available vehicle seats to other university commuters.
- Staff drivers: Academic and non-academic staff who offer available vehicle seats.
- Student riders: Students seeking affordable shared transportation to and from campus.
- Staff riders: Academic and non-academic staff seeking shared transportation.

### 2. Customer or Sponsor
- University management: Provides institutional approval and potential support.
- Student affairs administration: Represents student welfare interests.
- University ICT administration: Oversees technology-related policies and infrastructure.

### 3. Operators and Support
- System administrators [ASSUMPTION]: Manage user accounts and application activities.
- User support personnel [ASSUMPTION]: Assist users with registration, reservations and complaints.
- User verification personnel [ASSUMPTION]: Confirm users' university affiliation.
- Transportation coordination personnel [ASSUMPTION]: Handle reported transportation-related issues.

### 4. Maintainers
- Software developers: Develop, correct and improve the application.
- Database administrators [ASSUMPTION]: Maintain commuter, vehicle, route and reservation records.
- Technical infrastructure support personnel [ASSUMPTION]: Maintain hosting and network infrastructure.
- Information security personnel [ASSUMPTION]: Protect user information and application security.

### 5. Regulators
- Nigerian Data Protection Commission (NDPC): Oversees compliance with applicable data protection requirements.
- University policy and compliance function [ASSUMPTION]: Ensures compliance with institutional verification and access policies.
- Relevant transport regulatory authorities [ASSUMPTION]: Oversee applicable transportation and road safety requirements.

### 6. Domain Experts
- Transportation and mobility experts: Advise on commuting patterns, routes and vehicle occupancy.
- Software engineering experts: Advise on system design and requirements.
- Information security and data protection experts: Advise on privacy and identity verification.
- University administrative personnel: Provide knowledge of institutional procedures.
- Accessibility experts [ASSUMPTION]: Advise on inclusive application design.

### 7. Negative Stakeholders
- Independent commercial transport operators: May lose customers as carpooling becomes more popular.
- Informal transport service providers [ASSUMPTION]: May experience reduced demand.
- Individuals benefiting from existing informal ride-coordination arrangements: May lose some influence as coordination becomes centralised.

### 8. Those Affected but Unlikely to Be Consulted
- Individuals without reliable internet access: May experience difficulty accessing the application.
- Individuals with disabilities: May encounter accessibility barriers.
- Nearby residential community members: May be affected by increased pickup and drop-off activities.
- University security personnel: May experience changes in vehicle and commuter identification procedures.

---

## 3.3.2 Stakeholder Wants, Fears and Unique Requirements

### 1. Users

**Student drivers**
- Wants: To share available seats and reduce commuting expenses.
- Fears: Unverified passengers and last-minute cancellations.
- Unique requirement: Ability to specify available seats for each journey.

**Staff drivers**
- Wants: Reliable passengers and predictable commuting arrangements.
- Fears: Delays and disruptions to work schedules.
- Unique requirement: Ability to create recurring ride schedules.

**Student riders**
- Wants: Affordable rides, verified drivers and confirmed reservations.
- Fears: Double bookings and unreliable transportation arrangements.
- Unique requirement: Search for rides using residential districts, landmarks and departure times.

**Staff riders**
- Wants: Reliable transportation that accommodates working schedules.
- Fears: Unavailable seats and inconsistent departure times.
- Unique requirement: Filter available rides according to preferred commuting schedules.

### 2. Customer or Sponsor

**University management**
- Wants: Improved commuting coordination and better university community welfare.
- Fears: Poor adoption and reputational damage.
- Unique requirement: Access to reports showing ride participation and vehicle occupancy.

**Student affairs administration**
- Wants: Improved student commuting experiences.
- Fears: Student complaints and exclusion.
- Unique requirement: A mechanism for submitting transportation-related complaints.

**University ICT administration**
- Wants: A secure and technically reliable application.
- Fears: Security weaknesses and infrastructure incompatibility.
- Unique requirement: Controlled administrative access that complies with university ICT policies.

### 3. Operators and Support

**System administrators [ASSUMPTION]**
- Wants: Effective user and application management.
- Fears: Unauthorised access and inaccurate records.
- Unique requirement: An administrative dashboard for monitoring users and reservations.

**User support personnel [ASSUMPTION]**
- Wants: Tools for resolving user complaints.
- Fears: Inability to resolve reservation and verification problems.
- Unique requirement: A complaint tracking mechanism.

**User verification personnel [ASSUMPTION]**
- Wants: Reliable confirmation of university affiliation.
- Fears: Fake accounts and impersonation.
- Unique requirement: University identity verification before access to carpooling features.

**Transportation coordination personnel [ASSUMPTION]**
- Wants: Visibility into transportation-related complaints.
- Fears: Unresolved disputes between drivers and riders.
- Unique requirement: Ability to review reported ride-related incidents.

### 4. Maintainers

**Software developers**
- Wants: Clear requirements and maintainable software.
- Fears: Poor documentation and frequent requirement changes.
- Unique requirement: Documented software components and requirement traceability.

**Database administrators [ASSUMPTION]**
- Wants: Accurate and consistent records.
- Fears: Data loss and duplication.
- Unique requirement: Scheduled database backups and recovery.

**Technical infrastructure support personnel [ASSUMPTION]**
- Wants: Reliable application hosting.
- Fears: Server failures and service interruptions.
- Unique requirement: Infrastructure monitoring.

**Information security personnel [ASSUMPTION]**
- Wants: Protection of user accounts and personal information.
- Fears: Data breaches and unauthorised access.
- Unique requirement: Role-based access controls.

### 5. Regulators

**NDPC**
- Wants: Compliance with Nigerian data protection requirements.
- Fears: Unlawful processing and misuse of personal information.
- Unique requirement: Mechanisms for handling applicable data subject rights.

**University policy and compliance function [ASSUMPTION]**
- Wants: Compliance with institutional policies.
- Fears: Unauthorised access and policy violations.
- Unique requirement: Application of university-approved user eligibility criteria.

**Relevant transport regulatory authorities [ASSUMPTION]**
- Wants: Compliance with applicable transportation safety requirements.
- Fears: Unsafe transportation practices.
- Unique requirement: Communication of relevant transportation safety rules to drivers.

### 6. Domain Experts

**Transportation and mobility experts**
- Wants: Efficient routes and increased vehicle occupancy.
- Fears: Poor route matching.
- Unique requirement: Matching rides according to route and landmark compatibility.

**Software engineering experts**
- Wants: Proper software development practices.
- Fears: Poor system architecture and inadequate testing.
- Unique requirement: Traceability between requirements and implemented features.

**Information security and data protection experts**
- Wants: Responsible handling of personal information.
- Fears: Weak authentication and excessive data collection.
- Unique requirement: Data minimisation.

**University administrative personnel**
- Wants: Accurate representation of university procedures.
- Fears: Incorrect verification processes.
- Unique requirement: Use of institutionally recognised verification methods.

**Accessibility experts [ASSUMPTION]**
- Wants: An inclusive application.
- Fears: Digital exclusion.
- Unique requirement: Accessible navigation and readable interface elements.

### 7. Negative Stakeholders

**Independent commercial transport operators**
- Wants: Continued customer demand.
- Fears: Reduced income due to increased carpool adoption.
- Unique requirement: Carpooling should remain voluntary rather than compulsory.

**Informal transport service providers [ASSUMPTION]**
- Wants: Continued transportation opportunities.
- Fears: Reduced patronage.
- Unique requirement: Clear distinction between private cost-sharing and commercial transportation.

**Individuals benefiting from existing informal arrangements**
- Wants: Continued participation in existing commuting networks.
- Fears: Losing their existing influence.
- Unique requirement: Ability to transition existing commuting arrangements into organised ride listings.

### 8. Those Affected but Unlikely to Be Consulted

**Individuals without reliable internet**
- Wants: Continued access to transportation opportunities.
- Fears: Digital exclusion.
- Unique requirement: A low-bandwidth application.

**Individuals with disabilities**
- Wants: Equal access to transportation.
- Fears: Inaccessible interfaces and unsuitable rides.
- Unique requirement: Ability to communicate accessibility requirements when requesting rides.

**Nearby residential community members**
- Wants: Minimal disruption to their environment.
- Fears: Congestion and inappropriate parking.
- Unique requirement: Clearly identified pickup and drop-off landmarks.

**University security personnel**
- Wants: Better awareness of organised transportation arrangements.
- Fears: Unidentified individuals and vehicles.
- Unique requirement: Authorised verification of commuter university affiliation.

---

## 3.3.3 Influence–Interest Grid

The influence–interest grid classifies stakeholders according to their ability to influence the project and their level of interest in its success.

### Quadrant 1: High Influence, High Interest — Manage Closely

**Stakeholders:**
- University management.
- Student affairs administration.
- University ICT administration.
- Student and staff drivers.
- Student and staff riders.

**Engagement strategy:**
- Conduct interviews and questionnaires.
- Organise focus group discussions.
- Involve representatives in requirements validation.
- Obtain regular feedback on proposed functionality.

### Quadrant 2: High Influence, Low Interest — Keep Satisfied

**Stakeholders:**
- NDPC.
- University policy and compliance function [ASSUMPTION].
- Relevant transport regulatory authorities [ASSUMPTION].

**Engagement strategy:**
- Review applicable laws and regulations.
- Examine university verification policies.
- Seek clarification where necessary.
- Document relevant compliance requirements.

### Quadrant 3: Low Influence, High Interest — Keep Informed

**Stakeholders:**
- Individuals with disabilities.
- Individuals without reliable internet access.
- Nearby residential community members.
- University security personnel.
- Commercial transport operators.
- Informal transport service providers [ASSUMPTION].

**Engagement strategy:**
- Conduct targeted consultations where possible.
- Include accessibility and connectivity questions in questionnaires.
- Document potential negative impacts.
- Provide opportunities for feedback.

### Quadrant 4: Low Influence, Low Interest — Monitor

**Stakeholders:**
- University community members who do not regularly commute along the routes covered by the application.
- Individuals who neither offer nor require shared transportation.
- Community members whose activities are not significantly affected by the application.

**Engagement strategy:**
- Monitor changes in their interests.
- Provide general project information.
- Maintain an avenue for submitting feedback.
- Reassess their relevance if the project scope changes.

---

## 3.3.4 Stakeholders Likely to Be Difficult to Reach Within Four Weeks

Given the four-week duration and the absence of preliminary project evidence, some stakeholders may be difficult to contact directly.

However, their requirements should not simply be omitted.

### 1. Regulators

**Challenge:** External regulatory authorities may not be available for individual student project consultations.

**Recommended approach:**
- Review publicly available Nigerian data protection legislation and regulatory guidance.
- Examine applicable university policies.
- Document relevant compliance requirements.
- Mark unverified interpretations for further validation.

### 2. Negative Stakeholders

**Challenge:** Commercial transport operators may be unwilling to participate because carpooling could affect their income.

**Recommended approach:**
- Conduct voluntary consultations where possible.
- Document their potential economic concerns.
- Review existing transportation arrangements.
- Avoid assuming their actual reactions without evidence.

### 3. Indirectly Affected Stakeholders

**Challenge:** Individuals with disabilities, commuters with limited internet access and nearby residents may not be represented in ordinary student and staff questionnaires.

**Recommended approach:**
- Include accessibility and connectivity questions in questionnaires.
- Seek available representatives.
- Consider low-bandwidth and accessibility requirements during design.
- Document unverified requirements for future validation.

### 4. Operators and Support Personnel

**Challenge:** Dedicated carpool administrators and verification personnel may not currently exist.

**Recommended approach:**
- Identify the operational responsibilities the application will require.
- Consult existing university ICT personnel where appropriate.
- Document proposed operational processes.
- Mark unconfirmed roles as assumptions.

### 5. Domain Experts

**Challenge:** Specialists in transportation, cybersecurity and accessibility may be difficult to reach within the available period.

**Recommended approach:**
- Consult available lecturers with relevant expertise.
- Review academic and technical publications.
- Use established software engineering principles.
- Recommend further expert consultation before deployment.

### Summary of the Four-Week Engagement Priorities

The project team should prioritise stakeholders according to their accessibility and importance.

**Priority 1 – Direct consultation:**
- Student drivers and riders.
- Staff drivers and riders.
- Relevant university administrative representatives.
- Available university ICT personnel.

**Priority 2 – Targeted consultation:**
- University security personnel.
- Individuals with accessibility requirements.
- Transportation experts.
- Information security and data protection experts.

**Priority 3 – Secondary research and documented assumptions:**
- External regulatory authorities.
- Commercial transport operators.
- Informal transport providers.
- Nearby residential community members.
- Proposed operational and maintenance personnel.

### Conclusion

The stakeholder analysis demonstrates that successful requirements elicitation must consider more than the application's immediate users.

Although students and staff drivers and riders are the primary sources of functional requirements, university administrative functions, regulators, technical experts and indirectly affected individuals provide important requirements concerning verification, security, reliability and accessibility.

Given the four-week timeframe, direct consultations should prioritise commuters, while secondary research and documented assumptions should account for stakeholders who cannot be reached.

This ensures that the requirements specification remains comprehensive and suitable for further validation before implementation.

---

## Prompt #04
* **Date & Time:** 2026-12-16, 21:02pm
* **Stage & Role:** Stage 3, Domain & Documents Analyst
* **Group Member:** Godspower Ivan
* **AI Tool Used:** ChatGpt
* **Status:**

**Prompt Issued:**
>
Before I interview anyone I am going to read. Here are the documents I can actually obtain: list them, with one line each on what they are.

(a) For each document, tell me what it is RELIABLE evidence about and what it is UNRELIABLE evidence about.

(b) Give me a reading checklist for each one: the specific things to extract — obligations, decisions, structure, data items, business rules, exceptions.

(c) Name three categories of document I would expect to exist in an organisation of this kind and would be worth asking for.

(d) Tell me what documents in this domain typically misrepresent, so I know what to verify by watching rather than by reading.

Do not summarise or characterise the contents of any document you have not seen. You have seen none of these.

**AI Response:**
>1. DOCUMENT INVENTORY

The following documents were obtained and examined for the Nilecars project:

1

Student Identity Card

A university-issued identification document containing student identity and academic information.

2

Lecture Timetable

A document showing scheduled lectures, days, times, courses, sections and classroom locations for the 2026/2027 first semester.

3

Nile University Parking Policy (Section 27)

A policy document describing campus parking arrangements, vehicle registration, parking permits and parking violations.

2. RELIABLE AND UNRELIABLE EVIDENCE ANALYSIS

DOCUMENT 1: STUDENT IDENTITY CARD

A. Reliable evidence

* The university issues student identity cards.
* The card contains the student’s name and identification number.
* It displays the student’s photograph.
* It identifies the student’s faculty and department.
* It contains an expiry date.

Unreliable evidence

* Whether every student carries their identity card regularly.
* Whether security personnel check every student’s identity card.
* Whether the identity card is used for electronic verification.
* Whether possession of an identity card automatically grants access to all university facilities.

B. Reading checklist

* Obligations: Identify any stated obligations relating to possession or presentation of the card. No such obligation is established by the visible card.
* Decisions: Identify the identity information selected for display.
* Structure: University, faculty, department and student identification.
* Data items: Student name, identification number, photograph, faculty, department and expiry date.
* Business rules: The card displays an expiry date.
* Exceptions: Expired, damaged, lost or invalid identity cards require further investigation.

DOCUMENT 2: LECTURE TIMETABLE

A. Reliable evidence

* The timetable covers the 2026/2027 academic session.
* It is for the first semester.
* It identifies the Department of Software Engineering, 200 Level.
* It contains lecture days from Monday to Friday.
* It displays lecture times, course codes and classroom locations.
* It identifies different course sections and batches.

Unreliable evidence

* Whether all students attend every scheduled lecture.
* Whether lecturers always follow the published timetable.
* Whether lectures are cancelled or rescheduled.
* Whether every student has exactly the same timetable.
* Whether the timetable is updated immediately when changes occur.

B. Reading checklist

* Obligations: Identify any stated attendance or scheduling obligations. The timetable alone does not establish them.
* Decisions: Scheduled lecture periods, course allocations and classroom assignments.
* Structure: Academic session, semester, department, level, days and time periods.
* Data items: Course codes, course sections, batch, day, start time, end time and classroom.
* Business rules: Lectures are allocated to specified days, times and locations.
* Exceptions: Cancelled lectures, timetable clashes, rescheduled lectures and changes of classroom require verification.

DOCUMENT 3: NILE UNIVERSITY PARKING POLICY (SECTION 27)

A. Reliable evidence

* Vehicles must follow orderly traffic arrangements on campus and around residential halls.
* Motorcars, motorbikes and bicycles must be parked in designated areas.
* Parking is at the vehicle owner’s risk.
* Vehicles used on campus or in hostels must be registered with the Security Department.
* Valid parking permits must be displayed inside vehicles.
* Vehicles are subject to university parking and traffic regulations.
* Serious or repeated violations may result in towing or vehicle locking at the owner’s expense.

Unreliable evidence

* Whether all students currently comply with the parking policy.
* Whether security personnel inspect every parked vehicle.
* Whether all designated parking areas are consistently enforced.
* Whether every parking violation results in a penalty.
* Whether the stated penalties are applied consistently.

B. Reading checklist

* Obligations: Vehicle registration, display of valid parking permits and compliance with parking regulations.
* Decisions: Designated parking areas and the consequences of serious or repeated violations.
* Structure: Security Department, vehicle owners, campus parking areas and residential halls.
* Data items: Vehicle type, vehicle registration status, parking permit status, parking location and parking violation.
* Business rules: Vehicles must be registered, valid permits displayed and vehicles parked in designated areas.
* Exceptions: Serious or repeated violations may result in towing or vehicle locking at the owner’s expense.

3. THREE OTHER CATEGORIES OF DOCUMENTS THAT MAY EXIST IN THE ORGANISATION

The following are suggested document categories to investigate. They have not yet been obtained or examined.

1. Vehicle Registration Records: Records that may contain information about vehicles registered for use on university premises.
2. Security Incident Reports: Records that may document reported security incidents, vehicle-related complaints and parking violations.
3. Student Attendance Registers: Records that may contain student attendance information for scheduled lectures.

[NOT FROM YOUR EVIDENCE] These are suggested categories based on common organisational record-keeping practices. Their existence at Nile University has not been confirmed.

4. DOCUMENTS THAT MAY MISREPRESENT ACTUAL PRACTICE

Documents can describe official arrangements without necessarily reflecting what happens in everyday practice.

Document

What it may misrepresent

What to verify by observing

Student Identity Card

It may suggest that student identification is straightforward, but may not show how identity checks happen in practice.

Observe how students present their cards and how security personnel verify identities.

Lecture Timetable

It may show scheduled lecture times that differ from actual lecture activities.

Observe actual lecture commencement, cancellations, classroom changes and timetable adjustments.

Parking Policy

It may describe parking rules that are not consistently followed or enforced.

Observe where vehicles are parked, how permits are checked and how parking violations are handled.

5. INFORMATION REQUIRING FURTHER INVESTIGATION

The following questions must be directed to the appropriate university stakeholders:

1. How does the university verify that a student identity card is valid?
2. How are changes to lecture timetables communicated to students?
3. How does the Security Department register vehicles?
4. How are parking permits issued and verified?
5. Which areas are officially designated for student parking?
6. Are there designated locations for passenger pickup and drop-off?
7. Are students permitted to share vehicles when travelling to and from campus?

6. CONCLUSION

The three examined documents provide useful information about student identification, lecture scheduling and campus parking arrangements.

The Student Identity Card provides evidence of student identification information, the Lecture Timetable provides evidence of scheduled academic activities, and the Parking Policy provides evidence of official parking obligations and restrictions.

However, these documents do not independently establish how the procedures are carried out in everyday practice.

Further observation and stakeholder interviews are therefore necessary to verify actual practices, identify exceptions and understand how the existing arrangements relate to the Nilecars project.

---

## Prompt #05
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #06
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #07
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #08
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #09
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #10
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #11
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Reponse:**
>

---

## Prompt #12
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #13
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #14
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Reponse:**
>

---

## Prompt #15
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #16
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #17
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #18
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #19
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #20
* **Date & Time:**
* **Stage & Role:**
* **Group Member:**
* **AI Tool Used:**
* **StAatus:**

**Prompt Issued:**
>

**AI Response:**
>

---

