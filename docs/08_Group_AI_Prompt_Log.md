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
* **Date & Time:** 2026-12-17, 6:07PM
* **Stage & Role:** Stage 4, Elicitation Lead
* **Group Member:** Jedidiah Obi-Nwankwo
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
> My constraints: «3» weeks remaining, six group members, and my stakeholders can give me roughly «3» hours of their time in total. Here are my stakeholders: «# 3.3 STAKEHOLDER IDENTIFICATION AND ANALYSIS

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

This ensures that the requirements specification remains comprehensive and suitable for further validation before implementation.». (a) Produce an elicitation plan using the four families. For each technique you propose, state which stakeholder it is for, what it will reach that the others cannot, and its blind spot. (b) Order the techniques and justify the order against my time constraint. (c) Show me which family each stakeholder is NOT covered by, so I can see the holes in my plan as a whole. (d) Tell me what I should do instead of spending stakeholder time, wherever another source would serve. (e) State the entry and exit criteria for my elicitation.

**AI Response:**
> # REQUIREMENTS ELICITATION PLAN
## Nile Campus Carpool and Computer Web Application

### 1. INTRODUCTION

Requirements elicitation is the process of gathering information from stakeholders and other relevant sources to understand what a proposed system should do and the problems it should solve.

For the Nile Campus Carpool and Computer Web Application, the purpose of elicitation is to understand how students and staff currently arrange shared rides, the challenges they experience, and the features required to make carpooling more reliable, affordable, and organised.

The project is currently at the planning stage, with three weeks remaining and six group members. Stakeholders can contribute approximately three hours in total (180 minutes). Therefore, the elicitation process must be properly planned to make effective use of the available time.

### 2. ELICITATION TECHNIQUES

Four families of elicitation techniques will be used.

#### 2.1 Traditional Techniques

Traditional techniques involve collecting information directly from stakeholders through interviews and questionnaires.

Techniques to be used:
- Short individual interviews.
- Targeted questionnaires.

Stakeholders involved:
- Student drivers.
- Staff drivers.
- Student riders.
- Staff riders.
- University ICT administration.
- Student affairs administration.
- Commercial transport operators, where accessible.

What this technique can reveal:
- How drivers and riders currently arrange transportation.
- Problems experienced when searching for or offering rides.
- Expected booking and cancellation processes.
- Concerns about identity verification and personal information.
- Expectations regarding ride costs, routes, and schedules.

What this technique may miss:
- It may not reveal how people behave in actual commuting situations.
- Stakeholders may forget to mention certain problems.
- Some participants may provide answers they believe are expected rather than describing their actual experiences.

#### 2.2 Group Techniques

Group techniques involve bringing stakeholders together to discuss their experiences, expectations, and concerns.

Technique to be used:
- Focus group discussion.

Stakeholders involved:
- Student drivers.
- Student riders.
- Staff drivers and riders, where available.

What this technique can reveal:
- Differences between drivers' and riders' expectations.
- Areas where stakeholders disagree.
- Common problems experienced by commuters.
- Features that participants consider most important.
- Suggestions that may not emerge during individual interviews.

What this technique may miss:
- Some participants may dominate the discussion.
- Individuals may hesitate to express unpopular opinions.
- Group discussions may not reveal private concerns about safety, identity, or personal information.

#### 2.3 Observational Techniques

Observational techniques involve studying activities and processes as they happen in their normal environment.

Technique to be used:
- Direct observation of commuting and ride-coordination activities.

Stakeholders involved:
- Student drivers and riders.
- Staff drivers and riders.
- University security personnel, where accessible.

What this technique can reveal:
- Common commuting arrangements.
- Frequently used pickup and drop-off locations.
- How commuters identify suitable meeting points.
- Challenges associated with coordinating pickup times.
- Situations where available vehicle seats may go unused.

What this technique may miss:
- Observation cannot fully explain why people make certain decisions.
- It may not reveal personal concerns or expectations.
- Some activities may not occur during the observation period.

#### 2.4 Prototyping and Document Analysis

This family combines reviewing relevant documents with presenting simple system designs to stakeholders for feedback.

Techniques to be used:
- Review of relevant university policies and regulations.
- Review of applicable data protection guidance.
- Development of simple wireframes or screen prototypes.
- Prototype review with selected users and administrators.

Stakeholders involved:
- University management.
- University ICT administration.
- Student affairs administration.
- System administrators [ASSUMPTION].
- User support personnel [ASSUMPTION].
- User verification personnel [ASSUMPTION].
- Software developers.
- Database administrators [ASSUMPTION].
- Information security personnel [ASSUMPTION].
- Accessibility experts [ASSUMPTION].

What this technique can reveal:
- Institutional restrictions and requirements.
- Identity verification expectations.
- Data privacy and security requirements.
- Possible system navigation and usability problems.
- Whether proposed features meet users' expectations.
- Technical and operational requirements.

What this technique may miss:
- Documents may not reflect the actual experiences of commuters.
- A prototype may not reveal every requirement.
- Feedback from a small number of reviewers may not represent the entire university community.

### 3. ORDER OF ELICITATION ACTIVITIES

The elicitation activities will be arranged across the three available weeks.

#### WEEK ONE: DOCUMENT REVIEW AND INTERVIEWS

The first week will focus on understanding the project environment and gathering information directly from key stakeholders.

Activities:
1. Review relevant university policies and regulations.
2. Review applicable data protection and information security guidance.
3. Conduct short interviews with student drivers and riders.
4. Conduct short interviews with staff drivers and riders.
5. Interview representatives of university ICT administration and student affairs administration.

Reason for this order:

Document review will help the group understand existing rules before asking stakeholders questions. Individual interviews will then provide information about real commuting experiences and administrative expectations.

#### WEEK TWO: OBSERVATION AND GROUP DISCUSSION

Activities:
1. Observe commuting arrangements and common pickup locations.
2. Record how commuters coordinate rides.
3. Organise a focus group discussion involving selected drivers and riders.
4. Conduct short consultations with university security personnel, accessibility representatives, nearby community representatives, and a commercial transport operator where possible.

Reason for this order:

Observation will help identify problems that stakeholders may not mention during interviews. The focus group will allow participants to discuss these findings and compare their experiences.

#### WEEK THREE: PROTOTYPE DEVELOPMENT AND VALIDATION

Activities:
1. Develop simple wireframes showing the proposed application.
2. Present the wireframes to selected student and staff users.
3. Obtain feedback from university administrative representatives.
4. Identify missing features and usability problems.
5. Review and organise all collected requirements.
6. Prioritise the requirements and prepare them for documentation.

Reason for this order:

Prototypes will give stakeholders something concrete to evaluate. This will make it easier for them to identify missing features and suggest improvements before the requirements are finalised.

### 4. STAKEHOLDER TIME ALLOCATION

The available stakeholder time is approximately 180 minutes. The following allocation will be used:

1. Student driver interview: 10 minutes.
2. Student rider interview: 10 minutes.
3. Staff driver interview: 10 minutes.
4. Staff rider interview: 10 minutes.
5. University ICT administration interview: 15 minutes.
6. Student affairs administration interview: 15 minutes.
7. Focus group discussion involving four participants: 15 minutes each, giving 60 person-minutes.
8. University security personnel consultation: 10 minutes.
9. Accessibility representative consultation: 10 minutes.
10. Nearby community representative consultation: 10 minutes.
11. Commercial transport operator consultation: 10 minutes.

Total stakeholder time: 170 person-minutes.

The remaining 10 minutes will serve as contingency time in case an interview or consultation requires additional attention.

The group must count the time contributed by each focus group participant separately because the total represents stakeholder person-minutes, not just the duration of the meeting.

### 5. DIVISION OF WORK AMONG SIX GROUP MEMBERS

To complete the elicitation process within three weeks, responsibilities will be shared among the six group members.

Group Member 1:
- Coordinate access to student and staff commuters.
- Conduct interviews with student drivers and riders.
- Record responses.

Group Member 2:
- Coordinate interviews with university administrative representatives.
- Interview ICT administration and student affairs administration.
- Record administrative requirements.

Group Member 3:
- Organise and facilitate the focus group discussion.
- Ensure that all participants contribute.
- Document agreements and disagreements.

Group Member 4:
- Conduct commuting observations.
- Record common pickup locations and coordination challenges.
- Prepare observation notes.

Group Member 5:
- Review university policies and relevant regulations.
- Research applicable data protection and security requirements.
- Identify institutional and technical constraints.

Group Member 6:
- Develop simple application wireframes.
- Organise prototype feedback.
- Assist in consolidating the final requirements.

All six members will participate in reviewing and validating the final requirements.

### 6. STAKEHOLDER COVERAGE AND IDENTIFIED GAPS

The four elicitation families will not cover every stakeholder equally. Some stakeholders will require direct engagement, while others can be represented through documents and secondary research.

#### 6.1 Stakeholders Covered Through Traditional Techniques

- Student drivers.
- Staff drivers.
- Student riders.
- Staff riders.
- University ICT administration.
- Student affairs administration.
- Commercial transport operators, where accessible.

#### 6.2 Stakeholders Covered Through Group Techniques

- Student drivers.
- Student riders.
- Staff drivers and riders, where available.

#### 6.3 Stakeholders Covered Through Observational Techniques

- Student drivers and riders.
- Staff drivers and riders.
- University security personnel, where accessible.
- Nearby community members, where their commuting environment is relevant and observation is permitted.

#### 6.4 Stakeholders Covered Through Prototyping and Document Analysis

- University management.
- University ICT administration.
- Student affairs administration.
- System administrators [ASSUMPTION].
- User support personnel [ASSUMPTION].
- User verification personnel [ASSUMPTION].
- Transportation coordination personnel [ASSUMPTION].
- Software developers.
- Database administrators [ASSUMPTION].
- Technical infrastructure support personnel [ASSUMPTION].
- Information security personnel [ASSUMPTION].
- Nigerian Data Protection Commission (NDPC).
- University policy and compliance function [ASSUMPTION].
- Relevant transport regulatory authorities.
- Transportation and mobility experts.
- Software engineering experts.
- Information security and data protection experts.
- Accessibility experts [ASSUMPTION].

#### 6.5 Stakeholders With Limited or No Direct Coverage

Some stakeholders may be difficult to reach within the available three weeks.

These include:
- Informal transport service providers [ASSUMPTION].
- Individuals benefiting from existing informal ride-coordination arrangements.
- Individuals without reliable internet access.
- Individuals with disabilities, if an accessible representative cannot be reached.
- Nearby residential community members.
- Some university administrative and technical personnel.

Their absence will be recorded as an elicitation gap. Their needs should not automatically be assumed or treated as confirmed requirements.

### 7. ALTERNATIVE SOURCES OF INFORMATION

The group should avoid using limited stakeholder time to obtain information that can be obtained more efficiently from existing documents and reliable secondary sources.

The following alternatives will be used:

1. Nigerian Data Protection Commission: Review applicable data protection laws and guidance instead of requesting basic regulatory information directly from the commission.

2. University policies: Review available university identity verification and campus access policies instead of asking several stakeholders to explain the same procedures.

3. Technical documentation: Consult relevant technical documentation to identify possible database, backup, authentication, and system maintenance requirements.

4. Accessibility standards: Review recognised accessibility guidelines to identify basic accessibility requirements.

5. Existing commuting information: Use available route information and permitted observations to identify common commuting locations and landmarks.

6. Software engineering references: Consult established software engineering materials when identifying general requirements for reliability, maintainability, usability, and security.

7. Operational scenarios: Develop possible administrative workflows to identify system administration requirements before arranging additional interviews.

Information obtained from these sources will be recorded as secondary research and will not be presented as direct stakeholder confirmation.

### 8. ENTRY CRITERIA FOR REQUIREMENTS ELICITATION

The following conditions must be satisfied before the elicitation process begins:

1. The project objectives and scope must be clearly defined.
2. The main stakeholder categories must be identified.
3. The four elicitation families must be selected.
4. The available stakeholder time must be allocated.
5. Responsibilities must be assigned to all six group members.
6. Interview questions and questionnaires must be prepared.
7. Observation checklists must be developed.
8. Relevant documents and secondary sources must be identified.
9. Initial arrangements for contacting stakeholders must be made.

### 9. EXIT CRITERIA FOR REQUIREMENTS ELICITATION

The elicitation process will be considered complete when the following conditions have been achieved:

1. The needs of student and staff drivers and riders have been documented.
2. The project objectives have been translated into identifiable system requirements.
3. Requirements for identity verification have been identified.
4. Core system features have been established, including route management, schedules, pickup locations, ride costs, seat reservations, and booking confirmations.
5. Important non-functional requirements have been identified, including security, privacy, usability, reliability, and accessibility.
6. Relevant university policies and external regulatory requirements have been reviewed.
7. Conflicting stakeholder expectations have been documented.
8. Unavailable stakeholders and coverage gaps have been recorded.
9. Assumptions have been clearly labelled.
10. Every requirement has a traceable source, such as an interview, observation, document, or prototype review.
11. The requirements are sufficiently clear to proceed to analysis, prioritisation, validation, and Software Requirements Specification (SRS) documentation.

### 10. CONCLUSION

The proposed requirements elicitation plan combines traditional techniques, group techniques, observational techniques, and prototyping with document analysis to gather information from relevant stakeholders and sources.

By distributing the activities across three weeks and assigning responsibilities to six group members, the project team can make effective use of the limited stakeholder time.

The approach also recognises that not every stakeholder can be consulted directly. Where appropriate, reliable documents, regulations, technical references, and observations will be used as alternative sources of information.

The final outcome will be a structured set of requirements that reflects the needs of the university community while remaining within the defined scope of the Nile Campus Carpool and Computer Web Application.

---

## Prompt #06
* **Date & Time:** 2026-12-17, 8:03PM
* **Stage & Role:** Stage 5, Elicitation Lead
* **Group Member:** Jedidiah Obi-Nwankwo
* **AI Tool Used:** ChatGPT 
* **Status:**

**Prompt Issued:**
> I am interviewing «students, student drivers and staff drivers» for «10-15» minutes about «Nile Campus Carpool and Computer Web Application». Here is what I already learned from documents: «1. DOCUMENT INVENTORY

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

Further observation and stakeholder interviews are therefore necessary to verify actual practices, identify exceptions and understand how the existing arrangements relate to the Nilecars project.». (a) Write a semi-structured question set: themes first, questions under each theme. (b) Label every question by type: open, probing, contrast, exception-seeking, hypothetical, or closing. (c) For each question, state what it is designed to reach that a direct question would not. (d) Identify what ONLY this person can tell me, and place those questions before anything a document or another person could answer. (e) Now review your own question set and flag every question that is leading, compound, or a false dichotomy — then fix each one. (f) Give me my opening (who I am, why I am here, what I will do with what they say) and my closing question.


**AI Response:**
> # SEMI-STRUCTURED INTERVIEW GUIDE
## Nile Campus Carpool and Computer Web Application

**Interviewees:** Students, Student Drivers and Staff Drivers  
**Interview Duration:** 10–15 Minutes  
**Purpose:** To understand the transportation experiences, challenges, expectations and requirements of students and drivers who may use the proposed Nile Campus Carpool and Computer Web Application (Nilecars).

## 1. INTRODUCTION

Good day. My name is [Jedidiah Obi-Nwankwo], and I am a Software Engineering student at Nile University.

I am conducting this interview as part of a group project titled Nile Campus Carpool and Computer Web Application (Nilecars).

The purpose of this interview is to understand how students and staff currently travel to and from the university, how they arrange transportation, and the challenges they experience.

We also want to understand what features would make a carpooling platform useful, reliable and convenient for the university community.

The interview will take approximately 10–15 minutes. Your responses will be used strictly for academic project research and requirements gathering. I will take notes to ensure your contributions are accurately represented.

There are no right or wrong answers. We are interested in your honest experiences and opinions.

## 2. INTERVIEW THEMES AND QUESTIONS

### THEME 1: CURRENT TRANSPORTATION EXPERIENCE

**Purpose:** To understand how students and drivers currently travel to and from the university.

**Question 1:** Can you describe how you normally travel to and from Nile University?

Type: Open.

Purpose: To understand the interviewee's usual transportation arrangements without suggesting a particular mode of transportation.

**Question 2:** Can you walk me through how you arrange your transportation on a typical university day?

Type: Probing.

Purpose: To uncover the actual steps involved in arranging transportation, including planning, communication and payment.

**Question 3:** How does your transportation arrangement change on days when your normal plans cannot be followed?

Type: Exception-seeking.

Purpose: To identify alternative transportation arrangements and unexpected situations that may affect commuting.

**Question 4:** What difficulties, if any, do you experience when travelling to or from the university?

Type: Open.

Purpose: To identify transportation challenges such as cost, availability, delays, coordination and accessibility without assuming that the interviewee experiences problems.

### THEME 2: CURRENT CARPOOLING AND RIDE COORDINATION

**Purpose:** To understand whether students and staff currently share rides and how those arrangements are made.

**Question 5:** Have you ever shared a ride with another student or staff member when travelling to or from the university? Can you describe the experience?

Type: Open.

Purpose: To discover previous carpooling experiences and understand how shared rides currently operate.

**Question 6:** How do you normally find someone to share a ride with, or how do passengers find you if you offer rides?

Type: Probing.

Purpose: To identify the communication channels and methods currently used to connect drivers and passengers.

**Question 7:** What usually happens when a ride arrangement changes or someone cancels?

Type: Exception-seeking.

Purpose: To understand how cancellations, delays and unexpected changes are handled.

**Question 8:** How does arranging a shared ride compare with travelling alone or using commercial transportation?

Type: Contrast.

Purpose: To understand the perceived differences in cost, convenience, flexibility and reliability between transportation options.

### THEME 3: ROUTES, SCHEDULES AND PICKUP LOCATIONS

**Purpose:** To identify the routes, schedules and meeting points that should be considered when developing the application.

**Question 9:** Which areas or locations do you commonly travel from when coming to the university?

Type: Open.

Purpose: To identify common residential areas and possible commuting routes.

**Question 10:** How do you normally decide where and when to meet someone when arranging a shared ride?

Type: Probing.

Purpose: To understand how pickup locations and departure times are selected and communicated.

**Question 11:** What difficulties, if any, have you experienced when trying to agree on a pickup location or departure time?

Type: Exception-seeking.

Purpose: To uncover coordination problems such as unclear meeting points, schedule conflicts and communication delays.

**Question 12:** How would your transportation arrangements differ between days when you have early lectures and days when you have later lectures?

Type: Contrast.

Purpose: To understand how academic schedules influence transportation needs and ride availability.

### THEME 4: TRUST, SAFETY AND IDENTITY VERIFICATION

**Purpose:** To understand the concerns students and drivers may have when sharing rides with other members of the university community.

**Question 13:** What would you normally want to know about someone before agreeing to share a ride with them?

Type: Open.

Purpose: To identify the personal information and assurances that influence trust between drivers and passengers.

**Question 14:** How do you currently establish whether someone offering or requesting a ride is genuinely a member of the university community?

Type: Probing.

Purpose: To understand existing identity verification practices and identify gaps that the proposed application could address.

**Question 15:** Can you describe any circumstances that would make you uncomfortable accepting or offering a shared ride?

Type: Exception-seeking.

Purpose: To identify specific situations, risks and concerns that may prevent people from participating in carpooling.

**Question 16:** What would make you feel more confident about sharing a ride with another student or staff member?

Type: Open.

Purpose: To identify trust-building features such as verified profiles, university identification, vehicle details and confirmed bookings.

### THEME 5: EXPECTATIONS FOR THE PROPOSED APPLICATION

**Purpose:** To understand what students and drivers expect from the proposed Nilecars application.

**Question 17:** Imagine there is an application that allows students and staff to offer and request shared rides. How would you expect such an application to work?

Type: Hypothetical.

Purpose: To discover user expectations about the general operation of the system without presenting a predetermined design.

**Question 18:** What information would you expect to see before deciding to accept or request a ride?

Type: Open.

Purpose: To identify important information that should be displayed, such as driver details, vehicle information, route, departure time, available seats and estimated cost.

**Question 19:** How would you prefer to receive information when a driver changes a departure time or cancels a ride?

Type: Open.

Purpose: To identify notification and communication preferences.

**Question 20:** What problems do you think might arise when using an application to arrange shared rides?

Type: Open.

Purpose: To identify possible usability, technical, security and coordination challenges.

### THEME 6: COST, SEAT AVAILABILITY AND BOOKING

**Purpose:** To understand how users expect ride costs, available seats and reservations to be managed.

**Question 21:** How do you think the cost of a shared ride should be determined and communicated to passengers?

Type: Open.

Purpose: To identify expectations about cost calculation, cost transparency and payment arrangements.

**Question 22:** What information would a driver need to know before accepting a passenger's booking?

Type: Open.

Purpose: To identify the information required for drivers to make informed booking decisions.

**Question 23:** What would you expect to happen if more passengers request a ride than the driver has available seats?

Type: Hypothetical.

Purpose: To identify expectations about seat limits, booking restrictions and availability management.

**Question 24:** What would you expect to happen after a driver accepts your ride request?

Type: Hypothetical.

Purpose: To identify the expected booking confirmation process and the information users should receive.

## 3. QUESTIONS THAT ONLY STUDENTS AND DRIVERS CAN ANSWER

The following questions should receive priority because they concern personal experiences and expectations that cannot be fully established through documents or interviews with university administrators.

1. How do you normally travel to and from Nile University?
2. What difficulties do you experience when travelling to or from the university?
3. Have you previously shared a ride with another student or staff member?
4. How do you currently find someone to share a ride with?
5. What happens when a ride arrangement changes or someone cancels?
6. Which locations do you commonly travel from?
7. How do you decide where and when to meet someone?
8. What would you want to know about someone before agreeing to share a ride?
9. What would make you feel confident about sharing a ride?
10. What features would make the proposed application useful to you?

These questions are important because students and drivers directly experience the transportation and coordination problems that the proposed application intends to address.

University documents may establish official rules and schedules, but they cannot fully explain individual commuting experiences, preferences and expectations.

## 4. ADDITIONAL QUESTIONS FOR STUDENT DRIVERS

These questions should only be asked when interviewing someone who owns or regularly drives a vehicle and may offer rides through the application.

**Question 25:** What factors would influence your decision to offer available seats in your vehicle to other students or staff?

Type: Open.

Purpose: To understand the driver's motivations and concerns about participating in carpooling.

**Question 26:** How do you currently manage the available seats in your vehicle when travelling with passengers?

Type: Probing.

Purpose: To understand existing seat management practices and identify requirements for displaying available seats.

**Question 27:** What information would you need about a passenger before accepting their request?

Type: Open.

Purpose: To identify driver requirements for passenger information and verification.

**Question 28:** What would you expect the application to do if a passenger cancels after you have accepted their booking?

Type: Hypothetical.

Purpose: To identify cancellation management and notification requirements from the driver's perspective.

## 5. ADDITIONAL QUESTIONS FOR STUDENT RIDERS

These questions should only be asked when interviewing someone who may request rides through the application.

**Question 29:** What factors would influence your decision to request a ride from another student or staff member?

Type: Open.

Purpose: To understand the factors that influence a passenger's decision to use the carpool service.

**Question 30:** What information would you need before confirming a ride request?

Type: Open.

Purpose: To identify the information passengers require before making a booking decision.

**Question 31:** What would you do if your confirmed ride became unavailable shortly before the agreed departure time?

Type: Hypothetical.

Purpose: To understand passenger expectations for cancellation notifications and alternative arrangements.

**Question 32:** What have I not asked you about?

Type: Open

Purpose: To get additional knowledge and answers that we have not gotten before.
## 6. REVIEW OF QUESTIONS FOR POSSIBLE BIAS

Before conducting the interviews, the questions were reviewed to identify possible leading, compound and false-dichotomy questions.

### A. Leading Questions

A leading question suggests the answer the interviewer expects.

Original question:

"Would you agree that transportation costs are too high for students?"

Problem:

It assumes that transportation costs are too high and encourages the interviewee to agree.

Improved question:

"How would you describe the cost of your usual transportation to and from the university?"

### B. Compound Questions

A compound question asks two or more things at once.

Original question:

"How do you find someone to share a ride with, and how do you agree on the pickup location?"

Problem:

It asks about finding a person and selecting a pickup location in the same question.

Improved questions:

1. How do you find someone to share a ride with?
2. How do you agree on a pickup location?

### C. False-Dichotomy Questions

A false-dichotomy question presents only two possible answers when other possibilities may exist.

Original question:

"Would you prefer to receive booking notifications through email or SMS?"

Problem:

It assumes that only two notification methods are available.

Improved question:

"How would you prefer to receive booking notifications?"

### D. Final Question Review

The final interview questions are designed to minimise bias and confusion.

During the interview, the interviewer should:

1. Avoid suggesting that every student experiences transportation difficulties.
2. Avoid assuming that everyone has previously participated in carpooling.
3. Allow participants to explain their experiences in their own words.
4. Ask one main question at a time.
5. Use follow-up questions when clarification is necessary.
6. Avoid assuming that every student is willing to share a ride.

## 7. CLOSING QUESTION

**Question 32:** Is there anything about your transportation experiences or expectations for the proposed carpool application that you think we should understand but have not discussed?

Type: Closing.

Purpose: To uncover additional information, overlooked requirements and concerns that were not covered by the prepared questions.

## 8. CLOSING STATEMENT

Thank you for taking the time to speak with us and share your experiences.

Your responses will help us understand the transportation needs of the university community and identify the requirements that should be considered when developing the Nile Campus Carpool and Computer Web Application.

We appreciate your contribution to our academic project.

## 9. INTERVIEW TIME ALLOCATION

The interview will be organised as follows:

1. Introduction – 1 minute.
2. Current transportation experience – 2 minutes.
3. Carpooling and ride coordination – 2 minutes.
4. Routes, schedules and pickup locations – 2 minutes.
5. Trust, safety and identity verification – 2 minutes.
6. Proposed application features – 2 minutes.
7. Cost, seat availability and booking – 2 minutes.
8. Closing question – 1 minute.

Total estimated duration: 14 minutes.

The interviewer should select the questions most relevant to the interviewee. Questions 25–28 should be used for drivers, while Questions 29–31 should be used for riders.

Not every question needs to be asked during one interview. The questions should serve as a guide for a natural conversation.

## 10. INFORMATION TO RECORD AFTER THE INTERVIEW

Immediately after the interview, the group should document:

1. Stakeholder category: Student, student driver or staff driver.
2. Interview date and duration.
3. Current transportation arrangements.
4. Transportation challenges identified.
5. Existing carpooling experiences.
6. Common routes and pickup locations.
7. Trust and safety concerns.
8. Expected application features.
9. Cost and booking expectations.
10. Information requiring further investigation.
11. Requirements derived from the interview.

It is important to distinguish between what the interviewee currently experiences, what they expect from the proposed application and what they merely suggest.

## 11. CONCLUSION

The interviews with students and drivers are important because they provide direct information about the transportation needs and experiences of the university community.

The information gathered will help identify functional requirements such as ride creation, ride searching, seat availability, booking, cancellation, route selection and booking confirmation.

It will also help identify non-functional requirements relating to security, privacy, usability, reliability and accessibility.

The findings will be used to ensure that the Nile Campus Carpool and Computer Web Application addresses the actual needs of its intended users.



---

## Prompt #07
* **Date & Time:** 2026-12-23, 15:33
* **Stage & Role:** Stage 6, Domain & docment analyst
* **Group Member:** Godspower Ivan
* **AI Tool Used:** ChatGpt
* **Status:**

**Prompt Issued:**
>Here is the transcript of my interview with Student Rider (SH-01):

Transcript TR-01 – SH-01 (Student Rider)

Date & Time: 2026-12-18, 19:44 WAT

Platform: WhatsApp Voice Call

Interviewer: Godspower Ivan

Notetaker: Jedidiah Obi-Nwankwo

Permission Given: Yes

Linked Evidence: Call Screenshot

Interviewer: Can you describe how you normally travel to and from Nile University?

SH-01: I travel using the bus from my off-campus going and coming back, but I also use Bolt, bike or keke to come back as well.

Interviewer: What difficulties, if any, do you experience when travelling to or from the university?

SH-01: I experience traffics.

Interviewer: Tell me about any experience you have had sharing a ride with another student or staff member to and from the campus?

SH-01: I have to wait extra in the bus because every other persons closing time for their lectures is different.

Interviewer: How do you normally find someone to share a ride with?

SH-01: I go with my friends.

Interviewer: What usually happens when a ride arrangement changes or someone cancels?

SH-01: Personally, I find my own ride if something happens with the person I’m suppose to share with.

Interviewer: Which areas or landmarks do you commonly travel from when coming to the university?

SH-01: Nile Flyover.

Interviewer: How do you normally decide where to meet someone?

SH-01: We’ll meet up where the driver said we should after we’ve discussed how to split the bill.

Interviewer: And how do you decide when to leave?

SH-01: It depends.

Interviewer: How do you currently know who the other person is before agreeing to share a ride?

SH-01: Most of the time, it’s people in my department who are in the same off-campus as me.

Interviewer: What affects your confidence when deciding whether to share a ride with another student or staff member?

SH-01: It’s not everyone you enter the car with. They have to feel trustworthy and I have to feel safe.

Interviewer: How do you think the cost of a shared ride should be determined?

SH-01: If it’s two people you divide by 2, if it’s three people, divide by 3. Quite simple.

Interviewer: How should it be communicated before a trip?

SH-01: Anyhow both sides agree on.

Interviewer: What information do you need to see before confirming a seat request?

SH-01: The plate number, color and type of car, driver’s profile picture and reviews from other people on how good of a driver he is.

Interviewer: What have I not asked you about?

SH-01: No response.

⸻

Work ONLY from this transcript.

(a) Extract every candidate requirement. For each one, quote the exact words it came from.

(b) Mark each as explicitly stated, implied, or inferred by you.

(c) List every place the interviewee used compressed language — “usually”, “we just”, “obviously”, “normally”, “it depends” — and tell me what rule might be hiding behind each.

(d) List the contradictions, within this interview and against the document findings I gave you earlier.

(e) List what I failed to ask.

(f) List everything you could NOT establish from this transcript.

Any requirement you cannot quote a source for must be labelled [NOT FROM YOUR EVIDENCE] and placed in a separate list at the end.

**AI Response:**
>Interview Role: Student Rider (SH-01)

Transcript ID: TR-01 – SH-01 (Student Rider)

Date: 18 December 2026

Time: 19:44 WAT

Platform: WhatsApp Voice Call

Interviewer: Godspower Ivan

Notetaker: Jedidiah Obi-Nwankwo

Permission Given: Yes

Linked Evidence: Call Screenshot

⸻

(a) Extract Every Candidate Requirement

The following candidate requirements were identified from the interview conducted with SH-01. Each requirement is supported by an exact statement from the interviewee.

CR-01: Support different transportation options.

* Exact words: “I travel using the bus from my off-campus going and coming back, but I also use Bolt, bike or keke to come back as well.”
* Classification: Implied.
* Explanation: The interviewee uses different means of transportation, suggesting that different commuting preferences should be considered.

CR-02: Help users manage traffic-related travel difficulties.

* Exact words: “I experience traffics.”
* Classification: Inferred.
* Explanation: Traffic is one of the difficulties experienced by the interviewee. The system could consider ways of helping users coordinate their journeys.

CR-03: Allow users to coordinate departure times with other passengers.

* Exact words: “I have to wait extra in the bus because every other persons closing time for their lectures is different.”
* Classification: Implied.
* Explanation: Different lecture closing times affect passengers’ ability to travel together. The system should consider flexible departure arrangements.

CR-04: Allow students to find and share rides with friends or familiar people.

* Exact words: “I go with my friends.”
* Classification: Explicitly stated.
* Explanation: The interviewee normally finds people to share rides with through existing friendships.

CR-05: Provide a way to handle ride cancellations or unexpected changes.

* Exact words: “Personally, I find my own ride if something happens with the person I’m suppose to share with.”
* Classification: Implied.
* Explanation: Passengers may need alternative transportation arrangements when a planned ride becomes unavailable.

CR-06: Allow users to identify pickup locations using landmarks.

* Exact words: “Nile Flyover.”
* Classification: Explicitly stated.
* Explanation: The interviewee identifies Nile Flyover as a commonly used travel landmark.

CR-07: Allow passengers and drivers to agree on meeting points.

* Exact words: “We’ll meet up where the driver said we should after we’ve discussed how to split the bill.”
* Classification: Explicitly stated.
* Explanation: Passengers and drivers should be able to communicate and agree on suitable meeting points before a journey.

CR-08: Allow flexible departure arrangements.

* Exact words: “It depends.”
* Classification: Implied.
* Explanation: Departure times may depend on different circumstances, although the exact conditions were not established.

CR-09: Allow users to identify other passengers before sharing a ride.

* Exact words: “Most of the time, it’s people in my department who are in the same off-campus as me.”
* Classification: Implied.
* Explanation: The interviewee prefers sharing rides with familiar people from the same department and residential area.

CR-10: Provide information that helps users establish trust and safety before sharing rides.

* Exact words: “It’s not everyone you enter the car with. They have to feel trustworthy and I have to feel safe.”
* Classification: Explicitly stated.
* Explanation: Trust and personal safety are important considerations when choosing someone to share a ride with.

CR-11: Calculate shared transportation costs based on the number of passengers.

* Exact words: “If it’s two people you divide by 2, if it’s three people, divide by 3. Quite simple.”
* Classification: Explicitly stated.
* Explanation: The interviewee expects the total transportation cost to be divided equally among passengers.

CR-12: Allow passengers and drivers to agree on how transportation costs are communicated.

* Exact words: “Anyhow both sides agree on.”
* Classification: Explicitly stated.
* Explanation: The method of communicating transportation costs should be acceptable to both parties.

CR-13: Display the vehicle registration plate number before confirming a seat request.

* Exact words: “The plate number.”
* Classification: Explicitly stated.
* Explanation: Passengers want to see the vehicle’s registration plate number before accepting a ride.

CR-14: Display the vehicle colour before confirming a seat request.

* Exact words: “color.”
* Classification: Explicitly stated.
* Explanation: Passengers want to know the colour of the vehicle they will be travelling in.

CR-15: Display the vehicle type before confirming a seat request.

* Exact words: “type of car.”
* Classification: Explicitly stated.
* Explanation: Passengers want to know the type of vehicle being used for the journey.

CR-16: Display the driver’s profile picture before confirming a seat request.

* Exact words: “driver’s profile picture.”
* Classification: Explicitly stated.
* Explanation: Passengers want to see the driver’s photograph before agreeing to share a ride.

CR-17: Display reviews about the driver’s driving quality.

* Exact words: “reviews from other people on how good of a driver he is.”
* Classification: Explicitly stated.
* Explanation: Passengers want to read reviews from other users to assess the driver’s driving ability and reliability.

⸻

(b) Classification of Requirements

The candidate requirements are classified into three categories based on how they were expressed during the interview.

Explicitly Stated Requirements

These are requirements directly mentioned by the interviewee.

* CR-04: Finding and sharing rides with friends or familiar people.
* CR-06: Identifying pickup locations using landmarks.
* CR-07: Agreeing on meeting points.
* CR-10: Providing trust and safety information.
* CR-11: Dividing transportation costs among passengers.
* CR-12: Agreeing on how transportation costs are communicated.
* CR-13: Displaying vehicle registration plate numbers.
* CR-14: Displaying vehicle colours.
* CR-15: Displaying vehicle types.
* CR-16: Displaying driver’s profile pictures.
* CR-17: Displaying driver reviews.

Implied Requirements

These are requirements suggested by the interviewee’s experiences and responses.

* CR-01: Supporting different transportation options.
* CR-03: Coordinating departure times.
* CR-05: Handling ride cancellations and unexpected changes.
* CR-08: Supporting flexible departure arrangements.
* CR-09: Identifying familiar passengers before sharing rides.

Inferred Requirements

These are possible requirements interpreted from the interview but not directly requested.

* CR-02: Helping users manage traffic-related travel difficulties.

⸻

(c) Compressed Language and Hidden Rules

The interviewee used expressions that may contain additional meanings, expectations or rules that were not fully explained.

1. “Normally”
    * Context: “Can you describe how you normally travel to and from Nile University?”
    * Possible hidden rule: The interviewee has a regular commuting pattern but may sometimes use alternative transportation methods.
2. “If any”
    * Context: “What difficulties, if any, do you experience when travelling to or from the university?”
    * Possible hidden rule: The interviewee may experience different commuting difficulties depending on the situation.
3. “Extra”
    * Context: “I have to wait extra in the bus…”
    * Possible hidden rule: Passengers may experience additional waiting time when coordinating their departure with other students.
4. “Every other persons”
    * Context: “Every other persons closing time for their lectures is different.”
    * Possible hidden rule: Different lecture schedules can affect the availability of passengers and their departure times.
5. “Personally”
    * Context: “Personally, I find my own ride…”
    * Possible hidden rule: When a ride arrangement fails, the interviewee takes responsibility for finding alternative transportation.
6. “If something happens”
    * Context: “If something happens with the person I’m suppose to share with.”
    * Possible hidden rule: Unexpected situations, including cancellations or changes, can affect planned journeys.
7. “My own ride”
    * Context: “I find my own ride…”
    * Possible hidden rule: Passengers should be able to make alternative transportation arrangements when their original ride becomes unavailable.
8. “Most of the time”
    * Context: “Most of the time, it’s people in my department who are in the same off-campus as me.”
    * Possible hidden rule: The interviewee generally prefers sharing rides with people from the same department and residential area.
9. “It depends”
    * Context: “It depends.”
    * Possible hidden rule: Departure time may depend on lecture schedules, passenger availability, driver arrangements or other circumstances.
10. “Trustworthy”
    * Context: “They have to feel trustworthy…”
    * Possible hidden rule: Users need confidence in another person’s identity and behaviour before agreeing to share a ride.
11. “Safe”
    * Context: “I have to feel safe.”
    * Possible hidden rule: Personal safety must be considered before a passenger confirms a ride.
12. “Quite simple”
    * Context: “If it’s two people you divide by 2, if it’s three people, divide by 3. Quite simple.”
    * Possible hidden rule: The interviewee expects the total transportation cost to be shared equally among passengers.
13. “Anyhow both sides agree on”
    * Context: “Anyhow both sides agree on.”
    * Possible hidden rule: There should be flexibility in how drivers and passengers communicate and agree on transportation costs.
14. “Good of a driver”
    * Context: “Reviews from other people on how good of a driver he is.”
    * Possible hidden rule: Passengers want access to previous reviews or feedback to assess a driver’s reliability and driving ability.

These expressions should be investigated further during subsequent interviews because they may reveal additional system requirements and business rules.

⸻

(d) Contradictions

1. Contradictions Within the Interview

No direct contradictions were identified in the interview. However, some responses require further clarification.

* Transportation options: The interviewee mentioned using buses, Bolt, bikes and keke. However, the interview does not establish which transportation options should be supported by the Nilecars application.
* Familiar passengers: The interviewee normally shares rides with friends and people from the same department. However, it is unclear whether the interviewee would be comfortable sharing rides with unfamiliar but verified university members.
* Meeting arrangements: The interviewee allows the driver to suggest the meeting point after discussing the bill. However, the interview does not explain what happens if the passenger disagrees with the suggested meeting point.
* Departure time: The interviewee stated that departure time depends on certain circumstances but did not explain what those circumstances are.

2. Contradictions Against Earlier Document Findings

The following earlier project assumptions and constraints were compared with the interview findings.

A. Verified Nile University Members

Earlier finding: Only verified Nile University members are allowed to use the platform.

Interview finding: The interviewee prefers sharing rides with people from the same department and off-campus location.

Result: No contradiction. Both findings support the importance of identifying other users before sharing rides.

B. Internet Access

Earlier finding: Users must have internet access to use the platform.

Interview finding: The interviewee did not discuss internet access or connectivity.

Result: No contradiction. The interview does not provide evidence to confirm or reject this constraint.

C. Valid Vehicle Information

Earlier finding: Drivers must provide valid vehicle information.

Interview finding: The interviewee wants to see the vehicle plate number, colour and type before confirming a seat request.

Result: No contradiction. The interview supports the importance of displaying vehicle information to passengers.

D. Valid Driver’s Licence

Earlier finding: Drivers must possess valid driving licences.

Interview finding: The interviewee requested the driver’s profile picture and reviews about the driver’s driving ability but did not mention driving licences.

Result: No contradiction. The interview does not establish whether passengers want to see the driver’s licence.

E. Roadworthy Vehicles

Earlier finding: Drivers must use roadworthy vehicles.

Interview finding: The interviewee requested the vehicle plate number, colour and type.

Result: No contradiction. The interview does not establish whether passengers want information about vehicle roadworthiness.

F. Occupied Seats Cannot Be Reserved

Earlier finding: Occupied seats cannot be reserved.

Interview finding: The interviewee discussed the information needed before confirming a seat request.

Result: No direct contradiction. The interview does not explain the system’s seat reservation rules or whether a confirmed seat can be reserved by another passenger.

Overall Conclusion: No direct contradictions were established between the interview and the earlier findings. However, the interview provides additional information about passenger safety, driver reviews, vehicle identification, cost sharing and ride coordination.

⸻

(e) What I Failed to Ask

The following questions were not asked during the interview but could have provided additional information about the requirements of the Nilecars application.

1. How frequently do you need shared transportation to and from the university?
2. What specific destinations do you normally travel to from Nile Flyover?
3. How much are you normally willing to pay for a shared ride?
4. Should passengers be allowed to choose their preferred drivers?
5. Should passengers be able to cancel a confirmed ride?
6. What should happen when a driver cancels a ride?
7. Should passengers be able to track the driver’s location?
8. How should the system verify students’ identities?
9. What should happen if a passenger arrives late at the agreed meeting point?
10. Should passengers be able to report drivers or other passengers?
11. What information should be displayed on a user’s profile?
12. Should passengers be allowed to rate drivers after completing a trip?
13. How should payments be made?
14. Should passengers be able to reserve seats in advance?
15. What should happen during an emergency or unexpected situation?
16. Should passengers be able to see the number of available seats before requesting a ride?
17. Would you be comfortable sharing a ride with a student you have never met before, provided the person is verified?
18. Should the system allow passengers and drivers to communicate before confirming a ride?
19. How much waiting time would you consider acceptable when waiting for another passenger?
20. Should the system allow passengers to choose their preferred pickup and drop-off locations?

These questions would help clarify the interviewee’s expectations and identify additional functional and non-functional requirements.

⸻

(f) Everything I Could NOT Establish From This Transcript

The following information could not be established from the interview because the interviewee did not provide sufficient details.

1. The exact method of verifying students’ identities.
2. Whether users must register using their Nile University email addresses.
3. Whether drivers must upload their driving licences.
4. Whether vehicle roadworthiness must be verified.
5. Whether users must provide phone numbers during registration.
6. Whether the system should include live GPS tracking.
7. Whether payments should be made directly through the platform.
8. Whether passengers can reserve seats in advance.
9. Whether the system should automatically match passengers with drivers.
10. Whether users should receive notifications about ride changes or cancellations.
11. Whether the system should provide an emergency or SOS feature.
12. Whether users should be able to rate both drivers and passengers.
13. Whether users should be able to report inappropriate behaviour.
14. The exact geographical areas the platform should cover.
15. The maximum number of passengers allowed per vehicle.
16. The exact rules for cancelling rides and handling refunds.
17. The system’s performance, security and availability requirements.
18. Whether drivers should be able to reject passenger requests.
19. Whether passengers should be able to see other passengers’ profiles.
20. Whether the system should support advance trip scheduling.
21. Whether the system should calculate transportation costs automatically.
22. Whether the system should provide alternative drivers when a ride is cancelled.
23. Whether passengers should be able to select their preferred departure times.
24. Whether the system should support cash and electronic payment methods.
25. Whether users should be able to contact drivers through the application.

⸻

Additional List: Requirements Not Supported by the Evidence

The following are possible system requirements or features that cannot be directly established from SH-01’s interview. They should not be treated as confirmed requirements.

1. The system shall provide GPS tracking for drivers.
2. The system shall automatically verify students using their university email addresses.
3. The system shall provide an SOS emergency button.
4. The system shall support online payment.
5. The system shall automatically match passengers with available drivers.
6. The system shall send notifications when rides are cancelled.
7. The system shall allow passengers to rate other passengers.
8. The system shall provide automatic refunds for cancelled rides.
9. The system shall allow users to report suspicious activities.
10. The system shall provide real-time traffic updates.

These features may be investigated during subsequent interviews, but they cannot be presented as requirements confirmed by this interview.

⸻

Conclusion

The interview with SH-01 provided useful information about the transportation experiences, expectations and concerns of a Nile University student rider.

The major findings include the importance of finding familiar passengers, agreeing on meeting points, coordinating departure times, sharing transportation costs equally and ensuring personal safety.

The interviewee also emphasized the importance of seeing the vehicle’s registration plate number, colour, type, driver’s profile picture and reviews before confirming a seat request.

These findings will help guide the development of the Nilecars application by ensuring that the system considers the actual needs and expectations of student riders.

---

## Prompt #08
* **Date & Time:** 2026-12-23, 5:33 PM
* **Stage & Role:** Stage 6, Domain and Documents Analyst
* **Group Member:** Godspower Ivan
* **AI Tool Used:** ChatGPT

**Prompt Issued:**

Here is the transcript of my interview with student driver (SH-02):
Date & Time: 2026-12-19, 19:08 WAT

Platform: Phone Call

Interviewer: NDIOKWELU CHUKWUEBUKA

Note-Taker: NDIOKWELU CHUKWUEBUKA

Permission Given: Yes

Interviewer: Can you describe how you normally travel to and from Nile University?

SH_02: I drive my own car to and from campus almost every weekday. Depending on my lecture schedule, I usually leave home early in the morning and head back late in the afternoon or early evening once my last class is done.

​Interviewer: What difficulties, if any, do you experience when travelling to or from the university?

SH_02: Traffic congestion around major junctions is horrible and fuel costs have also gone up quite a bit, so driving these days is expensive.

​Interviewer: Tell me about any experience you have had sharing a ride with another student or staff member to or from campus.

SH_02: Most of the time, I go out with a few friends from campus to different places, its nice.

​Interviewer: How do passengers normally find you when you offer rides?

SH_02: I usually just send messages letting people know what time I’m leaving and where I'm going, and anyone interested replies.

​Interviewer: What usually happens when a ride arrangement changes or someone cancels?

SH_02: I'll just leave on my own.

​Interviewer: Which areas or landmarks do you commonly travel from when coming to the university?

SH_02: I usually drive in from Maitama straight down

​Interviewer: How do you normally decide where to meet someone? (Follow-up: And how do you decide when to leave?)

SH_02: They send texts of where they are and then I meet them. Whenever I'm bored.

​Interviewer: How do you currently know who the other person is before agreeing to share a ride?

SH_02: I only take people I already know from class, my friends or friends of my close friends.

​Interviewer: What affects your confidence when deciding whether to share a ride with another student or staff member?

SH_02: Nothing does, honestly.

​Interviewer: How do you think the cost of a shared ride should be determined? (Follow-up: How should it be communicated before a trip?)

SH_02: I usually give free rides because they're my friends but if I were to charge, it would be based on distance of the place from where my car currently is at that time. We would agree before I start driving.

​Interviewer: How do you manage available seats, and what do you need to know about a passenger before accepting them?

SH_02: I go with my friends or alone if no one asks. I don't accept those I don't have connections with.

​Interviewer: What have I not asked you about?

SH_02: I don't know, you're the one doing the interview, I think that's all.

Work ONLY from this transcript.

(a) Extract every candidate requirement. For each one, quote the exact words it came from.

(b) Mark each as explicitly stated, implied, or inferred by you.

(c) List every place the interviewee used compressed language — “usually”, “we just”, “obviously”, “normally”, “it depends” — and tell me what rule might be hiding behind each.

(d) List the contradictions, within this interview and against the document findings I gave you earlier.

(e) List what I failed to ask.

(f) List everything you could NOT establish from this transcript.

Any requirement you cannot quote a source for must be labelled [NOT FROM YOUR EVIDENCE] and placed in a separate list at the end.

**AI Response:**

# Stakeholder Interview Analysis: SH-02 (Student Driver)

## A) Extract Every Candidate Requirement

The following candidate requirements were identified from the interview conducted with SH-02 (student driver). Each requirement is supported by an exact statement from the interviewee.

### CR-01: Support weekday commuting schedules linked to lecture timetables.
* **Exact words:** “I drive my own car to and from campus almost every weekday. Depending on my lecture schedule, I usually leave home early in the morning and head back late in the afternoon or early evening once my last class is done.”
* **Classification:** Implied.
* **Explanation:** The driver’s travel times align with weekday lecture schedules, suggesting that the system should accommodate morning departures and afternoon/evening returns tied to class times.

### CR-02: Help users manage traffic-related travel difficulties and rising fuel costs.
* **Exact words:** “Traffic congestion around major junctions is horrible and fuel costs have also gone up quite a bit, so driving these days is expensive.”
* **Classification:** Inferred.
* **Explanation:** Traffic and fuel expenses are key pain points for the driver. The system could help mitigate costs through cost-sharing and consider ways of helping users plan around congestion.

### CR-03: Support ride-sharing with friends or familiar campus contacts.
* **Exact words:** “Most of the time, I go out with a few friends from campus to different places, its nice.”
* **Classification:** Explicitly stated.
* **Explanation:** The interviewee currently shares rides informally with campus friends.

### CR-04: Allow drivers to broadcast ride availability (departure time and destination) and receive passenger responses.
* **Exact words:** “I usually just send messages letting people know what time I’m leaving and where I'm going, and anyone interested replies.”
* **Classification:** Explicitly stated.
* **Explanation:** The interviewee uses an outbound messaging workflow to advertise trips and gauge passenger interest.

### CR-05: Allow drivers to proceed with their trip independently if a ride arrangement changes or a passenger cancels.
* **Exact words:** “I'll just leave on my own.”
* **Classification:** Implied.
* **Explanation:** When a ride arrangement falls through or someone cancels, the driver needs to be able to continue their journey without being blocked by the cancellation.

### CR-06: Support origin/route identification from Maitama toward the university.
* **Exact words:** “I usually drive in from Maitama straight down”
* **Classification:** Explicitly stated.
* **Explanation:** Maitama is identified as the driver’s common starting area for trips to Nile University.

### CR-07: Allow passengers to share their location so drivers can decide where to meet them.
* **Exact words:** “They send texts of where they are and then I meet them.”
* **Classification:** Explicitly stated.
* **Explanation:** The interviewee relies on passengers sending their current location details before deciding on a meeting point.

### CR-08: Allow flexible, driver-determined departure times.
* **Exact words:** “Whenever I'm bored.”
* **Classification:** Implied.
* **Explanation:** Outside of lecture-driven commutes, the driver departs on an ad-hoc basis depending on personal preference.

### CR-09: Restrict accepted passengers to known contacts, classmates, friends, or friends of close friends.
* **Exact words:** “I only take people I already know from class, my friends or friends of my close friends.”
* **Classification:** Explicitly stated.
* **Explanation:** The driver establishes passenger identity and eligibility solely through existing personal and academic social networks.

### CR-10: Allow drivers to optionally offer free rides or charge based on distance from the vehicle’s current location.
* **Exact words:** “I usually give free rides because they're my friends but if I were to charge, it would be based on distance of the place from where my car currently is at that time.”
* **Classification:** Explicitly stated.
* **Explanation:** The driver currently offers free rides to friends, but specifies a distance-based pricing rule (calculated from the car's current position) if a fare were charged.

### CR-11: Require cost agreement between driver and passenger before the trip begins.
* **Exact words:** “We would agree before I start driving.”
* **Classification:** Explicitly stated.
* **Explanation:** Any fare or cost arrangement must be mutually confirmed prior to departure.

### CR-12: Allow drivers to manage seat availability by accepting only connected passengers or travelling alone if no one requests a seat.
* **Exact words:** “I go with my friends or alone if no one asks. I don't accept those I don't have connections with.”
* **Classification:** Explicitly stated.
* **Explanation:** The driver needs control over who occupies available seats, with the ability to reject unconnected passengers and travel alone when there are no requests.

---

## (b) Classification of Requirements

The candidate requirements are classified into three categories based on how they were expressed during the interview.

### Explicitly Stated Requirements
*These are requirements directly mentioned by the interviewee.*

* **CR-03:** Supporting ride-sharing with friends or familiar campus contacts.
* **CR-04:** Broadcasting ride availability (departure time and destination) and receiving replies.
* **CR-06:** Identifying Maitama as a travel origin area.
* **CR-07:** Allowing passengers to send their location to arrange a meeting point.
* **CR-09:** Restricting passengers to classmates, friends, or friends of close friends.
* **CR-10:** Offering free rides or charging based on distance from the car's current location.
* **CR-11:** Agreeing on trip cost before driving begins.
* **CR-12:** Accepting only connected passengers or travelling alone if no one asks.

### Implied Requirements
*These are requirements suggested by the interviewee’s experiences and responses.*

* **CR-01:** Supporting weekday commuting schedules linked to lecture timetables.
* **CR-05:** Allowing drivers to leave independently when arrangements change or someone cancels.
* **CR-08:** Supporting flexible, driver-determined departure times.

### Inferred Requirements
*These are possible requirements interpreted from the interview but not directly requested.*

* **CR-02:** Helping users manage traffic-related travel difficulties and rising fuel costs.

---

## (c) Compressed Language and Hidden Rules

The interviewee used expressions that may contain additional meanings, expectations, or rules that were not fully explained.

1. **“Almost every weekday”**
   * **Context:** “I drive my own car to and from campus almost every weekday.”
   * **Possible hidden rule:** The driver follows a regular weekday routine, though exceptions exist (e.g., no lectures, off days, or alternative plans).

2. **“Depending on my lecture schedule”**
   * **Context:** “Depending on my lecture schedule, I usually leave home early in the morning and head back late in the afternoon or early evening once my last class is done.”
   * **Possible hidden rule:** Departure and return times change based on the specific day's timetable and final class end time.

3. **“Usually” (used 5 times)**
   * **Context:** “I usually leave home early in the morning...”, “I usually just send messages...”, “I usually drive in from Maitama straight down”, “I usually give free rides...”
   * **Possible hidden rule:** These reflect default habits rather than strict rules; exceptions occur depending on circumstances, destination, or who is riding.

4. **“Around major junctions”**
   * **Context:** “Traffic congestion around major junctions is horrible...”
   * **Possible hidden rule:** Specific bottlenecks affect commute timing and route reliability, though the exact junctions were not named.

5. **“Quite a bit”**
   * **Context:** “...and fuel costs have also gone up quite a bit, so driving these days is expensive.”
   * **Possible hidden rule:** Rising operating costs are a significant factor, even though the driver currently gives free rides to friends.

6. **“Most of the time”**
   * **Context:** “Most of the time, I go out with a few friends from campus to different places, its nice.”
   * **Possible hidden rule:** The driver’s ride-sharing experience is primarily social/casual rather than strictly commuting to/from home, and sometimes involves travelling alone or with non-campus friends.

7. **“Just”**
   * **Context:** “I usually just send messages...” / “I'll just leave on my own.”
   * **Possible hidden rule:** The driver prefers a low-effort, informal workflow without complex coordination or waiting penalties.

8. **“Anyone interested”**
   * **Context:** “...and anyone interested replies.”
   * **Possible hidden rule:** Only people within the broadcast message group can see and respond to the offer, implying an implicit pre-filtered audience.

9. **“Straight down”**
   * **Context:** “I usually drive in from Maitama straight down”
   * **Possible hidden rule:** The driver prefers a direct route without major detours, though it is unclear if minor pickups along the route are acceptable.

10. **“Whenever I'm bored”**
    * **Context:** “Whenever I'm bored.”
    * **Possible hidden rule:** For non-lecture outings, departure times are completely spontaneous and lack a fixed schedule.

11. **“Close friends”**
    * **Context:** “...my friends or friends of my close friends.”
    * **Possible hidden rule:** Trust extends to a second-degree social circle only if vouched for by a close friend, not casual acquaintances.

12. **“Nothing does, honestly”**
    * **Context:** “What affects your confidence when deciding whether to share a ride with another student or staff member?” -> “Nothing does, honestly.”
    * **Possible hidden rule:** The driver feels no hesitation because they already strictly filter out strangers—or they are indifferent as long as their connection rule is satisfied.

13. **“Connections”**
    * **Context:** “I don't accept those I don't have connections with.”
    * **Possible hidden rule:** Mutual acquaintances, shared classes, or personal relationships act as an informal verification mechanism.

*Note: These expressions should be investigated further during subsequent interviews because they may reveal additional system requirements and business rules.*

---

## (d) Contradictions

### 1. Contradictions Within the Interview

* **Confidence vs. Strict Passenger Filtering:** The driver stated “Nothing does, honestly” when asked what affects their confidence in sharing a ride. However, twice in the same interview they stated they strictly restrict passengers: “I only take people I already know from class, my friends or friends of my close friends” and “I don't accept those I don't have connections with.” This suggests confidence is actually heavily dependent on pre-existing personal connections, even if the driver did not frame it that way.
* **Commute-Driven vs. Ad-Hoc Departure Times:** Earlier, the driver stated departure depends on their lecture schedule (“early in the morning and head back late in the afternoon or early evening once my last class is done”). Later, when asked how they decide when to leave, they answered “Whenever I'm bored.” This creates ambiguity between scheduled weekday commutes and spontaneous leisure trips.
* **High Fuel Costs vs. Giving Free Rides:** The driver complained that “fuel costs have also gone up quite a bit, so driving these days is expensive,” yet later stated “I usually give free rides because they're my friends.”
* **Outbound Campus Trips vs. Campus Commuting:** When asked about sharing rides to or from campus, the driver answered about going “out with a few friends from campus to different places” rather than daily commuting to and from home.

### 2. Contradictions Against Earlier Document Findings

#### A. Student Identity Card (University-Issued Identification)
* **Earlier finding:** A university-issued identification document containing student identity and academic information.
* **Interview finding:** The driver verifies passengers informally through class familiarity, friendships, or friends of close friends, without mentioning student ID cards.
* **Result:** Partial contradiction / gap in practice. The driver relies on personal social networks rather than formal university-issued ID verification.

#### B. Lecture Timetable (2026/2027 First Semester)
* **Earlier finding:** A document showing scheduled lectures, days, times, courses, sections, and classroom locations for the 2026/2027 first semester.
* **Interview finding:** The driver stated their weekday commute depends on their lecture schedule, leaving early in the morning and returning after their last class.
* **Result:** No contradiction. This directly aligns with the Lecture Timetable document, though the driver's later comment (“Whenever I'm bored”) deviates from timetable-driven scheduling.

#### C. Nile University Parking Policy (Section 27)
* **Earlier finding:** A policy document describing campus parking arrangements, vehicle registration, parking permits, and parking violations.
* **Interview finding:** The driver owns and drives their car to campus almost every weekday, but did not mention campus parking arrangements, vehicle registration, parking permits, or violations.
* **Result:** No direct contradiction, but an important omission. The interview neither confirms nor contradicts whether the driver complies with Section 27 or experiences parking-related issues.

**Overall Conclusion:** Within the interview, there are notable tensions between claimed confidence and strict filtering, scheduled vs. ad-hoc departures, and complaining about fuel costs while giving free rides. Against earlier documents, the interview aligns with the Lecture Timetable but does not reflect formal ID verification or the Parking Policy.

---

## (e) What I Failed to Ask

The following questions were not asked during the interview but could have provided additional information about the requirements of the Nilecars application.

1. How many passenger seats are normally available in your car?
2. Which specific messaging platform(s) do you use to let people know you are leaving?
3. What specific “major junctions” cause the worst traffic congestion on your route from Maitama?
4. Do you hold a valid Nile University parking permit and have your vehicle registered as required by Section 27 of the Parking Policy?
5. Do you experience any difficulties finding parking on campus?
6. How do you distinguish between weekday campus commutes and going out with friends for leisure?
7. What do you mean by “Whenever I'm bored”—does that apply only to weekend/social outings or campus commutes too?
8. Would you be willing to give rides to students you do not know personally if their Nile University ID was verified by an app?
9. What specific information do you want to see about a passenger before accepting a request?
10. What should happen when you have to cancel a ride you already agreed to offer?
11. How long are you willing to wait at a meeting point if a passenger is late?
12. What specific route or landmarks do you pass between Maitama and Nile University?
13. How should distance from your car's current location be measured if you were to charge passengers?
14. Would you prefer to accept cash or electronic/in-app payments if you started charging?
15. How do you handle multiple replies when more people want a ride than you have available seats?
16. Should the system enforce a first-come, first-served rule, or should you manually choose who gets a seat?
17. Do you ever share rides with staff members, and would you be comfortable doing so?
18. How do you feel about using your lecture timetable directly to automatically suggest your recurring commute trips?
19. What should happen in the event of a breakdown, accident, or emergency during a shared ride?
20. Should you be able to block or report a passenger after a bad experience?

---

## (f) Everything I Could NOT Establish From This Transcript

The following information could not be established from the interview because the interviewee did not provide sufficient details.

1. The number of seats available in the driver’s car.
2. The specific car model, colour, or registration plate number.
3. Whether the driver holds a valid driver’s licence.
4. Whether the vehicle is roadworthy.
5. Whether the vehicle is registered with Nile University or has a valid parking permit under Section 27.
6. The exact morning departure time and afternoon/evening return times.
7. The specific major junctions where traffic congestion occurs.
8. Which messaging platform is currently used to advertise rides.
9. How the driver handles competing requests when seats are limited.
10. Whether the driver is willing to take detours off the direct Maitama–Nile University route.
11. Whether the driver would ever accept verified strangers if the platform verified Student Identity Cards.
12. What constitutes a valid “connection” (e.g., how many degrees of separation are acceptable).
13. The exact pricing formula or rate per kilometre for distance-based charges.
14. Whether the cost is split among multiple passengers or charged per individual.
15. The preferred payment method (cash, bank transfer, or in-app).
16. Whether passengers can reserve seats in advance.
17. Whether the driver wants in-app messaging or live GPS location sharing instead of texting.
18. How long the driver is willing to wait for a passenger at a meeting point.
19. What happens if the driver (not the passenger) cancels the ride.
20. Whether the driver wants to see passenger ratings or reviews before accepting.
21. Whether the driver wants to share rides with university staff members.
22. Whether campus parking availability or parking violations affect the driver.
23. Any emergency, safety, or SOS expectations.
24. Any non-functional requirements (performance, security, privacy, availability).

---

## Additional List: Requirements Not Supported by the Evidence

The following are possible system requirements or features that cannot be directly established from SH-02’s interview. They should not be treated as confirmed requirements.

1. [NOT FROM YOUR EVIDENCE] The system shall automatically verify students using their Nile University Student Identity Card.
2. [NOT FROM YOUR EVIDENCE] The system shall automatically import the driver’s Lecture Timetable to generate recurring rides.
3. [NOT FROM YOUR EVIDENCE] The system shall verify the driver’s campus parking permit against Section 27 of the Parking Policy.
4. [NOT FROM YOUR EVIDENCE] The system shall display live GPS tracking of the driver’s car.
5. [NOT FROM YOUR EVIDENCE] The system shall automatically calculate distance-based fares using a built-in map API.
6. [NOT FROM YOUR EVIDENCE] The system shall process online/in-app payments from passengers to drivers.
7. [NOT FROM YOUR EVIDENCE] The system shall send push notifications when a passenger cancels a seat.
8. [NOT FROM YOUR EVIDENCE] The system shall assign available seats on a first-come, first-served basis.
9. [NOT FROM YOUR EVIDENCE] The system shall allow drivers to rate and review passengers after a trip.
10. [NOT FROM YOUR EVIDENCE] The system shall provide real-time traffic rerouting around major junctions.
11. [NOT FROM YOUR EVIDENCE] The system shall provide an SOS emergency button.

*Note: These features may be investigated during subsequent interviews, but they cannot be presented as requirements confirmed by this interview.*

---

## Conclusion

The interview with SH-02 provided useful insights into the commuting habits, informal ride-sharing workflow, and passenger-filtering preferences of a Nile University student driver.

The major findings include the driver’s weekday commute from Maitama tied to lecture schedules
---

## Prompt #09
* **Date & Time:** 2026-12-24, 1:36 PM
* **Stage & Role:** Stage 8, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
>Here is my complete set of candidate requirements from all sources: 

The following candidate requirements were identified from the interview conducted with SH-01. Each requirement is supported by an exact statement from the interviewee.

**CR-01:** Support different transportation options.
  * Exact words: “I travel using the bus from my off-campus going and coming back, but I also use Bolt, bike or keke to come back as well.”
  * Classification: Implied.
  * Explanation: The interviewee uses different means of transportation, suggesting that different commuting preferences should be considered.

**CR-02:** Help users manage traffic-related travel difficulties.
  * Exact words: “I experience traffics.”
  * Classification: Inferred.
  * Explanation: Traffic is one of the difficulties experienced by the interviewee. The system could consider ways of helping users coordinate their
    journeys.

**CR-03:** Allow users to coordinate departure times with other passengers.
  * Exact words: “I have to wait extra in the bus because every other persons closing time for their lectures is different.”
  * Classification: Implied.
  * Explanation: Different lecture closing times affect passengers’ ability to travel together. The system should consider flexible departure
    arrangements.

**CR-04:** Allow students to find and share rides with friends or familiar people.
  * Exact words: “I go with my friends.”
  * Classification: Explicitly stated.
  * Explanation: The interviewee normally finds people to share rides with through existing friendships.

**CR-05:** Provide a way to handle ride cancellations or unexpected changes.
  * Exact words: “Personally, I find my own ride if something happens with the person I’m suppose to share with.”
  * Classification: Implied.
  * Explanation: Passengers may need alternative transportation arrangements when a planned ride becomes unavailable.

**CR-06:** Allow users to identify pickup locations using landmarks.
  * Exact words: “Nile Flyover.”
  * Classification: Explicitly stated.
  * Explanation: The interviewee identifies Nile Flyover as a commonly used travel landmark.

**CR-07:** Allow passengers and drivers to agree on meeting points.
  * Exact words: “We’ll meet up where the driver said we should after we’ve discussed how to split the bill.”
  * Classification: Explicitly stated.
  * Explanation: Passengers and drivers should be able to communicate and agree on suitable meeting points before a journey.

**CR-08:** Allow flexible departure arrangements.
  * Exact words: “It depends.”
  * Classification: Implied.
  * Explanation: Departure times may depend on different circumstances, although the exact conditions were not established.

**CR-09:** Allow users to identify other passengers before sharing a ride.
  * Exact words: “Most of the time, it’s people in my department who are in the same off-campus as me.”
  * Classification: Implied.
  * Explanation: The interviewee prefers sharing rides with familiar people from the same department and residential area.

**CR-10:** Provide information that helps users establish trust and safety before sharing rides.
  * Exact words: “It’s not everyone you enter the car with. They have to feel trustworthy and I have to feel safe.”
  * Classification: Explicitly stated.
  * Explanation: Trust and personal safety are important considerations when choosing someone to share a ride with.

**CR-11:** Calculate shared transportation costs based on the number of passengers.
  * Exact words: “If it’s two people you divide by 2, if it’s three people, divide by 3. Quite simple.”
  * Classification: Explicitly stated.
  * Explanation: The interviewee expects the total transportation cost to be divided equally among passengers.

**CR-12:** Allow passengers and drivers to agree on how transportation costs are communicated.
  * Exact words: “Anyhow both sides agree on.”
  * Classification: Explicitly stated.
  * Explanation: The method of communicating transportation costs should be acceptable to both parties.

**CR-13:** Display the vehicle registration plate number before confirming a seat request.
  * Exact words: “The plate number.”
  * Classification: Explicitly stated.
  * Explanation: Passengers want to see the vehicle’s registration plate number before accepting a ride.

**CR-14:** Display the vehicle colour before confirming a seat request.
  * Exact words: “color.”
  * Classification: Explicitly stated.
  * Explanation: Passengers want to know the colour of the vehicle they will be travelling in.

**CR-15:** Display the vehicle type before confirming a seat request.
  * Exact words: “type of car.”
  * Classification: Explicitly stated.
  * Explanation: Passengers want to know the type of vehicle being used for the journey.

**CR-16:** Display the driver’s profile picture before confirming a seat request.
  * Exact words: “driver’s profile picture.”
  * Classification: Explicitly stated.
  * Explanation: Passengers want to see the driver’s photograph before agreeing to share a ride.

**CR-17:** Display reviews about the driver’s driving quality.
  * Exact words: “reviews from other people on how good of a driver he is.”
  * Classification: Explicitly stated.
  * Explanation: Passengers want to read reviews from other users to assess the driver’s driving ability and reliability.


**(a) Classify each as:** functional requirement, quality (non-functional)requirement, constraint, business rule, design decision, or not a
requirement at all. State the rule that decides each classification.

(b) Find every conflict. For each, say whether it is a conflict of fact, of priority, or of values, and state who must resolve it — I cannot resolve a conflict of values myself.

(c) Find every duplicate, and every statement that is really two requirements.

(d) Prioritise with MoSCoW, then tell me which of those prioritisation decisions are not mine to make.

(e) List every requirement with no identifiable stakeholder behind it.


**AI Response:**
>|Your candidate requirements contain useful stakeholder evidence, but several are not yet valid requirements, and some need clarification before they can be approved. The important distinction is between what the interviewee experienced, what the interviewee actually needs, and what the proposed system should do.

I would assess them as follows.

**(a) Classification of each candidate requirement**

The following rules determine the classification:

| Classification | Decision rule |
|----------------|---------------|
| Functional requirement (FR) | Describes a service, action or behaviour the system must provide. |
| Quality / non-functional requirement (NFR) | Describes how well the system must perform or a quality it must possess, such as safety, usability or reliability. |
| Constraint | Restricts the solution through an external condition, standard, law, technology or organisational limitation. |
| Business rule | Defines a policy, calculation or condition governing the business process. |
| Design decision | Specifies how the system will be implemented or the particular solution chosen. |
| Not a requirement |	Describes an experience, observation, assumption or vague statement without establishing a verifiable system need. |

**Individual classifications**

| ID |	Classification	| Reason |
|----|------------------|--------|
| CR-01	| Functional requirement	| Supporting different transportation options describes a system capability. |
| CR-02	| Not a requirement (as written) | Experiencing traffic describes a problem, not a specific system behaviour. |
| CR-03	| Functional requirement	| Coordinating departure times describes something the system should enable. |
| CR-04	| Functional requirement	| Finding and sharing rides with friends requires system functionality. |
| CR-05	| Functional requirement	| Providing alternative ride arrangements is a system capability. |
| CR-06	| Not a requirement (as written)	| Naming Nile Flyover identifies a landmark but does not establish a system need. |
| CR-07	| Functional requirement	| Agreeing on meeting points describes a system-supported interaction. |
| CR-08	| Not a requirement	| """It depends"" is too vague to establish a system requirement." |
| CR-09	| Functional requirement	| Identifying passengers by department and residential area requires matching functionality. |
| CR-10	| Quality requirement (NFR), with an associated FR	| Trust and safety are quality concerns, although displaying trust information is a functional capability. |
| CR-11	| Business rule |	Equal division of transportation costs establishes a calculation rule. |
| CR-12	| Not a requirement (as written)	| The statement does not clearly establish what the system must do. |
| CR-13	| Functional requirement |	Displaying vehicle registration details is a system capability. |
| CR-14	| Functional requirement |	Displaying vehicle colour is a system capability. |
| CR-15	| Functional requirement |	Displaying vehicle type is a system capability. |
| CR-16	| Functional requirement |	Displaying a driver's profile photograph is a system capability. |
| CR-17	| Functional requirement |	Displaying driver reviews is a system capability. |

**Important observations:**
 * CR-10 should eventually be decomposed into a functional requirement for displaying trust information and measurable safety/security requirements.
 * CR-11 contains a business rule: the total fare is divided equally among passengers. The system functionality that implements the rule would be a separate functional requirement.
 * CR-02, CR-06, CR-08 and CR-12 require further stakeholder clarification rather than being accepted as approved requirements.

There are no clearly evidenced constraints or specific implementation design decisions in this set.

**(b) Conflicts**
A conflict occurs when two or more requirements cannot be satisfied together, or when stakeholders disagree about what the system should achieve.

There are three relevant types:
 * Conflict of fact: Stakeholders disagree about factual information or what is actually happening.
 * Conflict of priority: Stakeholders disagree about which requirements should receive greater importance or resources.
 * Conflict of values: Stakeholders have incompatible beliefs, interests, preferences or expectations.

**Identified potential conflicts**

| Requirements | Possible conflict |	Type |	Who should resolve it? |
|--------------|-------------------|-------|-------------------------|
| CR-03 and CR-08 |	Both concern departure arrangements, but the exact conditions affecting departure times are unclear. |	No established conflict; clarification needed. | SH-01 and the requirements analyst. |
| CR-04 and CR-10 |	Sharing with friends may differ from accepting only people considered trustworthy and safe. |	Potential conflict of values, not established. |	SH-01 and other affected passengers. |
| CR-09 and CR-10 |	Matching by department and residential area may not guarantee that passengers consider one another trustworthy. |	Potential conflict of values, not established. |	Passengers and the product owner. |
| CR-11 and CR-12 |	Equal cost splitting might differ from another arrangement mutually accepted by passengers and drivers. |	Potential conflict of values, if CR-12 refers to cost-sharing arrangements. |	Passengers, drivers and the product owner. |

**Are there confirmed conflicts?**

No. The interview evidence does not establish an actual disagreement between stakeholders.

It would be incorrect to report these potential tensions as confirmed conflicts.

The analyst should investigate them through follow-up interviews. Conflicts of values must be resolved by the stakeholders whose interests and values are affected, not independently by the requirements analyst.

**(c) Duplicates and requirements that need decomposition**

1. Potential duplicates and overlapping requirements

| Requirements |	Observation |	Recommended action |
|--------------|--------------|--------------------|
| CR-03 and CR-08 |	Both concern departure-time flexibility. |	Combine after clarification.
| CR-04 and CR-09 |	Both concern identifying people with whom to share rides. |	Consider combining into a broader ride-matching requirement. |
| CR-10 and CR-16 |	Both contribute to passenger confidence and trust. |	Keep separate because one concerns trust/safety and the other specifically concerns a photograph. |
|CR-10 and CR-17 |	Both contribute to assessing driver trustworthiness. |	Keep separate because reviews are a distinct capability. |
| CR-13, CR-14 and CR-15 |	All concern displaying vehicle information. |	Group under one parent requirement and retain separate child requirements. |

These are mainly overlaps or related requirements, rather than exact duplicates.

2. Requirements that should be decomposed
**CR-01: Support different transportation options.**

This could be separated into:
 * Support bus transportation.
 * Support Bolt transportation.
 * Support motorcycle transportation.
 * Support tricycle (keke) transportation.

However, the interview does not establish that the proposed ride-sharing system must support all these options. Confirm the intended scope first.

**CR-07: Agree on meeting points.**

This could be decomposed into:
 * Allow passengers to propose meeting points.
 * Allow drivers to communicate proposed meeting points.
 * Allow both parties to confirm an agreed meeting point.

**CR-10: Trust and safety.**

This could be decomposed into:
 * Display relevant driver identity information.
 * Provide access to driver reviews.
 * Provide appropriate information for passengers to assess ride safety.

**CR-11: Calculate shared transportation costs.**

This could be decomposed into:
 * Record the total transportation cost.
 * Record the number of passengers sharing the journey.
 * Calculate each passenger's equal share.
 * Display each passenger's contribution.

**CR-13 to CR-15: Vehicle information.**

These should be grouped under a parent requirement:

The system shall display the vehicle's identifying information before a passenger confirms a ride.

Child requirements:
 * Display vehicle registration number.
 * Display vehicle colour.
 * Display vehicle type.

**CR-17: Driver reviews.**

Potential decomposition:
 * Allow passengers to view driver reviews.
 * Display information about the driver's driving quality.

Whether users should also be able to submit reviews needs separate stakeholder confirmation.

**(d) MoSCoW prioritisation**
MoSCoW means:
 * Must have: Essential for the system to achieve its core objectives.
 * Should have: Important but the system can operate without it temporarily.
 * Could have: Desirable additional functionality.
 * Won't have (this time): Not included in the current release.

The following is a provisional prioritisation based on the interview evidence, not an approved stakeholder decision.

| ID |	Requirement |	Priority |	Reason |
|----|--------------|----------|---------|
| CR-01 |	Different transportation options |	Should |	Supports flexibility but may extend system scope. |
| CR-02	| Traffic-related assistance |	Could |	Useful, but the required functionality is unclear. |
| CR-03 |	Coordinate departure times |	Should |	Addresses a specific commuting difficulty. |
| CR-04 |	Find and share rides with friends |	Must |	Central to the proposed ride-sharing service. |
| CR-05 |	Handle ride cancellations |	Must |	Important for service reliability and continuity. |
| CR-06 |	Identify pickup locations using landmarks |	Could |	Potentially useful for locating passengers. |
| CR-07 |	Agree on meeting points |	Must |	Necessary for coordinating shared journeys. |
| CR-08 |	Flexible departure arrangements |	Should |	Relevant, but needs clarification. |
| CR-09 |	Identify passengers by department and residence |	Should |	Supports relevant passenger matching. |
| CR-10 |	Trust and safety information |	Must |	Essential consideration for a passenger-sharing service. |
| CR-11 |	Equal cost calculation |	Must |	Supports the identified fare-sharing arrangement. |
| CR-12 |	Agree on cost communication |	Could |	The actual system need remains unclear. |
| CR-13 |	Display vehicle registration number |	Must |	Important for identifying the vehicle. |
| CR-14 |	Display vehicle colour |	Should |	Helps passengers recognise their vehicle. |
| CR-15 |	Display vehicle type |	Should |	Helps passengers identify their intended vehicle. |
| CR-16 |	Display driver's profile picture |	Must |	Supports driver identification. |
| CR-17 |	Display driver reviews |	Should |	Helps passengers assess driver reliability. |

No requirement has been assigned Won't Have because there is insufficient evidence that any particular capability should be excluded from the project.

**Which prioritisation decisions are not yours to make?**
This is an important distinction in requirements engineering.

As the requirements analyst, you can:
 * Recommend priorities.
 * Explain the implications of each priority.
 * Identify dependencies.
 * Highlight safety concerns.
 * Facilitate prioritisation discussions.

However, you should not independently make final decisions about:

1. **Business priorities:** The product owner, project sponsor or authorised business representative should decide what delivers the greatest business value.

2. **Budget and resource priorities:** The project sponsor or project manager should determine what can realistically be funded and delivered.

3. **Stakeholder preference conflicts:** The affected stakeholders must negotiate and agree on competing expectations.

4. **Safety priorities:** Relevant safety and security stakeholders must validate the necessary protections.

5. **Release scope:** The authorised product owner or project decision-maker must approve what is included in each release.

Your MoSCoW table should therefore be presented as a recommendation awaiting stakeholder validation.

**(e) Requirements with no identifiable stakeholder behind them**

This question is about traceability.

A requirement should have an identifiable source or stakeholder who needs the functionality.

SH-01 is the identifiable interview source, but being mentioned during an interview does not automatically mean that every proposed system requirement is genuinely requested by that person.

I would flag the following:

| ID |	Requirement |	Why no clear stakeholder need is established |
|----|--------------|----------------------------------------------|
| CR-02 |	Traffic-related travel assistance |	SH-01 mentions experiencing traffic but does not explicitly request a traffic-management feature. |
| CR-06 |	Landmark-based pickup identification |	Nile Flyover is mentioned, but the interview does not establish a requirement for landmark-based identification. |
| CR-08 |	Flexible departure arrangements |	"""It depends"" does not identify a specific need or the stakeholder's expected functionality." |
| CR-12 |	Agreement on cost communication	 |The statement does not establish exactly what communication feature is required. |

These four should be marked stakeholder attribution/validation required.

There are also wider stakeholder gaps:
 * Drivers have not been interviewed.
 * Other passengers have not been interviewed.
 * The university or accommodation representatives have not been interviewed.
 * The organisation responsible for operating the system has not been identified in this evidence.

Consequently, you cannot assume that SH-01's preferences represent all users.

## Final assessment
### Summary of the analysis
<table>
  <tr>
    <td width="300">
      <h1>17</h1>
      Candidate requirements assessed
    </td>
    <td width="300">
      <h1>13</h1>
      Classified as FR or NFR/business rule
    </td>
  </tr>
  <tr>
    <td>
      <h1>4</h1>
      Not requirements as written
    </td>
    <td>
      <h1>0</h1>
      Confirmed conflicts
    </td>
  </tr>
</table>

 * Potential overlaps identified.
 * Several requirements need decomposition.
 * MoSCoW priorities are provisional.
 * Four requirements need stakeholder validation.

**My most important recommendation:** Do not treat all 17 candidate requirements as approved system requirements. Maintain the original interview statements as evidence, distinguish stakeholder needs from analyst interpretations, and obtain stakeholder confirmation before baselining the requirements.

This will make your requirements analysis more defensible academically and professionally.

---

## Prompt #10
* **Date & Time:** 
* **Stage & Role:** 
* **Group Member:**
* **AI Tool Used:** 
* **Status:**


**Prompt Issued:**
>*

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
**AI Response:**
>

---

## Prompt #12
* **Date & Time:** 2026-12-24, 2:58 PM
* **Stage & Role:** Stage 8, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
>

**AI Reponse:**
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

**AI Response:**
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

**AI Reponse:**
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
* **Status:**

**Prompt Issued:**
>

**AI Response:**
>

---

## Prompt #21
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

