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
* **Date & Time:** 2026-12-28, 1:06 PM
* **Stage & Role:** Stage 8, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
Here is my complete set of candidate requirements from all sources: 

(Matric / Staff ID Number	(DOC-03)	- Used to verify university affiliation.

Lecture Block Start/End Time	(DOC-01) - Informs peak morning/evening commute windows.

Vehicle Parking Permit Status	 (DOC-02) - 	Confirms whether a car is cleared for campus entry.

The following candidate requirements were identified from the interview conducted with SH-01. Each requirement is supported by an exact statement from the interviewee.

CR-01: Support different transportation options.

Exact words: “I travel using the bus from my off-campus going and coming back, but I also use Bolt, bike or keke to come back as well.”
Classification: Implied.
Explanation: The interviewee uses different means of transportation, suggesting that different commuting preferences should be considered.
CR-02: Help users manage traffic-related travel difficulties.

Exact words: “I experience traffics.”
Classification: Inferred.
Explanation: Traffic is one of the difficulties experienced by the interviewee. The system could consider ways of helping users coordinate their journeys.
CR-03: Allow users to coordinate departure times with other passengers.

Exact words: “I have to wait extra in the bus because every other persons closing time for their lectures is different.”
Classification: Implied.
Explanation: Different lecture closing times affect passengers’ ability to travel together. The system should consider flexible departure arrangements.
CR-04: Allow students to find and share rides with friends or familiar people.

Exact words: “I go with my friends.”
Classification: Explicitly stated.
Explanation: The interviewee normally finds people to share rides with through existing friendships.
CR-05: Provide a way to handle ride cancellations or unexpected changes.

Exact words: “Personally, I find my own ride if something happens with the person I’m suppose to share with.”
Classification: Implied.
Explanation: Passengers may need alternative transportation arrangements when a planned ride becomes unavailable.
CR-06: Allow users to identify pickup locations using landmarks.

Exact words: “Nile Flyover.”
Classification: Explicitly stated.
Explanation: The interviewee identifies Nile Flyover as a commonly used travel landmark.
CR-07: Allow passengers and drivers to agree on meeting points.

Exact words: “We’ll meet up where the driver said we should after we’ve discussed how to split the bill.”
Classification: Explicitly stated.
Explanation: Passengers and drivers should be able to communicate and agree on suitable meeting points before a journey.
CR-08: Allow flexible departure arrangements.

Exact words: “It depends.”
Classification: Implied.
Explanation: Departure times may depend on different circumstances, although the exact conditions were not established.
CR-09: Allow users to identify other passengers before sharing a ride.

Exact words: “Most of the time, it’s people in my department who are in the same off-campus as me.”
Classification: Implied.
Explanation: The interviewee prefers sharing rides with familiar people from the same department and residential area.
CR-10: Provide information that helps users establish trust and safety before sharing rides.

Exact words: “It’s not everyone you enter the car with. They have to feel trustworthy and I have to feel safe.”
Classification: Explicitly stated.
Explanation: Trust and personal safety are important considerations when choosing someone to share a ride with.
CR-11: Calculate shared transportation costs based on the number of passengers.

Exact words: “If it’s two people you divide by 2, if it’s three people, divide by 3. Quite simple.”
Classification: Explicitly stated.
Explanation: The interviewee expects the total transportation cost to be divided equally among passengers.
CR-12: Allow passengers and drivers to agree on how transportation costs are communicated.

Exact words: “Anyhow both sides agree on.”
Classification: Explicitly stated.
Explanation: The method of communicating transportation costs should be acceptable to both parties.
CR-13: Display the vehicle registration plate number before confirming a seat request.

Exact words: “The plate number.”
Classification: Explicitly stated.
Explanation: Passengers want to see the vehicle’s registration plate number before accepting a ride.
CR-14: Display the vehicle colour before confirming a seat request.

Exact words: “color.”
Classification: Explicitly stated.
Explanation: Passengers want to know the colour of the vehicle they will be travelling in.
CR-15: Display the vehicle type before confirming a seat request.

Exact words: “type of car.”
Classification: Explicitly stated.
Explanation: Passengers want to know the type of vehicle being used for the journey.
CR-16: Display the driver’s profile picture before confirming a seat request.

Exact words: “driver’s profile picture.”
Classification: Explicitly stated.
Explanation: Passengers want to see the driver’s photograph before agreeing to share a ride.
CR-17: Display reviews about the driver’s driving quality.

Exact words: “reviews from other people on how good of a driver he is.”
Classification: Explicitly stated.
Explanation: Passengers want to read reviews from other users to assess the driver’s driving ability and reliability.
⸻

The following candidate requirements were identified from the interview conducted with SH-02 (student driver). Each requirement is supported by an exact statement from the interviewee.

**CR-01:** Support weekday commuting schedules linked to lecture timetables.
Exact words: “I drive my own car to and from campus almost every weekday. Depending on my lecture schedule, I usually leave home early in the morning and head back late in the afternoon or early evening once my last class is done.”
Classification: Implied.
Explanation: The driver’s travel times align with weekday lecture schedules, suggesting that the system should accommodate morning departures and afternoon/evening returns tied to class times.

**CR-02:** Help users manage traffic-related travel difficulties and rising fuel costs.
Exact words: “Traffic congestion around major junctions is horrible and fuel costs have also gone up quite a bit, so driving these days is expensive.”
Classification: Inferred.
Explanation: Traffic and fuel expenses are key pain points for the driver. The system could help mitigate costs through cost-sharing and consider ways of helping users plan around congestion.

**CR-03:** Support ride-sharing with friends or familiar campus contacts.
Exact words: “Most of the time, I go out with a few friends from campus to different places, its nice.”
Classification: Explicitly stated.
Explanation: The interviewee currently shares rides informally with campus friends.

**CR-04:** Allow drivers to broadcast ride availability (departure time and destination) and receive passenger responses.
Exact words: “I usually just send messages letting people know what time I’m leaving and where I'm going, and anyone interested replies.”
Classification: Explicitly stated.
Explanation: The interviewee uses an outbound messaging workflow to advertise trips and gauge passenger interest.

**CR-05:** Allow drivers to proceed with their trip independently if a ride arrangement changes or a passenger cancels.
Exact words: “I'll just leave on my own.”
Classification: Implied.
Explanation: When a ride arrangement falls through or someone cancels, the driver needs to be able to continue 
their journey without being blocked by the cancellation.

**CR-06:** Support origin/route identification from Maitama toward the university.
Exact words: “I usually drive in from Maitama straight down”
Classification: Explicitly stated.
Explanation: Maitama is identified as the driver’s common starting area for trips to Nile University.

**CR-07:** Allow passengers to share their location so drivers can decide where to meet them.
Exact words: “They send texts of where they are and then I meet them.”
Classification: Explicitly stated.
Explanation: The interviewee relies on passengers sending their current location details before deciding on a meeting point.

**CR-08:** Allow flexible, driver-determined departure times.
Exact words: “Whenever I'm bored.”
Classification: Implied.
Explanation: Outside of lecture-driven commutes, the driver departs on an ad-hoc basis depending on personal preference.

**CR-09:** Restrict accepted passengers to known contacts, classmates, friends, or friends of close friends.
Exact words: “I only take people I already know from class, my friends or friends of my close friends.”
Classification: Explicitly stated.
Explanation: The driver establishes passenger identity and eligibility solely through existing personal and academic social networks.

**CR-10:** Allow drivers to optionally offer free rides or charge based on distance from the vehicle’s current location.
Exact words: “I usually give free rides because they're my friends but if I were to charge, it would be based on distance of the place from where my car currently is at that time.”
Classification: Explicitly stated.
Explanation: The driver currently offers free rides to friends, but specifies a distance-based pricing rule (calculated from the car's current position) if a fare were charged.

**CR-11:** Require cost agreement between driver and passenger before the trip begins.
Exact words: “We would agree before I start driving.”
Classification: Explicitly stated.
Explanation: Any fare or cost arrangement must be mutually confirmed prior to departure.

**CR-12:** Allow drivers to manage seat availability by accepting only connected passengers or travelling alone if no one requests a seat.
Exact words: “I go with my friends or alone if no one asks. I don't accept those I don't have connections with.”
Classification: Explicitly stated.
Explanation: The driver needs control over who occupies available seats, with the ability to reject unconnected passengers and travel alone when there are no requests.)

(a) Classify each as: functional requirement, quality (non-functional) requirement, constraint, business rule, design decision, or not a requirement at all. State the rule that decides each classification.

(b) Find every conflict. For each, say whether it is a conflict of fact, of priority, or of values, and state who must resolve it – I cannot resolve a conflict of values myself.

(c) Find every duplicate, and every statement that is really two requirements.

(d) Prioritise with MoSCoW, then tell me which of those prioritisation decisions are not mine to make.

(e) List every requirement with no identifiable stakeholder behind it.


**AI Response:**
Analysis of the candidate requirements
Your document contains 32 interview-derived candidate requirements (17 from SH-01 and 12 from SH-02? Correction: 17 + 12 = 29), plus 3 candidate data items from documentary sources (DOC-01, DOC-02 and DOC-03).

There is an important distinction to maintain throughout this analysis:
* A stakeholder saying something does not automatically make it a system requirement.
* A stakeholder describing a problem does not necessarily specify a solution.
* A requirement can be functional while also expressing a safety or usability concern.
* A candidate requirement should not become an approved requirement until its need, scope and priority have been validated.

I will retain your original CR numbering, distinguishing SH-01 from SH-02.

**(a) Classification of every candidate requirement**

**Classification rules**

| Classification | Rule |
|----------------|------|
| Functional requirement (FR) |	Specifies something the system must do or a service it must provide. |
| Quality/non-functional requirement (NFR) |	Specifies how well the system must perform or a quality it must possess, such as security, reliability or usability. |
| Constraint |	Restricts the solution or its operation because of an external condition, policy, law or technical limitation. |
| Business rule |	Specifies a policy, condition or rule governing the organisation or business process. |
| Design decision |	Prescribes a particular implementation, technology, interface or solution approach. |
| Not a requirement |	Describes background information, a problem, an observation or an unsupported assumption without establishing a system obligation. |

**1.Documentary candidate requirements**

| Candidate |	Classification |	Reason |
|-----------|----------------|---------|
| Matric/Staff ID Number (DOC-03) |	Not a requirement yet |	It is a data item. Verification of university affiliation is a proposed purpose, but no confirmed verification obligation is established. |
| Lecture Block Start/End Time (DOC-01) |	Not a requirement yet |	It is contextual timetable data. It could support scheduling functionality, but does not itself specify a system obligation. |
| Vehicle Parking Permit Status (DOC-02) |	Business rule (provisional) |	It suggests a campus-entry eligibility rule. The university authority must confirm whether a valid permit is mandatory. |

**Important:** These three items should initially be recorded as candidate data requirements or business-rule evidence, rather than automatically accepted as system requirements.

**2.SH-01 candidate requirements**

| ID |	Classification |	Rule and explanation |
|----|-----------------|-----------------------|
| CR-01 |	Functional |	The system must support different transportation options. |
| CR-02 |	Not a requirement |	Experiencing traffic describes a problem, not a specified system function. |
| CR-03 |	Functional |	Coordinating departure times is a service the system could provide. |
| CR-04 |	Functional |	Finding and sharing rides with friends is a system capability. |
| CR-05 |	Functional |	Handling cancelled rides and alternative arrangements describes system behaviour. |
| CR-06 |	Design decision (provisional) |	Using landmarks as a particular location-identification method prescribes a solution approach. The underlying need is location identification. |
| CR-07 |	Functional |	Agreeing on meeting points is a system-supported activity. |
| CR-08 |	Not a requirement yet |	"""It depends"" does not identify a sufficiently clear system obligation."
| CR-09 |	Functional |	Identifying potential passengers is a system capability. |
| CR-10 |	Quality requirement (safety), with functional elements |	Trust and safety describe desired qualities. The system features used to support them still need to be specified. |
| CR-11 |	Business rule |	Equal sharing of the total transport cost among passengers establishes a cost-allocation policy. |
| CR-12 |	Business rule |	Transportation cost arrangements must be acceptable to both parties. |
| CR-13 |	Design decision |	Prescribes displaying a specific vehicle identifier before confirmation. |
| CR-14 |	Design decision |	Prescribes displaying a particular vehicle attribute. |
| CR-15 |	Design decision |	Prescribes displaying a particular vehicle attribute. |
| CR-16 |	Design decision |	Prescribes a specific identification method: a profile photograph. |
| CR-17 |	Functional |	Providing driver reviews is a system capability. |

A clarification about CR-10: The safety objective is a quality requirement, but providing driver information, identity checks or reviews would be functional requirements supporting that objective.

**3.SH-02 candidate requirements**

| ID |	Classification |	Rule and explanation |
|----|-----------------|-----------------------|
| CR-01 |	Functional |	Supporting lecture-related commuting schedules is a system capability. |
| CR-02 |	Not a requirement |	Traffic and fuel expenses describe problems. Cost-sharing and route-planning solutions would need separate requirements. |
| CR-03 |	Functional |	Supporting ride-sharing with familiar campus contacts is a system capability. |
| CR-04 |	Functional |	Broadcasting ride availability and receiving responses describes system behaviour. |
| CR-05 |	Functional |	Allowing a driver to continue a journey independently after cancellation describes system behaviour. |
| CR-06 |	Not a requirement yet |	Maitama is contextual journey information, not a system obligation by itself. |
| CR-07	Functional |	Sharing passenger locations and determining meeting points describes system behaviour. |
| CR-08 |	Not a requirement yet |	"""Whenever I'm bored"" describes personal behaviour, not a sufficiently defined system requirement." |
| CR-09 |	Business rule |	Restricting passengers to known contacts establishes an eligibility policy. |
| CR-10 |	Business rule |	Offering free rides or charging according to distance establishes alternative pricing policies. |
| CR-11 |	Business rule |	Requiring mutual agreement on cost before departure establishes a transaction condition. |
| CR-12 |	Business rule |	Restricting passenger acceptance to connected people establishes an eligibility policy. The option to travel alone is a related functional capability. |

**A note on design decisions:** CR-13 to CR-16 are not necessarily bad requirements. They are useful candidate features. However, they prescribe specific information-display solutions rather than expressing the underlying need. They should be rewritten as user needs and validated before the design is fixed.

**(b) Conflicts between candidate requirements**

A conflict occurs when two requirements cannot both be satisfied under the same circumstances, or when stakeholders have incompatible expectations.

I have separated genuine conflicts from apparent conflicts that need clarification.

**Conflict 1: Equal cost sharing versus distance-based charging**

###Needs stakeholder resolution

| Source |	Position |
|--------|-----------|
| SH-01 CR-11 |	Total transportation cost should be divided equally among passengers. |
| SH-02 CR-10 |	If charging, the driver may calculate the fare based on distance from the vehicle's current location. |

**Conflict type:** Conflict of values/business policy.

**Why:** The two stakeholders describe different approaches to calculating transportation costs.

**Who resolves it:** The student project sponsor/product owner, with SH-01 and SH-02 participating in validation.

I cannot decide which pricing philosophy should govern the application.

**Conflict 2: Free rides versus paid rides**

| Source |	Position |
|--------|-----------|
| SH-02 CR-10 |	The driver usually gives friends free rides but may charge in other circumstances. |
| SH-01 CR-11 |	Shared transportation costs should be divided among passengers. |

**Conflict type:** Potential conflict of values.

**Why:** One stakeholder describes voluntary free rides, while the other expects shared expenses.

**Who resolves it:** SH-01, SH-02 and the project sponsor/product owner.

This may not be a genuine contradiction if the application supports both free and paid rides. That possibility must be confirmed rather than assumed.

**Conflict 3: Familiar passengers versus broader passenger access**

| Source |	Position |
|--------|-----------|
| SH-01 CR-09 |	Prefers passengers from the same department and residential area. |
| SH-02 CR-09 and CR-12 |	Accepts only known contacts, classmates, friends or friends of close friends. |

**Conflict type:** Potential conflict of values.

**Why:** Both stakeholders favour familiarity, but SH-02 expresses a stricter restriction on passenger acceptance.

**Who resolves it:** SH-01, SH-02 and the project sponsor/product owner.

The project owner must establish whether the application should support wider university-community ride matching or restrict participation to existing social connections.

**Conflict 4: Scheduled departures versus flexible departures**

| Source |	Position |
|--------|-----------|
| SH-01 CR-03 and CR-08 |	Departure arrangements depend on other passengers and circumstances. |
| SH-02 CR-01 and CR-08 |	Departures may follow lecture schedules or be determined by the driver's personal preference. |

**Conflict type:** No confirmed conflict; possible operational priority conflict.

**Why:** Both requirements can coexist if the system accommodates scheduled and flexible journeys.

**Who resolves it:** Product owner and both interviewees should validate the intended scheduling policy.

**Conflict 5: Different transport modes versus a private-car ride-sharing model**

| Source |	Position |
|--------|-----------|
| SH-01 CR-01 |	Uses buses, Bolt, bikes and keke. |
| SH-02 CR-04 and CR-10 |	Describes offering available seats in a personal car. |

**Conflict type:** Potential conflict of scope and priorities.

**Why:** SH-01's travel experience covers several transportation modes, while SH-02 describes private-car ride-sharing.

**Who resolves it:** Project sponsor/product owner.

The project scope must determine whether the application is specifically for private-car sharing or for coordinating multiple transportation options.

**Conflict 6: Cost agreement and cost calculation**

| Source |	Position |
|--------|-----------|
| SH-01 CR-12 |	Both parties should agree on the cost arrangement. |
| SH-02 CR-11 |	Both parties should agree before departure. |

**Conflict type:** No conflict.

These requirements are compatible. SH-02 provides a clearer timing condition for the agreement.

**Conflict 7: Passenger safety and driver passenger restrictions**

| Source |	Position |
|--------|-----------|
| SH-01 CR-10 |	Passengers must feel safe and trust the driver. |
| SH-02 CR-09 and CR-12 |	Drivers accept only people they know or have connections with. |

**Conflict type:** No direct conflict.

Both express a preference for trust and familiarity, although the precise safety policy still requires agreement.

**Conflict of fact versus conflict of values**

No definite conflict of fact can be established from the supplied evidence.

A conflict of fact would arise if, for example, two sources made incompatible claims about the same verifiable condition. The different travel experiences described here are not necessarily contradictory facts.

The main unresolved issues are policy, scope and stakeholder priorities.

**(c) Duplicates and compound requirements**

This section is important because duplicates can inflate the requirement count, while compound requirements make implementation and testing difficult.

**1. Duplicates and overlapping requirements**

I would distinguish exact duplicates from related requirements that should be consolidated.

| Requirements |	Relationship |	Recommended action |
|--------------|---------------|---------------------|
| SH-01 CR-04 and SH-02 CR-03 |	Both concern sharing rides with friends or familiar campus contacts. |	Consolidate into one requirement, retaining both stakeholder references. |
| SH-01 CR-07 and SH-02 CR-07 |	Both concern agreeing on meeting points. SH-02 adds passenger location sharing.| |	Consolidate the meeting-point requirement; retain location sharing as a separate function.
| SH-01 CR-09 and SH-02 CR-09 |	Both concern identifying or selecting familiar passengers. |	Consolidate, but preserve the difference in how restrictive each stakeholder's preference is. |
| SH-01 CR-11 and SH-02 CR-10 |	Both concern transportation cost arrangements. |	Consolidate under cost management, with separate pricing policies pending resolution. |
| SH-01 CR-12 and SH-02 CR-11 |	Both require agreement between driver and passenger on costs. |	Consolidate into one cost-agreement requirement. |
| SH-01 CR-03 and SH-01 CR-08 |	Both concern flexible departure arrangements. |	Merge after clarifying what circumstances influence departure times. |
| SH-01 CR-05 and SH-02 CR-05 |	Both concern what happens when ride arrangements change. |	Treat as related requirements, not exact duplicates: one concerns the passenger finding another ride, the other concerns the driver continuing independently. |
| SH-01 CR-10 and SH-02 CR-09 |	Both express a concern about trust and familiarity. |	Related requirements, but not duplicates. One concerns passenger safety; the other establishes driver eligibility rules. |

**2. Statements containing more than one requirement**

These are compound statements because they combine multiple capabilities or rules that can be specified and tested separately.

| Original requirement |	Separate requirements |
|----------------------|------------------------|
| SH-01 CR-01 |	1. Support bus transportation. 2. Support Bolt transportation. 3. Support bike transportation. 4. Support keke transportation. |
| SH-01 CR-10 |	1. Provide driver trust information. 2. Provide information supporting passenger safety decisions. |
| SH-01 CR-11 |	1. Calculate the total transportation cost. 2. Divide the cost equally among passengers. |
| SH-02 CR-01 |	1. Support weekday commuting. 2. Support morning departures. 3. Support afternoon/evening returns. 4. Accommodate lecture schedules. |
| SH-02 CR-02 |	1. Help users manage traffic difficulties. 2. Help users address transportation expenses arising from fuel costs. |
| SH-02 CR-04 |	1. Allow drivers to publish departure times. 2. Allow drivers to publish destinations. 3. Allow interested passengers to respond. |
| SH-02 CR-05 |	1. Allow drivers to continue their journeys after a cancellation. 2. Allow drivers to proceed without passengers. |
| SH-02 CR-07 |	1. Allow passengers to share their current locations. 2. Allow drivers to use those locations to determine meeting points. |
| SH-02 CR-10 |	1. Allow drivers to offer free rides. 2. Allow drivers to charge fares. 3. Calculate fares using distance from the vehicle's current location. |
| SH-02 CR-12 |	1. Allow drivers to accept connected passengers. 2. Allow drivers to reject unconnected passengers. 3. Allow drivers to travel alone when no passenger requests a seat. |

**Additional observation:** SH-01 CR-13, CR-14, CR-15 and CR-16 are correctly separated into individual requirements. They concern four distinct vehicle/driver information attributes and should not be combined into one untestable statement.

**Recommended consolidated requirement groups**

After removing duplication, I recommend organising the requirements into these groups:

1. User registration and identity verification.
2. Ride creation and availability.
3. Passenger and driver matching.
4. Scheduling and departure coordination.
5. Location identification and meeting points.
6. Ride cancellation and alternative arrangements.
7. Fare calculation and cost agreement.
8. Driver and vehicle identification.
9. Trust and safety.
10. Passenger eligibility and access restrictions.
11. Traffic and journey coordination.

These are requirement groups, not yet approved final requirements.

**(d) MoSCoW prioritisation**

MoSCoW means:

* Must have: Essential for the system to achieve its primary purpose.
* Should have: Important, but the system can still operate without it initially.
* Could have: Useful additional functionality.
* Won't have (this time): Excluded from the current project scope, potentially considered in a future version.

The following is a preliminary prioritisation based on the stated ride-sharing purpose. It is not a stakeholder-approved priority list.

**Must have**

MUST

| Requirement |	Reason |
|-------------|--------|
| SH-01 CR-04 – Find and share rides. |	Core purpose of the application. |
| SH-02 CR-04 – Drivers publish ride availability and receive responses. |	Essential for connecting drivers and passengers. |
| SH-01 CR-07 – Agree on meeting points. |	Needed to coordinate a journey. |
| SH-02 CR-07 – Share passenger locations. |	Supports pickup coordination. |
| SH-01 CR-11 – Calculate shared costs. |	Supports the stated cost-sharing purpose, subject to pricing-policy agreement. |
| SH-02 CR-11 – Agree on costs before departure. |	Prevents uncertainty about payment arrangements. |
| SH-01 CR-13 – Display vehicle registration number. |	Supports vehicle identification. |
| SH-01 CR-15 – Display vehicle type. |	Helps passengers identify their intended vehicle. |
| SH-01 CR-10 – Support passenger trust and safety. |	Important for a system involving shared journeys. |

**Should have**

SHOULD

| Requirement |	Reason |
|-------------|--------|
| SH-01 CR-01 – Different transportation options. |	Useful, but depends on the agreed project scope. |
| SH-01 CR-03 – Coordinate departure times. |	Improves journey coordination. |
| SH-01 CR-05 – Handle ride cancellations. |	Improves reliability. |
| SH-01 CR-09 – Identify other passengers. |	Helps users make informed matching decisions. |
| SH-01 CR-14 – Display vehicle colour. |	Provides additional vehicle identification. |
| SH-01 CR-16 – Display driver's profile picture. |	Supports identification and confidence. |
| SH-01 CR-17 – Display driver reviews. |	Helps passengers evaluate drivers. |
| SH-02 CR-01 – Support lecture-related schedules. |	Useful for the university commuting context. |
| SH-02 CR-05 – Allow drivers to continue independently after cancellations. |	Supports driver flexibility. |
| SH-02 CR-09 – Restrict passengers to known contacts. |	Important to the interviewed driver's preferred operating policy, but requires scope agreement. |

**Could have**

COULD

| Requirement |	Reason |
|-------------|--------|
| SH-01 CR-06 – Identify pickup points using landmarks. |	An additional location-identification option. |
| SH-01 CR-12 – Flexible cost communication arrangements. |	Could improve communication, although agreement itself should be retained. |
| SH-02 CR-03 – Support sharing rides with familiar campus contacts. |	Useful enhancement, overlapping with SH-01 CR-04 |
| SH-02 CR-08 – Flexible driver-determined departures. |	Could accommodate non-routine journeys. |
| SH-02 CR-10 – Free rides and distance-based charging. |	Depends on the final pricing policy. |
| SH-02 CR-12 – Driver control over seat availability. |	Useful additional control, subject to the passenger eligibility policy. |

**Won't have for the current scope**

I would provisionally place the following outside the current scope:

| Candidate |	Reason |
|-----------|--------|
| SH-01 CR-02 – Manage traffic difficulties. |	The interview establishes traffic as a problem, but does not establish a specific solution. |
| SH-02 CR-02 – Manage traffic and fuel costs. |	Requires further investigation before a system capability can be defined. |
| SH-02 CR-06 – Maitama route identification. |	A particular origin location is not necessarily a general system requirement. |
| "SH-01 CR-08 – ""It depends.""" |	Too vague to prioritise as a requirement.
| "SH-02 CR-08 – ""Whenever I'm bored.""" |	Personal behaviour rather than an established system need.

This does not mean that traffic management or these locations can never be included. It means there is insufficient evidence to commit to them now.

**Which MoSCoW decisions are not yours to make?**

This is a crucial distinction in requirements engineering.

You can make a preliminary recommendation, but you cannot independently approve priorities that involve stakeholder disagreements, organisational policies or project resources.

| Decision |	Who should decide? |
|----------|---------------------|
| Whether rides are free, equally shared or distance-based |	SH-01, SH-02 and project sponsor/product owner. |
| Whether passengers must be known contacts |	Project sponsor/product owner, drivers and passenger representatives. |
| Whether the application supports multiple transport modes |	Project sponsor/product owner. |
| Whether driver reviews and profile photographs are mandatory |	Product owner and relevant stakeholders, considering privacy and safety. |
| Whether traffic management is included |	Project sponsor/product owner, based on scope and feasibility. |
| Whether lecture timetable integration is essential |	Students, university representatives and product owner. |
| Whether location sharing is mandatory or optional |	Passengers, drivers and product owner, considering privacy. |
| Whether parking permit verification is mandatory |	University/campus administration. |
| Whether university identity verification is mandatory |	University administration and project sponsor. |
| Whether a feature can be delivered within the available budget and time |	Project sponsor and development team. |

**Your responsibility as the requirements analyst:** Identify the options, document the evidence, expose conflicts, recommend priorities and facilitate agreement. Do not make decisions that belong to the stakeholders or project authority.

**(e) Requirements with no identifiable stakeholder behind them**

A requirement has no identifiable stakeholder when the source does not establish who actually needs, requests or authorises it.

Based strictly on your document, the following items need further stakeholder identification.

| Candidate |	Source |	Why stakeholder identification is missing |
|-----------|--------|--------------------------------------------|
| Matric/Staff ID Number |	DOC-03 |	The document does not identify who requested university-affiliation verification. |
| Lecture Block Start/End Time |	DOC-01 |	The document does not identify who requires timetable information to determine commuting windows. |
| Vehicle Parking Permit Status |	DOC-02 |	The university authority responsible for the parking policy is not identified. |
| SH-01 CR-02 – Traffic management |	SH-01 |	SH-01 reports traffic difficulties, but the suggested system solution is inferred by the analyst. |
| SH-02 CR-02 – Traffic and fuel management |	SH-02 |	SH-02 identifies traffic and fuel expenses, but does not explicitly request the proposed system functionality. |

There are also two vague statements that cannot yet be traced to a sufficiently clear system need:

* SH-01 CR-08 – "It depends."
* SH-02 CR-08 – "Whenever I'm bored."

Their interviewees are identifiable, but the underlying system requirements are not.

**Important distinction:** These candidates have identifiable sources, but not necessarily identifiable stakeholders who have approved the proposed system requirements.

The documentary sources identify DOC-01, DOC-02 and DOC-03, but the people or authorities responsible for those documents are not named.

**Final findings and recommendations**

There are a few corrections I recommend making before submitting your requirements analysis.

**1. Reconsider some classifications.**

I would correct the following classifications in the earlier table:

* SH-01 CR-06 (landmarks): Functional requirement, because the system is expected to support location identification through landmarks.
* SH-01 CR-13 (registration plate): Functional requirement, because displaying vehicle identification information is system behaviour.
* SH-01 CR-14 (vehicle colour): Functional requirement.
* SH-01 CR-15 (vehicle type): Functional requirement.
* SH-01 CR-16 (driver profile picture): Functional requirement.

Displaying information is not automatically a design decision. It becomes a design decision when a particular technical or interface implementation is prescribed.

**2. Do not automatically approve inferred requirements.**

SH-01 CR-02 and SH-02 CR-02 should remain candidate requirements until the stakeholders explain what they actually expect the application to do about traffic and fuel expenses.

**3. Keep stakeholder disagreements documented.**

Especially:

* Equal cost sharing versus distance-based charging.
* Free rides versus paid rides.
* Open university-community matching versus known-contact restrictions.

Do not resolve these independently.

**4. Keep the original interview references.**

When consolidating duplicates, retain both original IDs. This ensures traceability back to SH-01 and SH-02.

**Overall assessment**

**Requirements analysis checklist**
Classification of candidate requirements = Covered

Conflict identification = Covered

Duplicate identification = Covered

Compound requirements = Covered

MoSCoW prioritisation = Provisional

Stakeholder identification gaps = Covered

**My strongest recommendation:** Before converting these into your final Software Requirements Specification (SRS), validate the pricing policy, passenger eligibility rules and project scope with the actual stakeholders. These are the most significant unresolved decisions in your evidence.

The purpose of your requirements analysis is not simply to produce a long list of features. It is to establish which needs are genuine, who owns them, which ones conflict, and which ones have actually been agreed upon.

## Prompt #10
* **Date & Time:** 2026-12-29, 4:16 PM
* **Stage & Role:** Stage 9, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**


**Prompt Issued:**
>Rewrite the following requirements so that each one can be tested: 
**1. Functional Requirements (FR)**
Functional requirements describe what the system must do.

**Must Have**
FR-01: The system shall allow drivers to post available rides, destinations and departure times.

Source: SH-02 CR-04

FR-02: The system shall allow passengers to search for available rides.

Source: SH-01 CR-04; SH-02 CR-03

FR-03: The system shall allow passengers to respond to ride offers.

Source: SH-02 CR-04

FR-04: The system shall allow drivers and passengers to agree on pickup points.

Source: SH-01 CR-07; SH-02 CR-07

FR-05: The system shall allow passengers to share their locations for pickup.

Source: SH-02 CR-07

FR-06: The system shall allow drivers and passengers to agree on transportation costs before departure.

Source: SH-01 CR-12; SH-02 CR-11

FR-07: The system shall display vehicle registration numbers.

Source: SH-01 CR-13

FR-08: The system shall display vehicle types.

Source: SH-01 CR-15

FR-09: The system shall provide driver and vehicle information before ride confirmation.

Source: SH-01 CR-10; CR-13–CR-16

**Should Have**
FR-10: The system shall allow users to coordinate departure times.

Source: SH-01 CR-03

FR-11: The system shall support lecture-related travel schedules.

Source: SH-02 CR-01

FR-12: The system shall allow users to identify potential passengers.

Source: SH-01 CR-09; SH-02 CR-09

FR-13: The system shall allow users to identify pickup points using landmarks.

Source: SH-01 CR-06

FR-14: The system shall display vehicle colours.

Source: SH-01 CR-14

FR-15: The system shall display drivers' profile pictures.

Source: SH-01 CR-16

FR-16: The system shall allow passengers to view driver reviews.

Source: SH-01 CR-17

FR-17: The system shall allow users to manage ride cancellations and alternative arrangements.

Source: SH-01 CR-05

FR-18: The system shall allow drivers to continue their journeys after passenger cancellations.

Source: SH-02 CR-05

**Could Have**
FR-19: The system shall support different transportation options.

Source: SH-01 CR-01

FR-20: The system shall allow drivers to offer free or paid rides.

Source: SH-02 CR-10

FR-21: The system shall support distance-based fare calculation.

Source: SH-02 CR-10

FR-22: The system shall allow drivers to control passenger acceptance and available seats.

Source: SH-02 CR-12

FR-23: The system shall support flexible departure times.

Source: SH-02 CR-08

**2. Non-Functional Requirements (NFR)**

Non-functional requirements describe the quality expected of the system.

**Must Have**
NFR-01 – Safety: The system shall provide driver and vehicle information to support passenger safety.

Source: SH-01 CR-10

NFR-02 – Trust: The system shall provide information that helps passengers assess driver credibility.

Source: SH-01 CR-10; CR-17

**Should Have**
NFR-03 – Usability: The system shall be easy to use when posting, searching for and accepting rides.

Source: SH-01 CR-04; SH-02 CR-04

NFR-04 – Privacy: The system shall protect passengers' location information from unauthorised access.

Source: SH-02 CR-07

For each FUNCTIONAL requirement supply all five parts: trigger, precondition, behaviour, output or effect, exception.

For each QUALITY requirement supply a metric, a target value, and the measurement condition.

**CRITICAL INSTRUCTION ON TARGETS:** do not invent target values. Where a target is needed, write TARGET_TO_BE_AGREED and then tell me:

(i) which stakeholder has the authority to set it,

(ii) what evidence I should bring them so the number is grounded rather than guessed, and

(iii) a defensible range with your reasoning — clearly labelled as your suggestion, not as the requirement.


**AI Response:**
>**Testable Functional and Non-Functional Requirements**
The main objective is to rewrite each requirement so that a tester can determine objectively whether the system satisfies it.

I will preserve your original FR/NFR numbering, MoSCoW priorities and source references.

Two principles will guide the rewrite:

**1. Functional requirements:** Each requirement will have five parts: trigger, precondition, behaviour, output/effect and exception.
**2. Quality requirements:** Each requirement will have a metric, target value and measurement condition. Where your evidence does not establish a target, I will use TARGET_TO_BE_AGREED, rather than inventing a mandatory value.

One important distinction: the suggested numerical ranges below are recommendations for stakeholder discussion, not approved requirements.

**1. Functional Requirements (FR)**

**Must Have**

**FR-01: Post available rides**

**Rewritten requirement:**

The system shall allow an authenticated driver to create and publish a ride offer by entering the destination, departure date and time, and available seats.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver selects the option to post a ride. |
| Precondition |	Driver is authenticated and has access to the ride-posting function. |
| Behaviour |	The system shall accept the destination, departure date, departure time and available-seat information and validate the required fields. |
| Output/effect |	A successfully submitted ride shall appear in the list of available rides with its details. |
| Exception |	If mandatory information is missing or invalid, the system shall reject the submission and identify the fields requiring correction. |

Source: SH-02 CR-04.

**FR-02: Search for available rides**
**Rewritten requirement:**

The system shall allow an authenticated passenger to search for available rides using a specified destination and travel date.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger submits a ride-search request. |
| Precondition |	Passenger is authenticated and the ride-search function is available. |
| Behaviour |	The system shall compare the search criteria against published rides and identify matching available rides. |
| Output/effect |	The system shall display matching rides with their available ride details. |
| Exception |	If no matching rides exist, the system shall display a message indicating that no available rides match the search criteria. |

Source: SH-01 CR-04; SH-02 CR-03.

**FR-03: Respond to ride offers**
**Rewritten requirement:**

The system shall allow an authenticated passenger to submit a response to an available ride offer.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger selects a published ride and submits a response. |
| Precondition |	Passenger is authenticated and the selected ride is published and available. |
| Behaviour |	The system shall record the passenger's response and associate it with the selected ride. |
| Output/effect |	The system shall display confirmation of the submitted response and make the response available to the driver. |
| Exception |	If the ride is no longer available or the response cannot be submitted, the system shall notify the passenger and shall not record a successful response. |

Source: SH-02 CR-04.

**FR-04: Agree on pickup points**
**Rewritten requirement:**

The system shall allow a driver and a passenger to propose and confirm a pickup point for a selected ride.

| Part |	Specification |
|------|----------------|
| Trigger |	A driver or passenger submits a proposed pickup point for a ride. |
| Precondition |	The ride exists and the driver and passenger are associated with the ride. |
| Behaviour |	The system shall allow the proposed pickup point to be communicated to the other party and allow either party to confirm or propose an alternative. |
| Output/effect |	The system shall display the mutually confirmed pickup point to both parties. |
| Exception |	If the parties have not agreed on a pickup point, the system shall indicate that the pickup point remains unconfirmed. |

Source: SH-01 CR-07; SH-02 CR-07.

**FR-05: Share passenger locations**
**Rewritten requirement:**

The system shall allow an authenticated passenger to submit their current location to the driver associated with a selected ride for pickup coordination.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger selects the option to share their location. |
| Precondition |	Passenger is authenticated, associated with the selected ride and has granted the necessary location permission. |
| Behaviour |	The system shall obtain or accept the passenger's location and make it available to the associated driver. |
| Output/effect |	The driver shall be able to view the shared passenger location. |
| Exception |	If location permission is denied or location information cannot be obtained, the system shall notify the passenger and allow another location-sharing method, if supported. |

Source: SH-02 CR-07.

**Clarification required:** SH-02 described sending location details through text messages. Confirm whether the intended system must provide GPS-based location sharing, manually entered locations, or both.

**FR-06: Agree on transportation costs**
**Rewritten requirement:**

The system shall allow a driver to propose a transportation cost for a ride and allow the associated passenger to accept or reject the proposed cost before departure.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver submits a proposed transportation cost. |
| Precondition |	A ride has been created and a passenger has expressed interest in joining it. |
| Behaviour |	The system shall display the proposed cost and allow the passenger to accept or reject it. |
| Output/effect |	The system shall record the cost agreement status and make it visible to both parties. |
| Exception |	If the passenger rejects the proposed cost or no agreement is reached, the system shall indicate that the cost remains unconfirmed. |

Source: SH-01 CR-12; SH-02 CR-11.

**FR-07: Display vehicle registration numbers**
**Rewritten requirement:**

The system shall display the registration number associated with a driver's vehicle on the ride details screen before the passenger confirms a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger opens the details of an available ride. |
| Precondition |	The ride has an associated vehicle registration number. |
| Behaviour |	The system shall retrieve and display the vehicle registration number. |
| Output/effect |	The passenger shall be able to view the registration number before confirming the seat request. |
| Exception |	If the registration number is unavailable, the system shall indicate that the vehicle identification information is incomplete and prevent the ride from being confirmed until the required information is provided. |

Source: SH-01 CR-13.

**FR-08: Display vehicle types**
**Rewritten requirement:**

The system shall display the type of vehicle associated with an available ride on the ride details screen before the passenger confirms a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger opens an available ride's details. |
| Precondition |	The ride has an associated vehicle type. |
| Behaviour |	The system shall retrieve and display the vehicle type. |
| Output/effect |	The passenger shall be able to identify the vehicle type before confirming a seat request. |
| Exception |	If vehicle type information is unavailable, the system shall display an appropriate information-unavailable message. |

Source: SH-01 CR-15.

**FR-09: Display driver and vehicle information**
**Rewritten requirement:**

The system shall display the driver's profile picture, vehicle registration number, vehicle colour and vehicle type on the ride details screen before the passenger confirms a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger opens the details of an available ride. |
| Precondition |	The ride is associated with a driver and a registered vehicle record. |
| Behaviour |	The system shall retrieve and display the available driver and vehicle information. |
| Output/effect |	The passenger shall be able to view the driver's profile picture and the specified vehicle information before confirming a seat request. |
| Exception |	If any required information is missing, the system shall identify the missing information and prevent confirmation until the required information is available. |

Source: SH-01 CR-10; CR-13–CR-16.

**Important:** FR-09 overlaps with FR-07, FR-08 and the later FR-14 and FR-15. For a final SRS, I recommend treating FR-09 as a parent requirement and retaining the individual requirements as its detailed, separately testable child requirements, rather than counting them as independent features.

**Should Have**

**FR-10: Coordinate departure times**
**Rewritten requirement:**

The system shall allow drivers and passengers associated with a ride to propose and agree on a departure time before the ride begins.

| Part |	Specification |
|------|----------------|
| Trigger |	A driver or passenger submits a proposed departure time. |
| Precondition |	A ride has been published and passengers have expressed interest. |
| Behaviour |	The system shall communicate the proposed departure time to the other associated party and allow confirmation or submission of an alternative time. |
| Output/effect |	The system shall display the agreed departure time to the driver and participating passengers. |
| Exception |	If no agreement is reached, the system shall indicate that the departure time remains unconfirmed. |

Source: SH-01 CR-03.

**FR-11: Support lecture-related travel schedules**
**Rewritten requirement:**

The system shall allow users to enter or select travel times corresponding to their lecture schedules when searching for or publishing rides.

|Part |	Specification |
|-----|---------------|
| Trigger |	A driver or passenger enters travel-schedule information. |
| Precondition |	The user is authenticated and has access to the ride-posting or searching function. |
| Behaviour |	The system shall accept the specified travel date and time and use them when identifying or publishing matching rides. |
| Output/effect |	The system shall display rides matching the specified travel schedule. |
| Exception |	If no rides match the specified schedule, the system shall display a no-matching-rides message. |

Source: SH-02 CR-01.

**Clarification required:** The interview supports lecture-related schedules but does not establish automatic access to university timetables. This version therefore uses manually entered or selected times.

**FR-12: Identify potential passengers**
**Rewritten requirement:**

The system shall allow a driver to view the identity and university affiliation information of passengers who have responded to the driver's ride offer, subject to the agreed passenger eligibility rules.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver opens the passenger responses associated with a ride. |
| Precondition |	At least one passenger has responded to the ride offer. |
| Behaviour |	The system shall retrieve and display the available identifying information for each responding passenger. |
| Output/effect |	The driver shall be able to view the list of responding passengers and their available identification information. |
| Exception |	If no passengers have responded, the system shall display an empty-response message. |

Source: SH-01 CR-09; SH-02 CR-09.

**Clarification required:** The original requirement does not establish which identity details should be displayed or whether passengers should be restricted to friends, classmates or friends of friends.

**FR-13: Identify pickup points using landmarks**
**Rewritten requirement:**

The system shall allow users to enter a recognised landmark as a pickup location when proposing a meeting point.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver or passenger enters a pickup location. |
| Precondition |	A ride exists and the user is authorised to propose a pickup point. |
| Behaviour |	The system shall accept and store the landmark entered as the proposed pickup location. |
| Output/effect |	The proposed landmark shall be displayed in the ride's pickup-point information. |
| Exception |	If the location cannot be accepted or is incomplete, the system shall request a valid location entry. |

Source: SH-01 CR-06.

**FR-14: Display vehicle colours**
**Rewritten requirement:**

The system shall display the registered colour of the vehicle associated with an available ride before a passenger confirms a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger opens the ride details. |
| Precondition |	The ride has an associated vehicle record containing its colour. |
| Behaviour |	The system shall retrieve and display the vehicle colour. |
| Output/effect |	The passenger shall be able to view the vehicle colour before confirming a seat request. |
| Exception |	If the colour is unavailable, the system shall indicate that the information is unavailable. |

Source: SH-01 CR-14.

**FR-15: Display drivers' profile pictures**
**Rewritten requirement:**

The system shall display the profile picture associated with a driver on the ride details screen before the passenger confirms a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger opens an available ride's details. |
| Precondition |	The driver has an associated profile picture. |
| Behaviour |	The system shall retrieve and display the driver's profile picture. |
| Output/effect |	The passenger shall be able to view the driver's profile picture. |
| Exception |	If the profile picture is unavailable, the system shall display an appropriate placeholder and indicate that the picture is unavailable. |

Source: SH-01 CR-16.

**FR-16: View driver reviews**
**Rewritten requirement:**

The system shall allow passengers to view submitted reviews associated with a driver before confirming a seat request.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger selects the driver's reviews option. |
| Precondition |	The driver has at least one submitted review. |
| Behaviour |	The system shall retrieve and display the reviews associated with the selected driver. |
| Output/effect |	The passenger shall be able to read the available driver reviews. |
| Exception |	If the driver has no reviews, the system shall display a message indicating that no reviews are available. |

Source: SH-01 CR-17.

**FR-17: Manage ride cancellations and alternative arrangements**
**Rewritten requirement:**

The system shall allow a passenger to cancel an accepted ride arrangement and record the cancellation status.

| Part |	Specification |
|------|----------------|
| Trigger |	Passenger selects the cancel-ride option. |
| Precondition |	The passenger has an accepted ride arrangement that has not yet started. |
| Behaviour |	The system shall update the passenger's ride status to cancelled and notify the associated driver. |
| Output/effect |	The system shall display the updated cancellation status and make the driver aware of the cancellation. |
| Exception |	If the ride has already started or cancellation is not permitted under the applicable rules, the system shall reject the request and display the reason. |

Source: SH-01 CR-05.

**Clarification required:** Finding an alternative ride is a separate function. The interviewee said she finds her own ride, not that she expects the application to find one automatically. I would not include automatic alternative-ride matching without further stakeholder confirmation.

**FR-18: Allow drivers to continue journeys after cancellations**
**Rewritten requirement:**

The system shall allow a driver to retain an active ride offer or proceed with the journey after a passenger cancels their participation, provided the driver has not cancelled the ride.

| Part |	Specification |
|------|----------------|
| Trigger |	A passenger cancels their participation in a ride. |
| Precondition |	The driver has an active ride and the journey has not been cancelled by the driver. |
| Behaviour |	The system shall update the affected passenger's status without automatically cancelling the driver's ride. |
| Output/effect |	The driver shall be able to view the updated ride status and continue with the journey. |
| Exception |	If the driver cancels the ride or the journey cannot proceed under the applicable rules, the system shall update the ride status and notify affected passengers. |

Source: SH-02 CR-05.

**Could Have**

**FR-19: Support different transportation options**

**Rewritten requirement:**

The system shall allow users to select a transportation option from the transport modes supported by the application when creating or searching for a journey.

| Part |	Specification |
|------|----------------|
| Trigger |	User selects the transportation option when creating or searching for a journey. |
| Precondition |	User is authenticated and the transportation-selection function is available. |
| Behaviour |	The system shall display the supported transportation options and allow the user to select one. |
| Output/effect |	The selected transportation option shall be associated with the journey or search request. |
| Exception |	If the selected option is not supported, the system shall notify the user and request another selection. |

Source: SH-01 CR-01.

**Clarification required:** The interview mentions bus, Bolt, bike and keke. The project sponsor must confirm whether all four modes are within the application's scope. Supporting them is not necessarily the same as facilitating shared rides for all of them.

**FR-20: Allow drivers to offer free or paid rides**
**Rewritten requirement:**

The system shall allow a driver to specify whether a published ride is free or paid when creating a ride offer.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver selects the ride-pricing option when creating a ride. |
| Precondition |	Driver is authenticated and has initiated the ride-posting process. |
| Behaviour |	The system shall allow the driver to select either free or paid and record the selected pricing category. |
| Output/effect |	The selected pricing category shall be displayed in the published ride details. |
| Exception |	If the driver does not select a pricing category, the system shall request the missing information before publishing the ride. |

Source: SH-02 CR-10.

**FR-21: Calculate distance-based fares**
**Rewritten requirement:**

The system shall calculate the proposed transportation fare using the distance between the vehicle's current location and the passenger's specified destination, based on an approved fare-calculation rule.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver requests a distance-based fare calculation. |
| Precondition |	The vehicle's current location, passenger's destination and approved fare-calculation rule are available. |
| Behaviour |	The system shall determine the relevant distance and apply the approved fare-calculation rule. |
| Output/effect |	The system shall display the calculated proposed fare to the driver for review and communication to the passenger. |
| Exception |	If location information or the approved fare-calculation rule is unavailable, the system shall not generate a calculated fare and shall notify the driver. |

Source: SH-02 CR-10.

**Important clarification:** The interview identifies distance as a basis for charging but does not provide a rate per kilometre, minimum fare or other pricing formula. These must be agreed before this requirement can be fully verified.

**FR-22: Control passenger acceptance and available seats**
**Rewritten requirement:**

The system shall allow a driver to specify the number of available passenger seats and accept or reject passenger requests for those seats.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver creates a ride or receives a passenger request. |
| Precondition |	Driver is authenticated and has an active ride offer. |
| Behaviour |	The system shall allow the driver to specify available seats and accept or reject passenger requests, subject to the approved passenger eligibility rules. |
| Output/effect |	The system shall update the available-seat count and display the passenger request status. |
| Exception |	If a request exceeds the remaining available seats or violates the eligibility rules, the system shall prevent acceptance and notify the driver. |

Source: SH-02 CR-12.

**FR-23: Support flexible departure times**
**Rewritten requirement:**

The system shall allow a driver to specify a departure date and time of their choice when publishing a ride offer, rather than requiring the departure time to follow a fixed lecture schedule.

| Part |	Specification |
|------|----------------|
| Trigger |	Driver enters the departure details when creating a ride. |
| Precondition |	Driver is authenticated and has initiated the ride-posting process. |
| Behaviour |	The system shall accept a valid departure date and time specified by the driver. |
| Output/effect |	The selected departure date and time shall be displayed in the published ride details. |
| Exception |	If the departure date or time is invalid or does not satisfy the agreed scheduling rules, the system shall reject the entry and request correction. |

Source: SH-02 CR-08.

**Clarification required:** "Whenever I'm bored" does not establish a specific scheduling rule. The rewritten requirement represents the more general idea of driver-controlled departure times, which should be validated with SH-02.

**2. Non-Functional Requirements (NFR)**
Unlike functional requirements, quality requirements need measurable acceptance criteria.

I have separated each requirement into:
* Metric: What will be measured?
* Target: What level must be achieved?
* Measurement condition: Under what circumstances will it be tested?

**Must Have**

**NFR-01: Safety**
**Rewritten requirement:**

The system shall make the required driver and vehicle identification information available to passengers before they confirm a seat request.

| Element |	Specification |
|---------|---------------|
| Quality | attribute	Safety |
| Metric |	Percentage of eligible ride listings displaying all mandatory driver and vehicle identification fields. |
| Target value |	TARGET_TO_BE_AGREED |
| Measurement | condition	Test all eligible ride listings before seat confirmation and verify the presence of the required identification information. |

**Stakeholder authority (i):**
* Project sponsor/product owner.
* Passenger representatives.
* University transport or campus security representatives, where applicable.

**Evidence to bring (ii):**
**1.** SH-01's interview statement about feeling safe and trusting the driver.
**2.** SH-01's request for registration number, vehicle colour, vehicle type and driver profile picture.
**3.** SH-01's request for driver reviews.
**4.** Feedback from other potential passengers about the minimum information they need before accepting a ride.
**5.** Any applicable university transport or campus safety policies.

**Defensible suggested range (iii):**
Suggestion only
95%–100% of eligible ride listings should display all mandatory identification fields.

Reasoning: This is a safety-related information requirement. Missing identification information could prevent passengers from identifying the vehicle they intend to enter. The target should therefore be very high.

However, the product owner must agree on the acceptable threshold and what happens when a listing is incomplete.

**NFR-02: Trust**
**Rewritten requirement:**

The system shall make available the driver's verified identification information and submitted driving reviews, where available, before a passenger confirms a seat request.

| Element |	Specification |
|---------|---------------|
| Quality attribute |	Trust and transparency |
| Metric |	Percentage of eligible driver profiles for which the required identification and available review information can be successfully retrieved and displayed. |
| Target value |	TARGET_TO_BE_AGREED |
| Measurement | condition	Test a representative sample of driver profiles, including profiles with reviews and profiles without reviews, before seat confirmation. |

**Stakeholder authority (i):**
* Project sponsor/product owner.
* SH-01 as the passenger representative.
* Drivers, particularly regarding the accuracy and use of their information.

**Evidence to bring (ii):**
**1.** SH-01's exact statement: "They have to feel trustworthy and I have to feel safe."
**2.** SH-01's request for reviews from other people about the driver's driving quality.
**3.** The proposed driver-profile and review fields.
**4.** Feedback from passengers about which information helps them assess a driver.
**5.** Driver feedback concerning review accuracy and profile verification.

**Defensible suggested range (iii):**

90%–100% successful retrieval and display of the required information for eligible profiles.

Reasoning: A high availability rate is important because passengers depend on the information when making decisions. However, a driver with no submitted reviews should not automatically fail the requirement. The system should clearly show that no reviews are available.

**Important:** Displaying reviews does not prove that a driver is trustworthy. The application should present reviews as user feedback, not as a guarantee of safety.

**Should Have**

**NFR-03: Usability**
**Rewritten requirement:**

The system shall enable users to complete the ride-posting, ride-searching and ride-response tasks using the available interface without requiring assistance from another person.

| Element |	Specification |
|---------|---------------|
| Quality attribute |	Usability |
| Metric 1 |	Percentage of users who successfully complete each specified task without assistance. |
| Metric 2 |	Time taken to complete each specified task. |
| Target value |	TARGET_TO_BE_AGREED for both metrics. |
| Measurement | condition	Conduct usability tests with representative student drivers and passengers performing ride posting, ride searching and ride responding. |

**Stakeholder authority (i):**
* Project sponsor/product owner.
* Student representatives (SH-01 and SH-02).
* Usability testers or the project team responsible for interface evaluation.

**Evidence to bring (ii):**
**1.** SH-01's description of how she currently finds and shares rides.
**2.** SH-02's description of posting ride information through messages.
**3.** The proposed interface designs or prototypes.
**4.** Results from pilot usability tests.
**5.** Observations of users attempting to complete the three tasks.

**Defensible suggested ranges (iii):**
| Metric |	Suggested range |
|--------|------------------|
| Task completion rate |	85%–95% |
| Ride-search completion time |	30–90 seconds |
| Ride-posting completion time |	1–3 minutes |
| Ride-response completion time |	15–60 seconds |

These are proposed starting points for usability testing, not requirements established by the interviews.

Reasoning: Ride-sharing tasks should be relatively straightforward. However, users may need time to enter destinations, departure times and other information. Actual testing should determine realistic targets.

**NFR-04: Privacy**
**Rewritten requirement:**

The system shall restrict access to passengers' shared location information to the driver associated with the relevant ride and other users explicitly authorised to access that information.

| Element |	Specification |
|---------|---------------|
| Quality attribute |	Privacy and access control |
| Metric 1 |	Number of successful unauthorised attempts to access passenger location information. |
| Metric 2 |	Percentage of authorised location-access requests successfully processed. |
| Target value |	TARGET_TO_BE_AGREED for authorised access; zero successful unauthorised access attempts as the proposed security acceptance criterion. |
| Measurement condition |	Conduct access-control tests using authorised drivers, unrelated drivers, unrelated passengers and unauthenticated users attempting to access shared location information. |

**Stakeholder authority (i):**
* Project sponsor/product owner.
* Passengers who provide their location information.
* University data protection or information security representatives, where applicable.
* The development team's security specialist.

**Evidence to bring (ii):**
**1.** SH-02's interview statement about passengers sending their locations.
**2.** The proposed location-sharing workflow.
**3.** A list of user roles and their access permissions.
**4.** A data-flow diagram showing where location information is stored, transmitted and accessed.
**5.** Relevant data-protection requirements and security-testing results.

**Defensible suggested range (iii):**
| Metric |	Suggested range |
|--------|------------------|
| Successful unauthorised access |	0 successful attempts in the defined security test suite |
| Successful authorised access |	95%–100% |

**Reasoning:** Unauthorised access to passenger location information should not be accepted. At the same time, legitimate users should be able to access information they are authorised to see.

The zero-unauthorised-access target is a proposed security acceptance criterion, not evidence that every possible security vulnerability has been eliminated.

**3. Summary of targets requiring stakeholder approval**
Here is a consolidated record you can use during requirements validation.

| NFR |	Metric |	Requirement target |	Suggested range |
|-----|--------|---------------------|------------------|
| NFR-01 | Safety |	Complete driver/vehicle information displayed |	TARGET_TO_BE_AGREED	95%–100% |
| NFR-02 | Trust |	Required driver information successfully displayed |	TARGET_TO_BE_AGREED	90%–100% |
| NFR-03 | Usability |	Successful task completion |	TARGET_TO_BE_AGREED	85%–95% |
| NFR-03 | Usability |	Task completion time |	TARGET_TO_BE_AGREED	Task-specific ranges above |
| NFR-04 | Privacy |	Successful unauthorised access |	TARGET_TO_BE_AGREED	0 successful attempts in the defined test suite |
| NFR-04 | Privacy |	Successful authorised access |	TARGET_TO_BE_AGREED	95%–100% |

**4. Important corrections before finalising your SRS**
There are five things I would pay attention to.

1. **Avoid duplicated requirements.**

FR-09 overlaps with FR-07, FR-08, FR-14 and FR-15. You can retain FR-09 as a parent requirement, but do not count the same functionality twice when evaluating implementation.

2. **Do not confuse a feature with a quality attribute.**

For example:
* Displaying a driver's profile picture is a functional requirement.
* Ensuring that passengers can access the information before confirmation is a functional condition.
* Ensuring that the information is accurate and consistently available is a quality concern.

3. **Do not introduce unsupported functionality.**

GPS tracking, automatic timetable integration, automatic alternative-ride matching and driver identity verification have not been established by the original interviews. They require further stakeholder validation.

4. **Agree on measurable definitions.**

For example, before approving NFR-03, agree on what counts as successful task completion and whether the test includes first-time users.

5. **Record approval of targets.**

Do not replace TARGET_TO_BE_AGREED with my suggested numbers until the relevant stakeholder approves them.

**5. My recommendation for your requirements validation meeting**
I recommend taking these four questions to your project sponsor and stakeholders:
1. What information must passengers see before confirming a ride?
2. Should transportation costs be equally shared, distance-based, or determined by agreement between both parties?
3. Should drivers accept only familiar passengers, or should the application allow wider university-community matching?
4. What measurable usability, safety and privacy standards should the application meet?

These decisions will help you turn the candidate requirements into an approved, testable SRS.

**Final note:** The five-part functional structure and the measurable NFR structure above provide a basis for writing acceptance tests. They do not mean every underlying policy has already been approved. Keep unresolved decisions in your requirements validation and traceability records.


---

## Prompt #11
* **Date & Time:** 2026-12-29, 7:42 PM
* **Stage & Role:** Stage 8, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
>From this requirement set 
3.2 Functional Requirements

3.2.1 Must Have

**FR-01: Post available rides**

Statement: The system shall allow an authenticated driver to create and publish a ride offer by entering the destination, departure date and time, and available seats.
Source Trace: SH-02 CR-04

Part---Specification
* Trigger:	Driver selects the option to post a ride.
* Precondition:	Driver is authenticated and has access to the ride-posting function.
* Behaviour:	The system shall accept the destination, departure date, departure time and available-seat information and validate the required fields.
* Output / Effect:	A successfully submitted ride shall appear in the list of available rides with its details.
* Exception:	If mandatory information is missing or invalid, the system shall reject the submission and identify the fields requiring correction.

**FR-02: Search for available rides**

Statement: The system shall allow an authenticated passenger to search for available rides using a specified destination and travel date.
Source Trace: SH-01 CR-04; SH-02 CR-03

Part---Specification
* Trigger:	Passenger submits a ride-search request.
* Precondition:	Passenger is authenticated and the ride-search function is available.
* Behaviour:	The system shall compare the search criteria against published rides and identify matching available rides.
* Output / Effect:	The system shall display matching rides with their available ride details.
* Exception:	If no matching rides exist, the system shall display a message indicating that no available rides match the search criteria.

**FR-03: Respond to ride offers**

Statement: The system shall allow an authenticated passenger to submit a response to an available ride offer.
Source Trace: SH-02 CR-04

Part---Specification
* Trigger:	Passenger selects a published ride and submits a response.
* Precondition:	Passenger is authenticated and the selected ride is published and available.
* Behaviour:	The system shall record the passenger's response and associate it with the selected ride.
* Output / Effect:	The system shall display confirmation of the submitted response and make the response available to the driver.
* Exception:	If the ride is no longer available or the response cannot be submitted, the system shall notify the passenger and shall not record a successful response.

**FR-04: Agree on pickup points**

Statement: The system shall allow a driver and a passenger to propose and confirm a pickup point for a selected ride.
Source Trace: SH-01 CR-07; SH-02 CR-07

Part---Specification
* Trigger:	A driver or passenger submits a proposed pickup point for a ride.
* Precondition:	The ride exists and the driver and passenger are associated with the ride.
* Behaviour:	The system shall allow the proposed pickup point to be communicated to the other party and allow either party to confirm or propose an alternative.
* Output / Effect:	The system shall display the mutually confirmed pickup point to both parties.
* Exception:	If the parties have not agreed on a pickup point, the system shall indicate that the pickup point remains unconfirmed.

**FR-05: Share passenger locations**

Statement: The system shall allow an authenticated passenger to submit their current location to the driver associated with a selected ride for pickup coordination.
Source Trace: SH-02 CR-07

Part---Specification
* Trigger:	Passenger selects the option to share their location.
* Precondition:	Passenger is authenticated, associated with the selected ride and has granted the necessary location permission.
* Behaviour:	The system shall obtain or accept the passenger's location and make it available to the associated driver.
* Output / Effect:	The driver shall be able to view the shared passenger location.
* Exception:	If location permission is denied or location information cannot be obtained, the system shall notify the passenger and allow another location-sharing method, if supported.
* Clarification required: SH-02 described sending location details through text messages. Confirm whether the intended system must provide GPS-based location sharing, manually entered locations, or both.

**FR-06: Agree on transportation costs**

Statement: The system shall allow a driver to propose a transportation cost for a ride and allow the associated passenger to accept or reject the proposed cost before departure.
Source Trace: SH-01 CR-12; SH-02 CR-11

Part---Specification
* Trigger:	Driver submits a proposed transportation cost.
* Precondition:	A ride has been created and a passenger has expressed interest in joining it.
* Behaviour:	The system shall display the proposed cost and allow the passenger to accept or reject it.
* Output / Effect:	The system shall record the cost agreement status and make it visible to both parties.
* Exception:	If the passenger rejects the proposed cost or no agreement is reached, the system shall indicate that the cost remains unconfirmed.

**FR-09 (Parent Requirement): Display driver and vehicle information**

Statement: The system shall display the driver's profile picture, vehicle registration number, vehicle colour and vehicle type on the ride details screen before the passenger confirms a seat request.
Source Trace: SH-01 CR-10; CR-13–CR-16

Note: Parent requirement encompassing child requirements FR-07, FR-08, FR-14, and FR-15 (not double-counted in feature totals).

Part---Specification
* Trigger:	Passenger opens the details of an available ride.
* Precondition:	The ride is associated with a driver and a registered vehicle record.
* Behaviour:	The system shall retrieve and display the available driver and vehicle information.
* Output / Effect:	The passenger shall be able to view the driver's profile picture and the specified vehicle information before confirming a seat request.
* Exception:	If any required information is missing, the system shall identify the missing information and prevent confirmation until the required information is available.

**FR-07 (Child of FR-09): Display vehicle registration numbers**

Statement: The system shall display the registration number associated with a driver's vehicle on the ride details screen before the passenger confirms a seat request.
Source Trace: SH-01 CR-13

Part---Specification
* Trigger:	Passenger opens the details of an available ride.
* Precondition:	The ride has an associated vehicle registration number.
* Behaviour:	The system shall retrieve and display the vehicle registration number.
* Output / Effect:	The passenger shall be able to view the registration number before confirming the seat request.
* Exception:	If the registration number is unavailable, the system shall indicate that the vehicle identification information is incomplete and prevent the ride from being confirmed until the required information is provided.

**FR-08 (Child of FR-09): Display vehicle types**

Statement: The system shall display the type of vehicle associated with an available ride on the ride details screen before the passenger confirms a seat request.
Source Trace: SH-01 CR-15

Part---Specification
* Trigger:	Passenger opens an available ride's details.
* Precondition:	The ride has an associated vehicle type.
* Behaviour:	The system shall retrieve and display the vehicle type.
* Output / Effect:	The passenger shall be able to identify the vehicle type before confirming a seat request.
* Exception:	If vehicle type information is unavailable, the system shall display an appropriate information-unavailable message.

**3.2.2 Should Have**

**FR-10: Coordinate departure times**
Statement: The system shall allow drivers and passengers associated with a ride to propose and agree on a departure time before the ride begins.
Source Trace: SH-01 CR-03

Part---Specification
* Trigger:	A driver or passenger submits a proposed departure time.
* Precondition:	A ride has been published and passengers have expressed interest.
* Behaviour:	The system shall communicate the proposed departure time to the other associated party and allow confirmation or submission of an alternative time.
* Output / Effect:	The system shall display the agreed departure time to the driver and participating passengers.
* Exception:	If no agreement is reached, the system shall indicate that the departure time remains unconfirmed.

**FR-11: Support lecture-related travel schedules**

Statement: The system shall allow users to enter or select travel times corresponding to their lecture schedules when searching for or publishing rides.
Source Trace: SH-02 CR-01

Part---Specification
* Trigger:	A driver or passenger enters travel-schedule information.
* Precondition:	The user is authenticated and has access to the ride-posting or searching function.
* Behaviour:	The system shall accept the specified travel date and time and use them when identifying or publishing matching rides.
* Output / Effect:	The system shall display rides matching the specified travel schedule.
* Exception:	If no rides match the specified schedule, the system shall display a no-matching-rides message.
* Clarification required: The interview supports lecture-related schedules but does not establish automatic access to university timetables. This version therefore uses manually entered or selected times.

**FR-12: Identify potential passengers**

Statement: The system shall allow a driver to view the identity and university affiliation information of passengers who have responded to the driver's ride offer, subject to the agreed passenger eligibility rules.
Source Trace: SH-01 CR-09; SH-02 CR-09

Part---Specification
* Trigger:	Driver opens the passenger responses associated with a ride.
* Precondition:	At least one passenger has responded to the ride offer.
* Behaviour:	The system shall retrieve and display the available identifying information for each responding passenger.
* Output / Effect:	The driver shall be able to view the list of responding passengers and their available identification information.
* Exception:	If no passengers have responded, the system shall display an empty-response message.
* Clarification required: The original requirement does not establish which identity details should be displayed or whether passengers should be restricted to friends, classmates or friends of friends.

**FR-13: Identify pickup points using landmarks**

Statement: The system shall allow users to enter a recognised landmark as a pickup location when proposing a meeting point.
Source Trace: SH-01 CR-06

Part---Specification
* Trigger:	Driver or passenger enters a pickup location.
* Precondition:	A ride exists and the user is authorised to propose a pickup point.
* Behaviour:	The system shall accept and store the landmark entered as the proposed pickup location.
* Output / Effect:	The proposed landmark shall be displayed in the ride's pickup-point information.
* Exception:	If the location cannot be accepted or is incomplete, the system shall request a valid location entry.

**FR-14 (Child of FR-09): Display vehicle colours**

Statement: The system shall display the registered colour of the vehicle associated with an available ride before a passenger confirms a seat request.
Source Trace: SH-01 CR-14

Part---Specification
* Trigger:	Passenger opens the ride details.
* Precondition:	The ride has an associated vehicle record containing its colour.
* Behaviour:	The system shall retrieve and display the vehicle colour.
* Output / Effect:	The passenger shall be able to view the vehicle colour before confirming a seat request.
* Exception:	If the colour is unavailable, the system shall indicate that the information is unavailable.

**FR-15 (Child of FR-09): Display drivers' profile pictures**

Statement: The system shall display the profile picture associated with a driver on the ride details screen before the passenger confirms a seat request.
Source Trace: SH-01 CR-16

Part---Specification
* Trigger:	Passenger opens an available ride's details.
* Precondition:	The driver has an associated profile picture.
* Behaviour:	The system shall retrieve and display the driver's profile picture.
* Output / Effect:	The passenger shall be able to view the driver's profile picture.
* Exception:	If the profile picture is unavailable, the system shall display an appropriate placeholder and indicate that the picture is unavailable.

**FR-16: View driver reviews**

Statement: The system shall allow passengers to view submitted reviews associated with a driver before confirming a seat request.
Source Trace: SH-01 CR-17

Part---Specification
* Trigger:	Passenger selects the driver's reviews option.
* Precondition:	The driver has at least one submitted review.
* Behaviour:	The system shall retrieve and display the reviews associated with the selected driver.
* Output / Effect:	The passenger shall be able to read the available driver reviews.
* Exception:	If the driver has no reviews, the system shall display a message indicating that no reviews are available.

**FR-17: Manage ride cancellations and alternative arrangements**

Statement: The system shall allow a passenger to cancel an accepted ride arrangement and record the cancellation status.
Source Trace: SH-01 CR-05

Part---Specification
* Trigger:	Passenger selects the cancel-ride option.
* Precondition:	The passenger has an accepted ride arrangement that has not yet started.
* Behaviour:	The system shall update the passenger's ride status to cancelled and notify the associated driver.
* Output / Effect:	The system shall display the updated cancellation status and make the driver aware of the cancellation.
* Exception:	If the ride has already started or cancellation is not permitted under the applicable rules, the system shall reject the request and display the reason.
* Clarification: required: Finding an alternative ride is a separate function. The interviewee indicated she finds her own ride, so automatic alternative-ride matching is excluded pending further stakeholder confirmation.

**FR-18: Allow drivers to continue journeys after cancellations**

Statement: The system shall allow a driver to retain an active ride offer or proceed with the journey after a passenger cancels their participation, provided the driver has not cancelled the ride.
Source Trace: SH-02 CR-05

Part---Specification
* Trigger:	A passenger cancels their participation in a ride.
* Precondition:	The driver has an active ride and the journey has not been cancelled by the driver.
* Behaviour:	The system shall update the affected passenger's status without automatically cancelling the driver's ride.
* Output / Effect:	The driver shall be able to view the updated ride status and continue with the journey.
* Exception:	If the driver cancels the ride or the journey cannot proceed under the applicable rules, the system shall update the ride status and notify affected passengers.

3.2.3 Could Have

**FR-19: Support different transportation options**

Statement: The system shall allow users to select a transportation option from the transport modes supported by the application when creating or searching for a journey.
Source Trace: SH-01 CR-01

Part---Specification
* Trigger:	User selects the transportation option when creating or searching for a journey.
* Precondition:	User is authenticated and the transportation-selection function is available.
* Behaviour:	The system shall display the supported transportation options and allow the user to select one.
* Output / Effect:	The selected transportation option shall be associated with the journey or search request.
* Exception:	If the selected option is not supported, the system shall notify the user and request another selection.
* Clarification required: The interview mentions bus, Bolt, bike and keke. The project sponsor must confirm whether all four modes are within the application's scope.

**FR-20: Allow drivers to offer free or paid rides**

Statement: The system shall allow a driver to specify whether a published ride is free or paid when creating a ride offer.
Source Trace: SH-02 CR-10

Part---Specification
* Trigger:	Driver selects the ride-pricing option when creating a ride.
* Precondition:	Driver is authenticated and has initiated the ride-posting process.
* Behaviour:	The system shall allow the driver to select either free or paid and record the selected pricing category.
* Output / Effect:	The selected pricing category shall be displayed in the published ride details.
* Exception:	If the driver does not select a pricing category, the system shall request the missing information before publishing the ride.

**FR-21: Calculate distance-based fares**

Statement: The system shall calculate the proposed transportation fare using the distance between the vehicle's current location and the passenger's specified destination, based on an approved fare-calculation rule.
Source Trace: SH-02 CR-10

Part---Specification
* Trigger:	Driver requests a distance-based fare calculation.
* Precondition:	The vehicle's current location, passenger's destination and approved fare-calculation rule are available.
* Behaviour:	The system shall determine the relevant distance and apply the approved fare-calculation rule.
* Output / Effect:	The system shall display the calculated proposed fare to the driver for review and communication to the passenger.
* Exception:	If location information or the approved fare-calculation rule is unavailable, the system shall not generate a calculated fare and shall notify the driver.
* Clarification required: The interview identifies distance as a basis for charging but does not specify a rate per kilometre, minimum fare or pricing formula. These must be agreed before this requirement can be fully verified.

**FR-22: Control passenger acceptance and available seats**

Statement: The system shall allow a driver to specify the number of available passenger seats and accept or reject passenger requests for those seats.
Source Trace: SH-02 CR-12

Part---Specification
* Trigger:	Driver creates a ride or receives a passenger request.
* Precondition:	Driver is authenticated and has an active ride offer.
* Behaviour:	The system shall allow the driver to specify available seats and accept or reject passenger requests, subject to the approved passenger eligibility rules.
* Output / Effect:	The system shall update the available-seat count and display the passenger request status.
* Exception:	If a request exceeds the remaining available seats or violates the eligibility rules, the system shall prevent acceptance and notify the driver.

**FR-23: Support flexible departure times**

Statement: The system shall allow a driver to specify a departure date and time of their choice when publishing a ride offer, rather than requiring the departure time to follow a fixed lecture schedule.
Source Trace: SH-02 CR-08

Part---Specification
* Trigger:	Driver enters the departure details when creating a ride.
* Precondition:	Driver is authenticated and has initiated the ride-posting process.
* Behaviour:	The system shall accept a valid departure date and time specified by the driver.
* Output / Effect:	The selected departure date and time shall be displayed in the published ride details.
* Exception:	If the departure date or time is invalid or does not satisfy the agreed scheduling rules, the system shall reject the entry and request correction.
* Clarification required: "Whenever I'm bored" does not establish a specific scheduling rule. Validate this broader interpretation of driver-controlled departure times with SH-02.

3.4 Quality (Non-Functional) Requirements

**NFR-01: Safety (Must Have)**
* Statement: The system shall make the required driver and vehicle identification information available to passengers before they confirm a seat request.
* Source Trace: SH-01 CR-10, CR-13–CR-16

Element---Specification
Quality: Attribute	Safety
Metric:	Percentage of eligible ride listings displaying all mandatory driver and vehicle identification fields.
Target Value:	TARGET_TO_BE_AGREED
Measurement: Condition	Test all eligible ride listings before seat confirmation and verify the presence of the required identification information.

**NFR-02: Trust and Transparency (Must Have)**
* Statement: The system shall make available the driver's verified identification information and submitted driving reviews, where available, before a passenger confirms a seat request.
* Source Trace: SH-01 CR-10, CR-17

Element---Specification
Quality: Attribute	Trust and transparency
Metric:	Percentage of eligible driver profiles for which the required identification and available review information can be successfully retrieved and displayed.
Target Value:	TARGET_TO_BE_AGREED
Measurement: Condition	Test a representative sample of driver profiles, including profiles with reviews and profiles without reviews, before seat confirmation.

**NFR-03: Usability (Should Have)**
* Statement: The system shall enable users to complete the ride-posting, ride-searching and ride-response tasks using the available interface without requiring assistance from another person.
* Source Trace: SH-01; SH-02

Element	Specification
Quality---Attribute	Usability
Metric 1:	Percentage of users who successfully complete each specified task without assistance.
Metric 2:	Time taken to complete each specified task.
Target Value:	TARGET_TO_BE_AGREED (for both metrics)
Measurement: Condition	Conduct usability tests with representative student drivers and passengers performing ride posting, ride searching and ride responding.

**NFR-04: Privacy and Access Control (Should Have)**
* Statement: The system shall restrict access to passengers' shared location information to the driver associated with the relevant ride and other users explicitly authorised to access that information.
* Source Trace: SH-02 CR-07

Element	Specification
Quality Attribute---Privacy and access control
Metric 1:	Number of successful unauthorised attempts to access passenger location information.
Metric 2:	Percentage of authorised location-access requests successfully processed.
Target Value:	TARGET_TO_BE_AGREED (for both metrics)
Measurement Condition	Conduct access-control tests using authorised drivers, unrelated drivers, unrelated passengers and unauthenticated users attempting to access shared location information.

, produce:

(a) A use case for each major function: actor, precondition, main success scenario, at least two exception paths, postcondition.

(b) One concrete scenario – a real instance with real particulars – for the three most important use cases.

(c) A data model: entities, attributes, relationships, and for each attribute the requirement that justifies its existence.

(d) Three user stories with Given-When-Then acceptance criteria.

Cite the requirement ID behind every element. Anything you produce with no requirement behind it must be listed separately under "Elements with no requirement" – I will either find the requirement or delete the element.

**AI Response:**
># 3.5 Use Case Model, Scenarios, Data Model and User Stories

The following specification is derived from FR-01 to FR-23 and NFR-01 to NFR-04. Each use case, scenario detail, data attribute and acceptance criterion is linked to its supporting requirement ID.

**Traceability Note:** Where a requirement does not define a particular field, rule or system behaviour, it has been marked as requiring confirmation rather than treating it as an approved requirement. The concrete scenarios below are realistic illustrative instances with specific names, places and times; they are not claims about actual users or journeys.

---

## (a) Use Cases

### UC-01: Post an Available Ride

**Requirement Trace:** FR-01, FR-20, FR-22, FR-23.

**Primary Actor:** Driver

**Preconditions:**
1. The driver is authenticated. (FR-01)
2. The driver can access the ride-posting function. (FR-01)

**Main Success Scenario:**
1. The driver selects *Post a Ride*. (FR-01)
2. The system displays the ride-posting fields. (FR-01)
3. The driver enters the destination, departure date, departure time and available seats. (FR-01, FR-22, FR-23)
4. The driver selects whether the ride is free or paid. (FR-20)
5. The system validates the required information. (FR-01)
6. The system publishes the ride and displays it among available rides. (FR-01)

**Exception Paths:**
- **E1:** If mandatory ride information is missing or invalid, the system rejects the submission and identifies the fields requiring correction. (FR-01)
- **E2:** If the driver does not select a free or paid pricing category, the system requests the missing selection before publication. (FR-20)
- **E3:** If the departure date or time does not satisfy agreed scheduling rules, the system rejects the entry and requests correction. (FR-23)

**Postcondition:** A successfully submitted ride is published with its ride details. (FR-01, FR-20, FR-22, FR-23)

---

### UC-02: Search for Available Rides

**Requirement Trace:** FR-02, FR-11, FR-19.

**Primary Actor:** Passenger

**Preconditions:**
1. The passenger is authenticated. (FR-02)
2. The ride-search function is available. (FR-02)

**Main Success Scenario:**
1. The passenger opens the ride-search function. (FR-02)
2. The passenger enters a destination and travel date. (FR-02)
3. The passenger enters or selects a travel time corresponding to their schedule, where applicable. (FR-11)
4. The passenger selects a supported transportation option, where applicable. (FR-19)
5. The system compares the search criteria with published rides. (FR-02)
6. The system displays matching available rides. (FR-02, FR-11)

**Exception Paths:**
- **E1:** If no published ride matches the search criteria, the system displays a no-matching-rides message. (FR-02, FR-11)
- **E2:** If the selected transportation option is unsupported, the system notifies the passenger and requests another selection. (FR-19)

**Postcondition:** Matching available rides are displayed, or the system displays that no matching rides were found. (FR-02, FR-11, FR-19)

---

### UC-03: Respond to a Ride Offer

**Requirement Trace:** FR-03, FR-22.

**Primary Actor:** Passenger

**Supporting Actor:** Driver

**Preconditions:**
1. The passenger is authenticated. (FR-03)
2. The selected ride is published and available. (FR-03)

**Main Success Scenario:**
1. The passenger selects an available ride. (FR-03)
2. The passenger submits a response to the ride offer. (FR-03)
3. The system records the response against the selected ride. (FR-03)
4. The system confirms the response to the passenger. (FR-03)
5. The system makes the response available to the driver. (FR-03)
6. The driver reviews the response and accepts or rejects the passenger request, subject to available seats and eligibility rules. (FR-22)

**Exception Paths:**
- **E1:** If the ride is no longer available, the system notifies the passenger and does not record a successful response. (FR-03)
- **E2:** If the response cannot be submitted, the system notifies the passenger and does not display a successful submission. (FR-03)
- **E3:** If the request exceeds the remaining available seats or violates the approved eligibility rules, the system prevents the driver from accepting it. (FR-22)

**Postcondition:** The passenger's response is recorded and its status is available to the driver. If accepted, the system updates the available-seat count. (FR-03, FR-22)

---

### UC-04: Agree on a Pickup Point

**Requirement Trace:** FR-04, FR-13.

**Primary Actors:** Driver and Passenger

**Preconditions:**
1. The ride exists. (FR-04)
2. The driver and passenger are associated with the ride. (FR-04)

**Main Success Scenario:**
1. Either party proposes a pickup point. (FR-04)
2. The proposing party enters a location or recognised landmark. (FR-13)
3. The system communicates the proposed pickup point to the other party. (FR-04)
4. The other party confirms the point or proposes an alternative. (FR-04)
5. The parties agree on the pickup point. (FR-04)
6. The system displays the mutually confirmed point to both parties. (FR-04)

**Exception Paths:**
- **E1:** If the entered location is incomplete or cannot be accepted, the system requests a valid location entry. (FR-13)
- **E2:** If the parties do not agree, the system indicates that the pickup point remains unconfirmed. (FR-04)

**Postcondition:** A mutually confirmed pickup point is recorded and displayed to both parties, or the pickup point remains unconfirmed. (FR-04, FR-13)

---

### UC-05: Share a Passenger's Location

**Requirement Trace:** FR-05, NFR-04.

**Primary Actor:** Passenger

**Supporting Actor:** Associated Driver

**Preconditions:**
1. The passenger is authenticated and associated with the selected ride. (FR-05)
2. The passenger has granted the necessary location permission if GPS is used. (FR-05)

**Main Success Scenario:**
1. The passenger selects *Share Location*. (FR-05)
2. The system obtains or accepts the passenger's location. (FR-05)
3. The system makes the location available to the driver associated with the ride. (FR-05, NFR-04)
4. The associated driver views the shared location. (FR-05)

**Exception Paths:**
- **E1:** If location permission is denied, the system notifies the passenger. (FR-05)
- **E2:** If the location cannot be obtained, the system notifies the passenger and offers another supported sharing method, if available. (FR-05)
- **E3:** If an unrelated or unauthenticated user attempts to access the location, the system denies access. (NFR-04)

**Postcondition:** The shared location is available to authorised users associated with the ride only. (FR-05, NFR-04)

---

### UC-06: Agree on Transportation Costs

**Requirement Trace:** FR-06, FR-20, FR-21.

**Primary Actors:** Driver and Passenger

**Preconditions:**
1. A ride has been created. (FR-06)
2. A passenger has expressed interest in joining the ride. (FR-06)

**Main Success Scenario:**
1. The driver enters a proposed transportation cost. (FR-06)
2. The system displays the proposed cost to the passenger. (FR-06)
3. The passenger accepts the proposed cost. (FR-06)
4. The system records the cost agreement status. (FR-06)
5. The system makes the agreed status visible to both parties. (FR-06)

**Exception Paths:**
- **E1:** If the passenger rejects the proposed cost, the system records that the cost has not been agreed. (FR-06)
- **E2:** If no agreement is reached before departure, the system continues to display the cost as unconfirmed. (FR-06)
- **E3:** If a distance-based fare is requested but the location information or approved fare rule is unavailable, the system does not generate a calculated fare. (FR-21)

**Postcondition:** The transportation cost is recorded as agreed or remains unconfirmed. (FR-06)

---

### UC-07: View Driver and Vehicle Information

**Requirement Trace:** FR-07, FR-08, FR-09, FR-14, FR-15, NFR-01, NFR-02.

**Primary Actor:** Passenger

**Precondition:** The passenger opens the details of an available ride. (FR-09)

**Main Success Scenario:**
1. The passenger opens the ride details. (FR-09)
2. The system retrieves the driver's profile picture. (FR-09, FR-15)
3. The system retrieves the vehicle registration number. (FR-07)
4. The system retrieves the vehicle type. (FR-08)
5. The system retrieves the vehicle colour. (FR-14)
6. The system displays the available driver and vehicle information before the passenger confirms a seat request. (FR-09, NFR-01)

**Exception Paths:**
- **E1:** If the registration number is unavailable, the system identifies the missing vehicle information and prevents confirmation until the required information is supplied. (FR-07)
- **E2:** If the vehicle type or colour is unavailable, the system displays an information-unavailable message. (FR-08, FR-14)
- **E3:** If the driver's profile picture is unavailable, the system displays a placeholder and indicates that the picture is unavailable. (FR-15)

**Postcondition:** The passenger has access to the available driver and vehicle identification information before confirming a seat request. (FR-09, NFR-01, NFR-02)

---

### UC-08: View Driver Reviews

**Requirement Trace:** FR-16, NFR-02.

**Primary Actor:** Passenger

**Precondition:** The passenger has opened the selected driver's information or ride details. (FR-16)

**Main Success Scenario:**
1. The passenger selects the driver's reviews option. (FR-16)
2. The system retrieves the reviews associated with the driver. (FR-16)
3. The system displays the available reviews. (FR-16, NFR-02)

**Exception Paths:**
- **E1:** If the driver has no submitted reviews, the system displays a message indicating that no reviews are available. (FR-16)
- **E2:** If the reviews cannot be retrieved, the system informs the passenger that the reviews are temporarily unavailable. (FR-16)

**Postcondition:** The passenger can view the available reviews or is informed that none are available. (FR-16, NFR-02)

---

### UC-09: Identify Potential Passengers

**Requirement Trace:** FR-12.

**Primary Actor:** Driver

**Precondition:** At least one passenger has responded to the driver's ride offer. (FR-12)

**Main Success Scenario:**
1. The driver opens the passenger responses for a ride. (FR-12)
2. The system retrieves the responding passengers' available identification and university-affiliation information. (FR-12)
3. The system displays the responding passengers and their available information to the driver. (FR-12)

**Exception Paths:**
- **E1:** If no passenger has responded, the system displays an empty-response message. (FR-12)
- **E2:** If identifying information is unavailable for a responding passenger, the system indicates that the information is unavailable. (FR-12)

**Postcondition:** The driver can view the available identification information for responding passengers. (FR-12)

---

### UC-10: Coordinate Departure Times

**Requirement Trace:** FR-10, FR-11, FR-23.

**Primary Actors:** Driver and Passenger

**Preconditions:**
1. A ride has been published. (FR-10)
2. A passenger has expressed interest in the ride. (FR-10)

**Main Success Scenario:**
1. The driver or passenger proposes a departure time. (FR-10)
2. The system communicates the proposed time to the other party. (FR-10)
3. The other party confirms the time or proposes an alternative. (FR-10)
4. The parties agree on a departure time. (FR-10)
5. The system displays the agreed time to the driver and participating passengers. (FR-10)

**Exception Paths:**
- **E1:** If no agreement is reached, the system indicates that the departure time remains unconfirmed. (FR-10)
- **E2:** If the entered date or time is invalid or violates the agreed scheduling rules, the system rejects it and requests correction. (FR-23)

**Postcondition:** The agreed departure time is displayed, or the departure time remains unconfirmed. (FR-10, FR-23)

---

### UC-11: Cancel a Passenger's Ride Arrangement

**Requirement Trace:** FR-17, FR-18.

**Primary Actor:** Passenger

**Supporting Actor:** Driver

**Precondition:** The passenger has an accepted ride arrangement that has not yet started. (FR-17)

**Main Success Scenario:**
1. The passenger selects the cancel-ride option. (FR-17)
2. The system updates the passenger's ride status to cancelled. (FR-17)
3. The system notifies the associated driver. (FR-17)
4. The system retains the driver's active ride offer unless the driver cancels it. (FR-18)
5. The driver views the updated ride status and can continue with the journey. (FR-18)

**Exception Paths:**
- **E1:** If the ride has already started, the system rejects the cancellation request and displays the reason. (FR-17)
- **E2:** If cancellation is not permitted under the applicable rules, the system rejects the request and displays the reason. (FR-17)
- **E3:** If the driver cancels the ride, the system updates the ride status and notifies affected passengers. (FR-18)

**Postcondition:** The passenger's cancellation is recorded and the driver is notified; the driver's ride remains active unless the driver cancels it. (FR-17, FR-18)

---

### UC-12: Select a Transportation Option

**Requirement Trace:** FR-19.

**Primary Actor:** User (Driver or Passenger)

**Precondition:** The user is authenticated and the transportation-selection function is available. (FR-19)

**Main Success Scenario:**
1. The user starts creating a ride or searching for a journey. (FR-19)
2. The system displays the transportation options supported by the application. (FR-19)
3. The user selects an option. (FR-19)
4. The system associates the selected option with the ride or search request. (FR-19)

**Exception Paths:**
- **E1:** If the selected option is unsupported, the system notifies the user. (FR-19)
- **E2:** If the user does not select an option where one is required, the system requests a selection. (FR-19)

**Postcondition:** The selected transportation option is associated with the ride or search request. (FR-19)

---

### UC-13: Calculate a Distance-Based Fare

**Requirement Trace:** FR-21.

**Primary Actor:** Driver

**Preconditions:**
1. The driver has initiated a distance-based fare calculation. (FR-21)
2. The vehicle's current location, passenger's destination and approved fare-calculation rule are available. (FR-21)

**Main Success Scenario:**
1. The driver requests a distance-based fare calculation. (FR-21)
2. The system determines the relevant distance between the vehicle's current location and the passenger's destination. (FR-21)
3. The system applies the approved fare-calculation rule. (FR-21)
4. The system displays the proposed fare to the driver. (FR-21)

**Exception Paths:**
- **E1:** If the vehicle's current location is unavailable, the system does not calculate the fare and notifies the driver. (FR-21)
- **E2:** If the passenger's destination is unavailable, the system does not calculate the fare and notifies the driver. (FR-21)
- **E3:** If the approved fare-calculation rule is unavailable, the system does not generate a calculated fare. (FR-21)

**Postcondition:** A proposed fare is displayed to the driver, or the system reports why it could not calculate one. (FR-21)

---

### UC-14: Manage Passenger Seats and Requests

**Requirement Trace:** FR-22.

**Primary Actor:** Driver

**Supporting Actor:** Passenger

**Preconditions:**
1. The driver is authenticated. (FR-22)
2. The driver has an active ride offer. (FR-22)

**Main Success Scenario:**
1. The driver specifies the number of available passenger seats. (FR-22)
2. A passenger submits a request to join the ride. (FR-03, FR-22)
3. The driver reviews the request. (FR-22)
4. The driver accepts or rejects the request. (FR-22)
5. If accepted, the system updates the available-seat count. (FR-22)
6. The system displays the passenger's request status. (FR-22)

**Exception Paths:**
- **E1:** If the request exceeds the remaining available seats, the system prevents acceptance. (FR-22)
- **E2:** If the passenger violates the approved eligibility rules, the system prevents acceptance. (FR-22)

**Postcondition:** The passenger request has an updated status and the available-seat count reflects accepted requests. (FR-22)

---

## (b) Three Concrete Scenarios for the Most Important Use Cases

The three selected use cases are **posting a ride, searching for a ride and responding to a ride offer**. They form the basic sequence through which a driver makes a ride available and a passenger finds and requests it.

The particulars below are illustrative examples.

### Scenario 1: A Driver Posts an Available Ride

**Use Case:** UC-01 – Post an Available Ride

**Requirement Trace:** FR-01, FR-20, FR-22, FR-23.

| Field | Details |
|---|---|
| Driver | Chinedu Okafor, a student driver |
| Destination | University of Port Harcourt, Abuja Campus |
| Departure Date | 12 January 2027 |
| Departure Time | 7:30 a.m. |
| Available Seats | 3 |
| Pricing Category | Paid |

**Scenario Description:**

Chinedu logs into the ride-sharing application and selects *Post a Ride*. He enters University of Port Harcourt, Abuja Campus, as his destination and selects 12 January 2027 at 7:30 a.m. as his departure date and time. He indicates that three passenger seats are available and selects the paid-ride option.

The system validates the information and publishes the ride. The ride then appears in the available-rides list for passengers to find.

**Expected Result:** The ride is successfully published with its destination, departure date, departure time, available seats and paid-ride category. (FR-01, FR-20, FR-22, FR-23)

---

### Scenario 2: A Passenger Searches for an Available Ride

**Use Case:** UC-02 – Search for Available Rides

**Requirement Trace:** FR-02, FR-11, FR-19.

| Field | Details |
|---|---|
| Passenger | Amaka Eze, a student |
| Destination | University of Port Harcourt, Abuja Campus |
| Travel Date | 12 January 2027 |
| Preferred Travel Time | 7:30 a.m. |
| Transportation Option | Car ride, if supported by the application |

**Scenario Description:**

Amaka logs into the application and opens the ride-search function. She enters University of Port Harcourt, Abuja Campus, as her destination and selects 12 January 2027 as her travel date. She enters 7:30 a.m. as her preferred travel time and selects the supported car transportation option.

The system compares her search details with published ride offers. It finds Chinedu's ride, which matches her destination and travel date, and displays the available ride details.

**Expected Result:** Chinedu's ride appears in Amaka's search results because it matches the specified destination and date. (FR-02, FR-11, FR-19)

---

### Scenario 3: A Passenger Responds to a Ride Offer

**Use Case:** UC-03 – Respond to a Ride Offer

**Requirement Trace:** FR-03, FR-06, FR-09, FR-22.

| Field | Details |
|---|---|
| Passenger | Amaka Eze |
| Driver | Chinedu Okafor |
| Selected Ride | Chinedu's ride to University of Port Harcourt, Abuja Campus |
| Departure Date | 12 January 2027 |
| Departure Time | 7:30 a.m. |

**Scenario Description:**

After finding Chinedu's ride, Amaka opens the ride details. She views the driver's profile picture, vehicle registration number, vehicle type and vehicle colour before confirming her seat request.

Amaka submits a response indicating that she wants to join the ride. The system records her response and makes it available to Chinedu.

Chinedu reviews the request and accepts it because a seat is available and the request satisfies the applicable eligibility rules. He proposes a transportation cost, which the system displays to Amaka. Amaka accepts the proposed cost, and the system records the cost agreement.

**Expected Result:** Amaka's response is recorded, Chinedu can view it, the passenger request is accepted, and the transportation cost is recorded as agreed. (FR-03, FR-06, FR-09, FR-22)

---

## (c) Data Model

The proposed data model identifies the main entities required to support the stated functional requirements. Each attribute is linked to the requirement that justifies it.

**Important:** An attribute is included only where a requirement supports its purpose. Where a technical identifier is needed to distinguish records but is not explicitly specified in the requirements, it is identified separately under *Elements with no requirement*.

### 1. User Entity

Stores information about people who use the application as drivers or passengers.

| Attribute | Description | Requirement Justification |
|---|---|---|
| UserID | Identifies each user record. | No explicit requirement; see Elements with no requirement. |
| UserRole | Identifies whether the user is acting as a driver or passenger. | FR-01, FR-02, FR-03 |
| AuthenticationStatus | Indicates whether the user is authenticated. | FR-01, FR-02, FR-03, FR-19, FR-22 |
| UniversityAffiliation | Stores the user's available university affiliation information. | FR-12 |
| ProfilePicture | Stores the driver's profile picture. | FR-09, FR-15 |

### 2. Vehicle Entity

Stores vehicle details associated with a driver and ride.

| Attribute | Description | Requirement Justification |
|---|---|---|
| VehicleID | Identifies each vehicle record. | No explicit requirement; see Elements with no requirement. |
| DriverID | Identifies the driver associated with the vehicle. | FR-09 |
| RegistrationNumber | Stores the vehicle registration number. | FR-07, FR-09, NFR-01 |
| VehicleType | Stores the type of vehicle. | FR-08, FR-09, NFR-01 |
| VehicleColour | Stores the registered vehicle colour. | FR-14, FR-09, NFR-01 |

### 3. Ride Entity

Stores information about rides published by drivers.

| Attribute | Description | Requirement Justification |
|---|---|---|
| RideID | Identifies each ride offer. | No explicit requirement; see Elements with no requirement. |
| DriverID | Identifies the driver who publishes the ride. | FR-01, FR-09 |
| Destination | Stores the intended ride destination. | FR-01, FR-02 |
| DepartureDate | Stores the planned departure date. | FR-01, FR-02, FR-11, FR-23 |
| DepartureTime | Stores the planned departure time. | FR-01, FR-10, FR-11, FR-23 |
| AvailableSeats | Stores the number of passenger seats available. | FR-01, FR-22 |
| PricingCategory | Indicates whether the ride is free or paid. | FR-20 |
| RideStatus | Indicates whether the ride is available, active or cancelled. | FR-03, FR-17, FR-18 |

### 4. Passenger Response Entity

Stores passenger responses to published ride offers.

| Attribute | Description | Requirement Justification |
|---|---|---|
| ResponseID | Identifies each passenger response. | No explicit requirement; see Elements with no requirement. |
| RideID | Identifies the ride being responded to. | FR-03 |
| PassengerID | Identifies the passenger submitting the response. | FR-03, FR-12 |
| ResponseStatus | Records the response or request status. | FR-03, FR-22 |
| CancellationStatus | Records whether the passenger has cancelled an accepted ride arrangement. | FR-17 |
| ResponseDateTime | Records when the response was submitted. | No explicit requirement; see Elements with no requirement. |

### 5. Pickup Point Entity

Stores proposed and confirmed pickup information.

| Attribute | Description | Requirement Justification |
|---|---|---|
| PickupPointID | Identifies each pickup-point record. | No explicit requirement; see Elements with no requirement. |
| RideID | Identifies the ride associated with the pickup point. | FR-04 |
| ProposedLocation | Stores the location proposed by the driver or passenger. | FR-04, FR-13 |
| Landmark | Stores a recognised landmark entered as the pickup location. | FR-13 |
| ConfirmationStatus | Indicates whether the pickup point has been mutually confirmed. | FR-04 |

### 6. Shared Location Entity

Stores location information submitted by passengers for pickup coordination.

| Attribute | Description | Requirement Justification |
|---|---|---|
| LocationID | Identifies each shared-location record. | No explicit requirement; see Elements with no requirement. |
| PassengerID | Identifies the passenger sharing the location. | FR-05 |
| RideID | Identifies the associated ride. | FR-05 |
| LocationDetails | Stores the passenger's submitted location information. | FR-05 |
| AuthorisedDriverID | Identifies the driver authorised to view the shared location. | FR-05, NFR-04 |

### 7. Cost Agreement Entity

Stores proposed transportation costs and passenger agreement.

| Attribute | Description | Requirement Justification |
|---|---|---|
| CostAgreementID | Identifies each cost-agreement record. | No explicit requirement; see Elements with no requirement. |
| RideID | Identifies the ride associated with the proposed cost. | FR-06 |
| DriverID | Identifies the driver proposing the cost. | FR-06 |
| PassengerID | Identifies the passenger responding to the proposed cost. | FR-06 |
| ProposedCost | Stores the transportation cost proposed by the driver. | FR-06 |
| AgreementStatus | Indicates whether the passenger accepted or rejected the proposed cost, or whether it remains unconfirmed. | FR-06 |

### 8. Driver Review Entity

Stores reviews associated with drivers.

| Attribute | Description | Requirement Justification |
|---|---|---|
| ReviewID | Identifies each review record. | No explicit requirement; see Elements with no requirement. |
| DriverID | Identifies the driver being reviewed. | FR-16 |
| ReviewContent | Stores the submitted review. | FR-16 |
| ReviewAvailability | Indicates whether reviews are available for display. | FR-16, NFR-02 |

### 9. Transportation Option Entity

Stores the transportation options supported by the application.

| Attribute | Description | Requirement Justification |
|---|---|---|
| TransportOptionID | Identifies each transportation option. | No explicit requirement; see Elements with no requirement. |
| TransportOptionName | Stores the name of the selected transportation option. | FR-19 |

### 10. Fare Calculation Entity

Stores information used to calculate a distance-based proposed fare.

| Attribute | Description | Requirement Justification |
|---|---|---|
| FareCalculationID | Identifies each fare-calculation record. | No explicit requirement; see Elements with no requirement. |
| RideID | Identifies the ride associated with the calculation. | FR-21 |
| VehicleCurrentLocation | Stores the vehicle's current location used in the calculation. | FR-21 |
| PassengerDestination | Stores the passenger's specified destination. | FR-21 |
| RelevantDistance | Stores the distance determined by the system. | FR-21 |
| CalculatedFare | Stores the calculated proposed fare. | FR-21 |
| FareCalculationRule | Identifies the approved rule applied to calculate the fare. | FR-21 |

### Relationships Between Entities

The following Entity Relationship Diagram (ERD) illustrates the proposed relationships between the entities.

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

**Relationship Explanations:**

1. One driver can publish many rides. (FR-01)
2. A user acting as a driver can be associated with a vehicle record. (FR-09)
3. One ride can receive many passenger responses. (FR-03)
4. One passenger can submit responses to different rides. (FR-03)
5. One ride can have proposed pickup-point records before a point is confirmed. (FR-04)
6. A passenger can share location information for an associated ride. (FR-05)
7. A ride can have cost-agreement records involving its driver and interested passengers. (FR-06)
8. A driver can have multiple submitted reviews. (FR-16)
9. A ride or search request can be associated with a transportation option. (FR-19)
10. A ride can have a distance-based fare calculation. (FR-21)

**Data-Model Qualification:** The relationship cardinalities and separate record structures above are proposed modelling choices. The requirements establish the information and functions, but do not specify database cardinalities, table structures or whether a driver can have multiple vehicles. These details should be validated during detailed system design.

---

## (d) Three User Stories with Given-When-Then Acceptance Criteria

### User Story 1: Posting an Available Ride

**Requirement Trace:** FR-01, FR-20, FR-22, FR-23.

**User Story:**

As a student driver, I want to publish a ride with my destination, departure date, departure time, available seats and pricing category so that interested passengers can find and respond to my ride.

**Acceptance Criteria:**

**1. Successful ride publication**

- **Given** that the driver is authenticated,
- **When** the driver enters a valid destination, departure date, departure time and available-seat count and submits the ride,
- **Then** the system shall publish the ride and display its details in the available-rides list. (FR-01)

**2. Pricing category selection**

- **Given** that the driver is creating a ride,
- **When** the driver selects either the free or paid pricing category,
- **Then** the system shall record and display the selected category in the ride details. (FR-20)

**3. Missing mandatory information**

- **Given** that the driver has not entered all mandatory ride information,
- **When** the driver attempts to publish the ride,
- **Then** the system shall reject the submission and identify the fields requiring correction. (FR-01)

---

### User Story 2: Searching for Available Rides

**Requirement Trace:** FR-02, FR-11, FR-19.

**User Story:**

As a student passenger, I want to search for rides using my destination, travel date, preferred travel time and supported transportation option so that I can identify rides that match my travel requirements.

**Acceptance Criteria:**

**1. Searching for rides**

- **Given** that the passenger is authenticated,
- **When** the passenger enters a destination and travel date and submits a search,
- **Then** the system shall display published rides matching the specified criteria. (FR-02)

**2. Using preferred travel time**

- **Given** that the passenger enters or selects a travel time,
- **When** the passenger submits the search,
- **Then** the system shall use the specified travel time when identifying matching rides. (FR-11)

**3. No matching rides**

- **Given** that no published rides match the passenger's search criteria,
- **When** the search is completed,
- **Then** the system shall display a message indicating that no matching rides are available. (FR-02)

**4. Unsupported transportation option**

- **Given** that the passenger selects a transportation option,
- **When** the selected option is not supported by the application,
- **Then** the system shall notify the passenger and request another selection. (FR-19)

---

### User Story 3: Responding to a Ride Offer

**Requirement Trace:** FR-03, FR-06, FR-09, FR-22.

**User Story:**

As a student passenger, I want to view the available ride and driver information, submit a request to join the ride and agree on the transportation cost so that I can arrange my journey with the driver.

**Acceptance Criteria:**

**1. Responding to a ride offer**

- **Given** that the passenger is authenticated and has selected an available ride,
- **When** the passenger submits a response to the ride offer,
- **Then** the system shall record the response and make it available to the driver. (FR-03)

**2. Viewing driver and vehicle information**

- **Given** that the passenger opens the ride details,
- **When** the ride information is retrieved,
- **Then** the system shall display the available driver profile picture, vehicle registration number, vehicle type and vehicle colour before seat confirmation. (FR-09)

**3. Accepting a passenger request**

- **Given** that the driver has received a passenger request and has an available seat,
- **When** the driver accepts the request,
- **Then** the system shall update the passenger's request status and the available-seat count. (FR-22)

**4. Agreeing on transportation costs**

- **Given** that the driver has proposed a transportation cost,
- **When** the passenger accepts or rejects the proposed cost,
- **Then** the system shall record the cost agreement status and make it visible to both parties. (FR-06)

---

## Elements with No Requirement

The following elements were introduced to make the use cases and data model workable, but they are **not explicitly justified by the current requirement set**. They should either be supported by additional requirements or removed.

| No. | Element Introduced | Where It Appears | Why No Requirement Currently Supports It |
|---|---|---|---|
| 1 | UserID | User entity | The requirements do not explicitly specify a unique user identifier. |
| 2 | VehicleID | Vehicle entity | The requirements request vehicle information but do not specify a unique vehicle record identifier. |
| 3 | RideID | Ride entity and related entities | The requirements imply that rides must be distinguishable, but do not explicitly require a unique ride identifier. |
| 4 | ResponseID | Passenger response entity | No requirement specifies a unique identifier for each response. |
| 5 | ResponseDateTime | Passenger response entity | No requirement specifies that the time a passenger submits a response must be stored. |
| 6 | PickupPointID | Pickup point entity | No requirement specifies a unique pickup-point identifier. |
| 7 | LocationID | Shared location entity | No requirement specifies a unique shared-location identifier. |
| 8 | CostAgreementID | Cost agreement entity | No requirement specifies a unique cost-agreement identifier. |
| 9 | ReviewID | Driver review entity | No requirement specifies a unique review identifier. |
| 10 | TransportOptionID | Transportation option entity | No requirement specifies a unique transportation-option identifier. |
| 11 | FareCalculationID | Fare calculation entity | No requirement specifies a unique fare-calculation identifier. |
| 12 | RideStatus | Ride entity | The requirements refer to available and active rides and cancellation, but do not define a complete ride-status model or its permitted values. |
| 13 | UserRole | User entity | The system has driver and passenger actors, but the requirements do not explicitly specify a stored role attribute or role-management function. |
| 14 | ConfirmationStatus | Pickup point entity | FR-04 requires confirmation of a pickup point, but does not explicitly state that the status must be stored as a database attribute. |
| 15 | ReviewAvailability | Driver review entity | FR-16 requires the system to show a message when no reviews exist, but does not specify a separate availability attribute. |
| 16 | SearchRequest entity and its stored records | Search function | FR-02 and FR-11 require searching, but do not specify that searches must be saved as records. |
| 17 | Notifications as a separate entity | Response, cancellation and other use cases | FR-03, FR-17 and FR-18 require notifications or communication of information, but do not specify a notification-history database. |
| 18 | A separate driver-vehicle association | User and Vehicle entities | FR-09 refers to a vehicle associated with a driver, but does not define whether drivers can register multiple vehicles or how that association is maintained. |

---

## Additional Points Requiring Stakeholder Clarification

These are not necessarily unsupported additions; they are areas where the existing requirements need more detail.

| Issue | Relevant Requirement | Clarification Needed |
|---|---|---|
| Passenger identification | FR-12 | Which identity and university-affiliation fields should the driver see? |
| Location sharing | FR-05, NFR-04 | Should passengers share GPS locations, manually entered locations, or both? |
| Fare calculation | FR-21 | What distance source, fare rate and calculation formula should the system use? |
| Transport options | FR-19 | Are bus, Bolt, bike and keke all within the application scope? |
| Passenger eligibility | FR-12, FR-22 | Who qualifies to join a ride, and how will eligibility be checked? |
| Ride status | FR-17, FR-18 | What exact statuses should a ride and a passenger request have? |
| Driver and vehicle information | FR-07 to FR-09 | Must all identification fields be present before a ride can be published, or only before a passenger confirms a seat? |
| Cost sharing | FR-06 | Does the system need to calculate equal cost-sharing between passengers, as originally mentioned in SH-01 CR-11, or only record a driver's proposed cost? |

### Important Requirement Gap

SH-01 CR-11 specifically mentioned dividing shared transport costs equally by the number of passengers. The current FR-06 only covers a driver proposing a cost and a passenger accepting or rejecting it.

Therefore, the data model and user stories above do not claim that automatic equal cost-sharing has been implemented. That functionality would need an additional or revised requirement.

---

## Overall Summary

The use cases cover the major functions in the supplied requirement set, the three scenarios demonstrate the main ride-sharing workflow, the data model identifies the information needed to support those functions, and the user stories provide testable acceptance criteria.

The elements listed separately should be reviewed before the requirements and data model are treated as final.

---

## Prompt #12
* **Date & Time:** 2026-12-31, 3:44 PM
* **Stage & Role:** Stage 11, Specification Editor
* **Group Member:** Fortune Denis-Egbe
* **AI Tool Used:** ChatGPT
* **Status:**

**Prompt Issued:**
>Assemble my Software Requirements Specification following the structure of ISO/IEC/IEEE 29148. Here is all my material: 

NileCars - Campus & Daily Commuter Shared-Ride Coordination System.

1.2 Scope

1.2.1 Problem Framing

Nile University of Nigeria is a private university in Abuja whose students and staff commute daily along fixed routes between surrounding residential districts and the campus. Currently, commuters rely on informal word-of-mouth and messaging channels to coordinate shared rides, resulting in unconfirmed identities, buried messages, double bookings, high commercial transport expenses, and empty seats in private vehicles.

Students and staff at Nile University of Nigeria who commute along fixed routes between residential districts and campus experience coordination failures-including unconfirmed identities, buried messages, and double bookings-when arranging shared riders informally. Consequently, commuters face high commercial transport costs while available seats in private vehicles go unused.

1.2.2 Business Goals & Verification Criteria
Reduce commuter transport expenditure: Lower the out-of-pocket daily transport costs paid by students and staff using shared rides.

Verification: Compare average daily or monthly commute costs reported by participating students and staff against baseline commercial transport costs before the change is introduced.
Increase vehicle seat occupancy: Make better use of available seats in private vehicles traveling among campus commute routes.

Verification: Measure the average number of occupied seats per private commute trip along fixed routes compared to baseline seat occupancy.
Improve ride coordination reliability: Reduce coordination errors such as double bookings and buried or missed ride arrangements.

Verification: Track the rate of scheduling conflicts, double bookings, and unfulfilled ride arrangements against current informal coordination baselines.
Strengthen identity and safety assurance: Ensure commuter identities are confirmed prior to travel according to stakeholder-agreed rules.

Verification: Track the proportion of trips taken with confirmed participant identity against baseline informal coordination.

Constraints:
Remote-first student group workflow for SEN 207 (2026/2027).
Strict adherence to ISO/IEC/IEEE 29148 requirements structure and traceability.
No invented numbers or targets—use TARGET_TO_BE_AGREED or mark unconfirmed items as "GAP - not yet elicited" until confirmed with stakeholders.

 Stakeholder Role	Category	Wants / Needs	Fears / Risks	Unique Requirement Supplied	Reachable (YES/NO)
Undergraduate Commuter Rider (SH-01)	User	Affordable, predictable seat to campus	Being stranded or riding with unverified drivers	View verified driver status and remaining seats	YES
Private Car Driver (SH-02)	User	Offset high commute/fuel expenses by sharing rides	Liability and Accidents		YES

Extracted Data Items

| Data Item | Source Document | Notes |
| :--- | :--- | :--- |
| Matric / Staff ID Number | DOC-03 | Used to verify university affiliation |
| Lecture Block Start/End Time | DOC-01 | Informs peak morning/evening commute windows |
| Vehicle Parking Permit Status | DOC-02 | Confirms whether a car is cleared for campus entry |

 ---
Provisional MoSCoW Prioritization

### 4.1 Must / Should / Could / Won't Table

#### Must Have
| Requirement | Reason |
| :--- | :--- |
| SH-01 CR-04 – Find and share rides. | Core purpose of the application. |
| SH-02 CR-04 – Drivers publish ride availability and receive responses. | Essential for connecting drivers and passengers. |
| SH-01 CR-07 – Agree on meeting points. | Needed to coordinate a journey. |
| SH-02 CR-07 – Share passenger locations. | Supports pickup coordination. |
| SH-01 CR-11 – Calculate shared costs. | Supports the stated cost-sharing purpose, subject to pricing-policy agreement. |
| SH-02 CR-11 – Agree on costs before departure. | Prevents uncertainty about payment arrangements. |
| SH-01 CR-13 – Display vehicle registration number. | Supports vehicle identification. |
| SH-01 CR-15 – Display vehicle type. | Helps passengers identify their intended vehicle. |
| SH-01 CR-10 – Support passenger trust and safety. | Important for a system involving shared journeys. |

#### Should Have
| Requirement | Reason |
| :--- | :--- |
| SH-01 CR-01 – Different transportation options. | Useful, but depends on the agreed project scope. |
| SH-01 CR-03 – Coordinate departure times. | Improves journey coordination. |
| SH-01 CR-05 – Handle ride cancellations. | Improves reliability. |
| SH-01 CR-09 – Identify other passengers. | Helps users make informed matching decisions. |
| SH-01 CR-14 – Display vehicle colour. | Provides additional vehicle identification. |
| SH-01 CR-16 – Display driver's profile picture. | Supports identification and confidence. |
| SH-01 CR-17 – Display driver reviews. | Helps passengers evaluate drivers. |
| SH-02 CR-01 – Support lecture-related schedules. | Useful for the university commuting context. |
| SH-02 CR-05 – Allow drivers to continue independently after cancellations. | Supports driver flexibility. |
| SH-02 CR-09 – Restrict passengers to known contacts. | Important to the interviewed driver's preferred operating policy, but requires scope agreement. |

#### Could Have
| Requirement | Reason |
| :--- | :--- |
| SH-01 CR-06 – Identify pickup points using landmarks. | An additional location-identification option. |
| SH-01 CR-12 – Flexible cost communication arrangements. | Could improve communication, although agreement itself should be retained. |
| SH-02 CR-03 – Support sharing rides with familiar campus contacts. | Useful enhancement, overlapping with SH-01 CR-04. |
| SH-02 CR-08 – Flexible driver-determined departures. | Could accommodate non-routine journeys. |
| SH-02 CR-10 – Free rides and distance-based charging. | Depends on the final pricing policy. |
| SH-02 CR-12 – Driver control over seat availability. | Useful additional control, subject to the passenger eligibility policy. |

#### Won't Have (for the current scope)
| Candidate | Reason |
| :--- | :--- |
| SH-01 CR-02 – Manage traffic difficulties. | The interview establishes traffic as a problem, but does not establish a specific solution. |
| SH-02 CR-02 – Manage traffic and fuel costs. | Requires further investigation before a system capability can be defined. |
| SH-02 CR-06 – Maitama route identification. | A particular origin location is not necessarily a general system requirement. |
| SH-01 CR-08 – "It depends." | Too vague to prioritise as a requirement. |
| SH-02 CR-08 – "Whenever I'm bored." | Personal behaviour rather than an established system need. |

Functional Requirements

### 3.2.1 Must Have

#### FR-01: Post available rides
* *Statement:* The system shall allow an authenticated driver to create and publish a ride offer by entering the destination, departure date and time, and available seats.
* *Source Trace:* SH-02 CR-04

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver selects the option to post a ride. |
| *Precondition* | Driver is authenticated and has access to the ride-posting function. |
| *Behaviour* | The system shall accept the destination, departure date, departure time and available-seat information and validate the required fields. |
| *Output / Effect* | A successfully submitted ride shall appear in the list of available rides with its details. |
| *Exception* | If mandatory information is missing or invalid, the system shall reject the submission and identify the fields requiring correction. |

#### FR-02: Search for available rides
* *Statement:* The system shall allow an authenticated passenger to search for available rides using a specified destination and travel date.
* *Source Trace:* SH-01 CR-04; SH-02 CR-03

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger submits a ride-search request. |
| *Precondition* | Passenger is authenticated and the ride-search function is available. |
| *Behaviour* | The system shall compare the search criteria against published rides and identify matching available rides. |
| *Output / Effect* | The system shall display matching rides with their available ride details. |
| *Exception* | If no matching rides exist, the system shall display a message indicating that no available rides match the search criteria. |

#### FR-03: Respond to ride offers
* *Statement:* The system shall allow an authenticated passenger to submit a response to an available ride offer.
* *Source Trace:* SH-02 CR-04

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger selects a published ride and submits a response. |
| *Precondition* | Passenger is authenticated and the selected ride is published and available. |
| *Behaviour* | The system shall record the passenger's response and associate it with the selected ride. |
| *Output / Effect* | The system shall display confirmation of the submitted response and make the response available to the driver. |
| *Exception* | If the ride is no longer available or the response cannot be submitted, the system shall notify the passenger and shall not record a successful response. |

#### FR-04: Agree on pickup points
* *Statement:* The system shall allow a driver and a passenger to propose and confirm a pickup point for a selected ride.
* *Source Trace:* SH-01 CR-07; SH-02 CR-07

| Part | Specification |
| :--- | :--- |
| *Trigger* | A driver or passenger submits a proposed pickup point for a ride. |
| *Precondition* | The ride exists and the driver and passenger are associated with the ride. |
| *Behaviour* | The system shall allow the proposed pickup point to be communicated to the other party and allow either party to confirm or propose an alternative. |
| *Output / Effect* | The system shall display the mutually confirmed pickup point to both parties. |
| *Exception* | If the parties have not agreed on a pickup point, the system shall indicate that the pickup point remains unconfirmed. |

#### FR-05: Share passenger locations
* *Statement:* The system shall allow an authenticated passenger to submit their current location to the driver associated with a selected ride for pickup coordination.
* *Source Trace:* SH-02 CR-07

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger selects the option to share their location. |
| *Precondition* | Passenger is authenticated, associated with the selected ride and has granted the necessary location permission. |
| *Behaviour* | The system shall obtain or accept the passenger's location and make it available to the associated driver. |
| *Output / Effect* | The driver shall be able to view the shared passenger location. |
| *Exception* | If location permission is denied or location information cannot be obtained, the system shall notify the passenger and allow another location-sharing method, if supported. |

> *Clarification required:* SH-02 described sending location details through text messages. Confirm whether the intended system must provide GPS-based location sharing, manually entered locations, or both.

#### FR-06: Agree on transportation costs
* *Statement:* The system shall allow a driver to propose a transportation cost for a ride and allow the associated passenger to accept or reject the proposed cost before departure.
* *Source Trace:* SH-01 CR-12; SH-02 CR-11

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver submits a proposed transportation cost. |
| *Precondition* | A ride has been created and a passenger has expressed interest in joining it. |
| *Behaviour* | The system shall display the proposed cost and allow the passenger to accept or reject it. |
| *Output / Effect* | The system shall record the cost agreement status and make it visible to both parties. |
| *Exception* | If the passenger rejects the proposed cost or no agreement is reached, the system shall indicate that the cost remains unconfirmed. |

#### FR-09 (Parent Requirement): Display driver and vehicle information
* *Statement:* The system shall display the driver's profile picture, vehicle registration number, vehicle colour and vehicle type on the ride details screen before the passenger confirms a seat request.
* *Source Trace:* SH-01 CR-10; CR-13–CR-16
* *Note:* Parent requirement encompassing child requirements FR-07, FR-08, FR-14, and FR-15 (not double-counted in feature totals).

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger opens the details of an available ride. |
| *Precondition* | The ride is associated with a driver and a registered vehicle record. |
| *Behaviour* | The system shall retrieve and display the available driver and vehicle information. |
| *Output / Effect* | The passenger shall be able to view the driver's profile picture and the specified vehicle information before confirming a seat request. |
| *Exception* | If any required information is missing, the system shall identify the missing information and prevent confirmation until the required information is available. |

##### FR-07 (Child of FR-09): Display vehicle registration numbers
* *Statement:* The system shall display the registration number associated with a driver's vehicle on the ride details screen before the passenger confirms a seat request.
* *Source Trace:* SH-01 CR-13

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger opens the details of an available ride. |
| *Precondition* | The ride has an associated vehicle registration number. |
| *Behaviour* | The system shall retrieve and display the vehicle registration number. |
| *Output / Effect* | The passenger shall be able to view the registration number before confirming the seat request. |
| *Exception* | If the registration number is unavailable, the system shall indicate that the vehicle identification information is incomplete and prevent the ride from being confirmed until the required information is provided. |

##### FR-08 (Child of FR-09): Display vehicle types
* *Statement:* The system shall display the type of vehicle associated with an available ride on the ride details screen before the passenger confirms a seat request.
* *Source Trace:* SH-01 CR-15

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger opens an available ride's details. |
| *Precondition* | The ride has an associated vehicle type. |
| *Behaviour* | The system shall retrieve and display the vehicle type. |
| *Output / Effect* | The passenger shall be able to identify the vehicle type before confirming a seat request. |
| *Exception* | If vehicle type information is unavailable, the system shall display an appropriate information-unavailable message. |

---

### 3.2.2 Should Have

#### FR-10: Coordinate departure times
* *Statement:* The system shall allow drivers and passengers associated with a ride to propose and agree on a departure time before the ride begins.
* *Source Trace:* SH-01 CR-03

| Part | Specification |
| :--- | :--- |
| *Trigger* | A driver or passenger submits a proposed departure time. |
| *Precondition* | A ride has been published and passengers have expressed interest. |
| *Behaviour* | The system shall communicate the proposed departure time to the other associated party and allow confirmation or submission of an alternative time. |
| *Output / Effect* | The system shall display the agreed departure time to the driver and participating passengers. |
| *Exception* | If no agreement is reached, the system shall indicate that the departure time remains unconfirmed. |

#### FR-11: Support lecture-related travel schedules
* *Statement:* The system shall allow users to enter or select travel times corresponding to their lecture schedules when searching for or publishing rides.
* *Source Trace:* SH-02 CR-01

| Part | Specification |
| :--- | :--- |
| *Trigger* | A driver or passenger enters travel-schedule information. |
| *Precondition* | The user is authenticated and has access to the ride-posting or searching function. |
| *Behaviour* | The system shall accept the specified travel date and time and use them when identifying or publishing matching rides. |
| *Output / Effect* | The system shall display rides matching the specified travel schedule. |
| *Exception* | If no rides match the specified schedule, the system shall display a no-matching-rides message. |

> *Clarification required:* The interview supports lecture-related schedules but does not establish automatic access to university timetables. This version therefore uses manually entered or selected times.

#### FR-12: Identify potential passengers
* *Statement:* The system shall allow a driver to view the identity and university affiliation information of passengers who have responded to the driver's ride offer, subject to the agreed passenger eligibility rules.
* *Source Trace:* SH-01 CR-09; SH-02 CR-09

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver opens the passenger responses associated with a ride. |
| *Precondition* | At least one passenger has responded to the ride offer. |
| *Behaviour* | The system shall retrieve and display the available identifying information for each responding passenger. |
| *Output / Effect* | The driver shall be able to view the list of responding passengers and their available identification information. |
| *Exception* | If no passengers have responded, the system shall display an empty-response message. |

> *Clarification required:* The original requirement does not establish which identity details should be displayed or whether passengers should be restricted to friends, classmates or friends of friends.

#### FR-13: Identify pickup points using landmarks
* *Statement:* The system shall allow users to enter a recognised landmark as a pickup location when proposing a meeting point.
* *Source Trace:* SH-01 CR-06

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver or passenger enters a pickup location. |
| *Precondition* | A ride exists and the user is authorised to propose a pickup point. |
| *Behaviour* | The system shall accept and store the landmark entered as the proposed pickup location. |
| *Output / Effect* | The proposed landmark shall be displayed in the ride's pickup-point information. |
| *Exception* | If the location cannot be accepted or is incomplete, the system shall request a valid location entry. |

##### FR-14 (Child of FR-09): Display vehicle colours
* *Statement:* The system shall display the registered colour of the vehicle associated with an available ride before a passenger confirms a seat request.
* *Source Trace:* SH-01 CR-14

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger opens the ride details. |
| *Precondition* | The ride has an associated vehicle record containing its colour. |
| *Behaviour* | The system shall retrieve and display the vehicle colour. |
| *Output / Effect* | The passenger shall be able to view the vehicle colour before confirming a seat request. |
| *Exception* | If the colour is unavailable, the system shall indicate that the information is unavailable. |

##### FR-15 (Child of FR-09): Display drivers' profile pictures
* *Statement:* The system shall display the profile picture associated with a driver on the ride details screen before the passenger confirms a seat request.
* *Source Trace:* SH-01 CR-16

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger opens an available ride's details. |
| *Precondition* | The driver has an associated profile picture. |
| *Behaviour* | The system shall retrieve and display the driver's profile picture. |
| *Output / Effect* | The passenger shall be able to view the driver's profile picture. |
| *Exception* | If the profile picture is unavailable, the system shall display an appropriate placeholder and indicate that the picture is unavailable. |

#### FR-16: View driver reviews
* *Statement:* The system shall allow passengers to view submitted reviews associated with a driver before confirming a seat request.
* *Source Trace:* SH-01 CR-17

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger selects the driver's reviews option. |
| *Precondition* | The driver has at least one submitted review. |
| *Behaviour* | The system shall retrieve and display the reviews associated with the selected driver. |
| *Output / Effect* | The passenger shall be able to read the available driver reviews. |
| *Exception* | If the driver has no reviews, the system shall display a message indicating that no reviews are available. |

#### FR-17: Manage ride cancellations and alternative arrangements
* *Statement:* The system shall allow a passenger to cancel an accepted ride arrangement and record the cancellation status.
* *Source Trace:* SH-01 CR-05

| Part | Specification |
| :--- | :--- |
| *Trigger* | Passenger selects the cancel-ride option. |
| *Precondition* | The passenger has an accepted ride arrangement that has not yet started. |
| *Behaviour* | The system shall update the passenger's ride status to cancelled and notify the associated driver. |
| *Output / Effect* | The system shall display the updated cancellation status and make the driver aware of the cancellation. |
| *Exception* | If the ride has already started or cancellation is not permitted under the applicable rules, the system shall reject the request and display the reason. |

> *Clarification required:* Finding an alternative ride is a separate function. The interviewee indicated she finds her own ride, so automatic alternative-ride matching is excluded pending further stakeholder confirmation.

#### FR-18: Allow drivers to continue journeys after cancellations
* *Statement:* The system shall allow a driver to retain an active ride offer or proceed with the journey after a passenger cancels their participation, provided the driver has not cancelled the ride.
* *Source Trace:* SH-02 CR-05

| Part | Specification |
| :--- | :--- |
| *Trigger* | A passenger cancels their participation in a ride. |
| *Precondition* | The driver has an active ride and the journey has not been cancelled by the driver. |
| *Behaviour* | The system shall update the affected passenger's status without automatically cancelling the driver's ride. |
| *Output / Effect* | The driver shall be able to view the updated ride status and continue with the journey. |
| *Exception* | If the driver cancels the ride or the journey cannot proceed under the applicable rules, the system shall update the ride status and notify affected passengers. |

---

### 3.2.3 Could Have

#### FR-19: Support different transportation options
* *Statement:* The system shall allow users to select a transportation option from the transport modes supported by the application when creating or searching for a journey.
* *Source Trace:* SH-01 CR-01

| Part | Specification |
| :--- | :--- |
| *Trigger* | User selects the transportation option when creating or searching for a journey. |
| *Precondition* | User is authenticated and the transportation-selection function is available. |
| *Behaviour* | The system shall display the supported transportation options and allow the user to select one. |
| *Output / Effect* | The selected transportation option shall be associated with the journey or search request. |
| *Exception* | If the selected option is not supported, the system shall notify the user and request another selection. |

> *Clarification required:* The interview mentions bus, Bolt, bike and keke. The project sponsor must confirm whether all four modes are within the application's scope.

#### FR-20: Allow drivers to offer free or paid rides
* *Statement:* The system shall allow a driver to specify whether a published ride is free or paid when creating a ride offer.
* *Source Trace:* SH-02 CR-10

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver selects the ride-pricing option when creating a ride. |
| *Precondition* | Driver is authenticated and has initiated the ride-posting process. |
| *Behaviour* | The system shall allow the driver to select either free or paid and record the selected pricing category. |
| *Output / Effect* | The selected pricing category shall be displayed in the published ride details. |
| *Exception* | If the driver does not select a pricing category, the system shall request the missing information before publishing the ride. |

#### FR-21: Calculate distance-based fares
* *Statement:* The system shall calculate the proposed transportation fare using the distance between the vehicle's current location and the passenger's specified destination, based on an approved fare-calculation rule.
* *Source Trace:* SH-02 CR-10

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver requests a distance-based fare calculation. |
| *Precondition* | The vehicle's current location, passenger's destination and approved fare-calculation rule are available. |
| *Behaviour* | The system shall determine the relevant distance and apply the approved fare-calculation rule. |
| *Output / Effect* | The system shall display the calculated proposed fare to the driver for review and communication to the passenger. |
| *Exception* | If location information or the approved fare-calculation rule is unavailable, the system shall not generate a calculated fare and shall notify the driver. |

> *Clarification required:* The interview identifies distance as a basis for charging but does not specify a rate per kilometre, minimum fare or pricing formula. These must be agreed before this requirement can be fully verified.

#### FR-22: Control passenger acceptance and available seats
* *Statement:* The system shall allow a driver to specify the number of available passenger seats and accept or reject passenger requests for those seats.
* *Source Trace:* SH-02 CR-12

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver creates a ride or receives a passenger request. |
| *Precondition* | Driver is authenticated and has an active ride offer. |
| *Behaviour* | The system shall allow the driver to specify available seats and accept or reject passenger requests, subject to the approved passenger eligibility rules. |
| *Output / Effect* | The system shall update the available-seat count and display the passenger request status. |
| *Exception* | If a request exceeds the remaining available seats or violates the eligibility rules, the system shall prevent acceptance and notify the driver. |

#### FR-23: Support flexible departure times
* *Statement:* The system shall allow a driver to specify a departure date and time of their choice when publishing a ride offer, rather than requiring the departure time to follow a fixed lecture schedule.
* *Source Trace:* SH-02 CR-08

| Part | Specification |
| :--- | :--- |
| *Trigger* | Driver enters the departure details when creating a ride. |
| *Precondition* | Driver is authenticated and has initiated the ride-posting process. |
| *Behaviour* | The system shall accept a valid departure date and time specified by the driver. |
| *Output / Effect* | The selected departure date and time shall be displayed in the published ride details. |
| *Exception* | If the departure date or time is invalid or does not satisfy the agreed scheduling rules, the system shall reject the entry and request correction. |

> *Clarification required:* "Whenever I'm bored" does not establish a specific scheduling rule. Validate this broader interpretation of driver-controlled departure times with SH-02.

---

## 3.4 Quality (Non-Functional) Requirements

#### NFR-01: Safety (Must Have)
* *Statement:* The system shall make the required driver and vehicle identification information available to passengers before they confirm a seat request.
* *Source Trace:* SH-01 CR-10, CR-13–CR-16

| Element | Specification |
| :--- | :--- |
| *Quality Attribute* | Safety |
| *Metric* | Percentage of eligible ride listings displaying all mandatory driver and vehicle identification fields. |
| *Target Value* | TARGET_TO_BE_AGREED |
| *Measurement Condition* | Test all eligible ride listings before seat confirmation and verify the presence of the required identification information. |

#### NFR-02: Trust and Transparency (Must Have)
* *Statement:* The system shall make available the driver's verified identification information and submitted driving reviews, where available, before a passenger confirms a seat request.
* *Source Trace:* SH-01 CR-10, CR-17

| Element | Specification |
| :--- | :--- |
| *Quality Attribute* | Trust and transparency |
| *Metric* | Percentage of eligible driver profiles for which the required identification and available review information can be successfully retrieved and displayed. |
| *Target Value* | TARGET_TO_BE_AGREED |
| *Measurement Condition* | Test a representative sample of driver profiles, including profiles with reviews and profiles without reviews, before seat confirmation. |

#### NFR-03: Usability (Should Have)
* *Statement:* The system shall enable users to complete the ride-posting, ride-searching and ride-response tasks using the available interface without requiring assistance from another person.
* *Source Trace:* SH-01; SH-02

| Element | Specification |
| :--- | :--- |
| *Quality Attribute* | Usability |
| *Metric 1* | Percentage of users who successfully complete each specified task without assistance. |
| *Metric 2* | Time taken to complete each specified task. |
| *Target Value* | TARGET_TO_BE_AGREED (for both metrics) |
| *Measurement Condition* | Conduct usability tests with representative student drivers and passengers performing ride posting, ride searching and ride responding. |

#### NFR-04: Privacy and Access Control (Should Have)
* *Statement:* The system shall restrict access to passengers' shared location information to the driver associated with the relevant ride and other users explicitly authorised to access that information.
* *Source Trace:* SH-02 CR-07

| Element | Specification |
| :--- | :--- |
| *Quality Attribute* | Privacy and access control |
| *Metric 1* | Number of successful unauthorised attempts to access passenger location information. |
| *Metric 2* | Percentage of authorised location-access requests successfully processed. |
| *Target Value* | TARGET_TO_BE_AGREED (for both metrics) |
| *Measurement Condition* | Conduct access-control tests using authorised drivers, unrelated drivers, unrelated passengers and unauthenticated users attempting to access shared location information. |

---

## 3.8.1 TARGET_TO_BE_AGREED Register

| Req ID | Quality Attribute | Metric | Requirement Target | Suggested Range (Suggestion Only) | Stakeholder Authority to Set It | Evidence to Bring | Confirmed? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| NFR-01 | Safety | Complete driver/vehicle info displayed | TARGET_TO_BE_AGREED | 95%–100% | Project sponsor / product owner; passenger reps; campus security | SH-01 statements; DOC-02 parking policy; passenger feedback | Pending |
| NFR-02 | Trust | Required driver info & reviews displayed | TARGET_TO_BE_AGREED | 90%–100% | Project sponsor / product owner; SH-01; drivers | SH-01 exact trust quote; proposed profile/review fields | Pending |
| NFR-03 | Usability | Unassisted task completion rate | TARGET_TO_BE_AGREED | 85%–95% | Project sponsor / product owner; SH-01, SH-02; usability testers | Pilot usability tests; current messaging workflow | Pending |
| NFR-03 | Usability | Task completion time (search / post / respond) | TARGET_TO_BE_AGREED | 30–90s / 1–3m / 15–60s | Project sponsor / product owner; SH-01, SH-02; usability testers | Pilot usability tests; prototype walkthrough | Pending |
| NFR-04 | Privacy | Successful unauthorised access attempts | TARGET_TO_BE_AGREED | 0 successful attempts in defined test suite | Project sponsor / product owner; passengers; campus IT/security | SH-02 location-sharing flow; role/access matrix; DFD | Pending |
| NFR-04 | Privacy | Successful authorised access requests | TARGET_TO_BE_AGREED | 95%–100% | Project sponsor / product owner; passengers; campus IT/security | SH-02 location-sharing flow; role/access matrix; DFD | Pending |

Use Cases (UC-01 – UC-14) 

* *Traceability Rule:* Every use case, precondition, flow step, exception, and postcondition links back to FR-01–FR-23 or NFR-01–NFR-04.

### UC-01: Post an Available Ride
* *Requirement Trace:* FR-01, FR-20, FR-22, FR-23
* *Primary Actor:* Driver
* *Preconditions:*
  * The driver is authenticated (FR-01).
  * The driver can access the ride-posting function (FR-01).
* *Main Success Scenario:*
  1. The driver selects Post a Ride (FR-01).
  2. The system displays the ride-posting fields (FR-01).
  3. The driver enters the destination, departure date, departure time, and available seats (FR-01, FR-22, FR-23).
  4. The driver selects whether the ride is free or paid (FR-20).
  5. The system validates the required information (FR-01).
  6. The system publishes the ride and displays it among available rides (FR-01).
* *Exception Paths:*
  * *E1:* If mandatory ride information is missing or invalid, the system rejects the submission and identifies the fields requiring correction (FR-01).
  * *E2:* If the driver does not select a free or paid pricing category, the system requests the missing selection before publication (FR-20).
  * *E3:* If the departure date or time does not satisfy agreed scheduling rules, the system rejects the entry and requests correction (FR-23).
* *Postcondition:* A successfully submitted ride is published with its ride details (FR-01, FR-20, FR-22, FR-23).

### UC-02: Search for Available Rides
* *Requirement Trace:* FR-02, FR-11, FR-19
* *Primary Actor:* Passenger
* *Preconditions:*
  * The passenger is authenticated (FR-02).
  * The ride-search function is available (FR-02).
* *Main Success Scenario:*
  1. The passenger opens the ride-search function (FR-02).
  2. The passenger enters a destination and travel date (FR-02).
  3. The passenger enters or selects a travel time corresponding to their schedule, where applicable (FR-11).
  4. The passenger selects a supported transportation option, where applicable (FR-19).
  5. The system compares the search criteria with published rides (FR-02).
  6. The system displays matching available rides (FR-02, FR-11).
* *Exception Paths:*
  * *E1:* If no published ride matches the search criteria, the system displays a no-matching-rides message (FR-02, FR-11).
  * *E2:* If the selected transportation option is unsupported, the system notifies the passenger and requests another selection (FR-19).
* *Postcondition:* Matching available rides are displayed, or the system displays that no matching rides were found (FR-02, FR-11, FR-19).

### UC-03: Respond to a Ride Offer
* *Requirement Trace:* FR-03, FR-22
* *Primary Actor:* Passenger
* *Supporting Actor:* Driver
* *Preconditions:*
  * The passenger is authenticated (FR-03).
  * The selected ride is published and available (FR-03).
* *Main Success Scenario:*
  1. The passenger selects an available ride (FR-03).
  2. The passenger submits a response to the ride offer (FR-03).
  3. The system records the response against the selected ride (FR-03).
  4. The system confirms the response to the passenger (FR-03).
  5. The system makes the response available to the driver (FR-03).
  6. The driver reviews the response and accepts or rejects the passenger request, subject to available seats and eligibility rules (FR-22).
* *Exception Paths:*
  * *E1:* If the ride is no longer available, the system notifies the passenger and does not record a successful response (FR-03).
  * *E2:* If the response cannot be submitted, the system notifies the passenger and does not display a successful submission (FR-03).
  * *E3:* If the request exceeds the remaining available seats or violates the approved eligibility rules, the system prevents the driver from accepting it (FR-22).
* *Postcondition:* The passenger's response is recorded and its status is available to the driver. If accepted, the system updates the available-seat count (FR-03, FR-22).

### UC-04: Agree on a Pickup Point
* *Requirement Trace:* FR-04, FR-13
* *Primary Actors:* Driver and Passenger
* *Preconditions:*
  * The ride exists (FR-04).
  * The driver and passenger are associated with the ride (FR-04).
* *Main Success Scenario:*
  1. Either party proposes a pickup point (FR-04).
  2. The proposing party enters a location or recognised landmark (FR-13).
  3. The system communicates the proposed pickup point to the other party (FR-04).
  4. The other party confirms the point or proposes an alternative (FR-04).
  5. The parties agree on the pickup point (FR-04).
  6. The system displays the mutually confirmed point to both parties (FR-04).
* *Exception Paths:*
  * *E1:* If the entered location is incomplete or cannot be accepted, the system requests a valid location entry (FR-13).
  * *E2:* If the parties do not agree, the system indicates that the pickup point remains unconfirmed (FR-04).
* *Postcondition:* A mutually confirmed pickup point is recorded and displayed to both parties, or the pickup point remains unconfirmed (FR-04, FR-13).

### UC-05: Share a Passenger's Location
* *Requirement Trace:* FR-05, NFR-04
* *Primary Actor:* Passenger
* *Supporting Actor:* Associated Driver
* *Preconditions:*
  * The passenger is authenticated and associated with the selected ride (FR-05).
  * The passenger has granted the necessary location permission if GPS is used (FR-05).
* *Main Success Scenario:*
  1. The passenger selects Share Location (FR-05).
  2. The system obtains or accepts the passenger's location (FR-05).
  3. The system makes the location available to the driver associated with the ride (FR-05, NFR-04).
  4. The associated driver views the shared location (FR-05).
* *Exception Paths:*
  * *E1:* If location permission is denied, the system notifies the passenger (FR-05).
  * *E2:* If the location cannot be obtained, the system notifies the passenger and offers another supported sharing method, if available (FR-05).
  * *E3:* If an unrelated or unauthenticated user attempts to access the location, the system denies access (NFR-04).
* *Postcondition:* The shared location is available to authorised users associated with the ride only (FR-05, NFR-04).

### UC-06: Agree on Transportation Costs
* *Requirement Trace:* FR-06, FR-20, FR-21
* *Primary Actors:* Driver and Passenger
* *Preconditions:*
  * A ride has been created (FR-06).
  * A passenger has expressed interest in joining the ride (FR-06).
* *Main Success Scenario:*
  1. The driver enters a proposed transportation cost (FR-06).
  2. The system displays the proposed cost to the passenger (FR-06).
  3. The passenger accepts the proposed cost (FR-06).
  4. The system records the cost agreement status (FR-06).
  5. The system makes the agreed status visible to both parties (FR-06).
* *Exception Paths:*
  * *E1:* If the passenger rejects the proposed cost, the system records that the cost has not been agreed (FR-06).
  * *E2:* If no agreement is reached before departure, the system continues to display the cost as unconfirmed (FR-06).
  * *E3:* If a distance-based fare is requested but the location information or approved fare rule is unavailable, the system does not generate a calculated fare (FR-21).
* *Postcondition:* The transportation cost is recorded as agreed or remains unconfirmed (FR-06).

### UC-07: View Driver and Vehicle Information
* *Requirement Trace:* FR-07, FR-08, FR-09, FR-14, FR-15, NFR-01, NFR-02
* *Primary Actor:* Passenger
* *Precondition:* The passenger opens the details of an available ride (FR-09).
* *Main Success Scenario:*
  1. The passenger opens the ride details (FR-09).
  2. The system retrieves the driver's profile picture (FR-09, FR-15).
  3. The system retrieves the vehicle registration number (FR-07).
  4. The system retrieves the vehicle type (FR-08).
  5. The system retrieves the vehicle colour (FR-14).
  6. The system displays the available driver and vehicle information before the passenger confirms a seat request (FR-09, NFR-01).
* *Exception Paths:*
  * *E1:* If the registration number is unavailable, the system identifies the missing vehicle information and prevents confirmation until the required information is supplied (FR-07).
  * *E2:* If the vehicle type or colour is unavailable, the system displays an information-unavailable message (FR-08, FR-14).
  * *E3:* If the driver's profile picture is unavailable, the system displays a placeholder and indicates that the picture is unavailable (FR-15).
* *Postcondition:* The passenger has access to the available driver and vehicle identification information before confirming a seat request (FR-09, NFR-01, NFR-02).

### UC-08: View Driver Reviews
* *Requirement Trace:* FR-16, NFR-02
* *Primary Actor:* Passenger
* *Precondition:* The passenger has opened the selected driver's information or ride details (FR-16).
* *Main Success Scenario:*
  1. The passenger selects the driver's reviews option (FR-16).
  2. The system retrieves the reviews associated with the driver (FR-16).
  3. The system displays the available reviews (FR-16, NFR-02).
* *Exception Paths:*
  * *E1:* If the driver has no submitted reviews, the system displays a message indicating that no reviews are available (FR-16).
  * *E2:* If the reviews cannot be retrieved, the system informs the passenger that the reviews are temporarily unavailable (FR-16).
* *Postcondition:* The passenger can view the available reviews or is informed that none are available (FR-16, NFR-02).

### UC-09: Identify Potential Passengers
* *Requirement Trace:* FR-12
* *Primary Actor:* Driver
* *Precondition:* At least one passenger has responded to the driver's ride offer (FR-12).
* *Main Success Scenario:*
  1. The driver opens the passenger responses for a ride (FR-12).
  2. The system retrieves the responding passengers' available identification and university-affiliation information (FR-12).
  3. The system displays the responding passengers and their available information to the driver (FR-12).
* *Exception Paths:*
  * *E1:* If no passenger has responded, the system displays an empty-response message (FR-12).
  * *E2:* If identifying information is unavailable for a responding passenger, the system indicates that the information is unavailable (FR-12).
* *Postcondition:* The driver can view the available identification information for responding passengers (FR-12).

### UC-10: Coordinate Departure Times
* *Requirement Trace:* FR-10, FR-11, FR-23
* *Primary Actors:* Driver and Passenger
* *Preconditions:*
  * A ride has been published (FR-10).
  * A passenger has expressed interest in the ride (FR-10).
* *Main Success Scenario:*
  1. The driver or passenger proposes a departure time (FR-10).
  2. The system communicates the proposed time to the other party (FR-10).
  3. The other party confirms the time or proposes an alternative (FR-10).
  4. The parties agree on a departure time (FR-10).
  5. The system displays the agreed time to the driver and participating passengers (FR-10).
* *Exception Paths:*
  * *E1:* If no agreement is reached, the system indicates that the departure time remains unconfirmed (FR-10).
  * *E2:* If the entered date or time is invalid or violates the agreed scheduling rules, the system rejects it and requests correction (FR-23).
* *Postcondition:* The agreed departure time is displayed, or the departure time remains unconfirmed (FR-10, FR-23).

### UC-11: Cancel a Passenger's Ride Arrangement
* *Requirement Trace:* FR-17, FR-18
* *Primary Actor:* Passenger
* *Supporting Actor:* Driver
* *Precondition:* The passenger has an accepted ride arrangement that has not yet started (FR-17).
* *Main Success Scenario:*
  1. The passenger selects the cancel-ride option (FR-17).
  2. The system updates the passenger's ride status to cancelled (FR-17).
  3. The system notifies the associated driver (FR-17).
  4. The system retains the driver's active ride offer unless the driver cancels it (FR-18).
  5. The driver views the updated ride status and can continue with the journey (FR-18).
* *Exception Paths:*
  * *E1:* If the ride has already started, the system rejects the cancellation request and displays the reason (FR-17).
  * *E2:* If cancellation is not permitted under the applicable rules, the system rejects the request and displays the reason (FR-17).
  * *E3:* If the driver cancels the ride, the system updates the ride status and notifies affected passengers (FR-18).
* *Postcondition:* The passenger's cancellation is recorded and the driver is notified; the driver's ride remains active unless the driver cancels it (FR-17, FR-18).

### UC-12: Select a Transportation Option
* *Requirement Trace:* FR-19
* *Primary Actor:* User (Driver or Passenger)
* *Precondition:* The user is authenticated and the transportation-selection function is available (FR-19).
* *Main Success Scenario:*
  1. The user starts creating a ride or searching for a journey (FR-19).
  2. The system displays the transportation options supported by the application (FR-19).
  3. The user selects an option (FR-19).
  4. The system associates the selected option with the ride or search request (FR-19).
* *Exception Paths:*
  * *E1:* If the selected option is unsupported, the system notifies the user (FR-19).
  * *E2:* If the user does not select an option where one is required, the system requests a selection (FR-19).
* *Postcondition:* The selected transportation option is associated with the ride or search request (FR-19).

### UC-13: Calculate a Distance-Based Fare
* *Requirement Trace:* FR-21
* *Primary Actor:* Driver
* *Preconditions:*
  * The driver has initiated a distance-based fare calculation (FR-21).
  * The vehicle's current location, passenger's destination, and approved fare-calculation rule are available (FR-21).
* *Main Success Scenario:*
  1. The driver requests a distance-based fare calculation (FR-21).
  2. The system determines the relevant distance between the vehicle's current location and the passenger's destination (FR-21).
  3. The system applies the approved fare-calculation rule (FR-21).
  4. The system displays the proposed fare to the driver (FR-21).
* *Exception Paths:*
  * *E1:* If the vehicle's current location is unavailable, the system does not calculate the fare and notifies the driver (FR-21).
  * *E2:* If the passenger's destination is unavailable, the system does not calculate the fare and notifies the driver (FR-21).
  * *E3:* If the approved fare-calculation rule is unavailable, the system does not generate a calculated fare (FR-21).
* *Postcondition:* A proposed fare is displayed to the driver, or the system reports why it could not calculate one (FR-21).

### UC-14: Manage Passenger Seats and Requests
* *Requirement Trace:* FR-22
* *Primary Actor:* Driver
* *Supporting Actor:* Passenger
* *Preconditions:*
  * The driver is authenticated (FR-22).
  * The driver has an active ride offer (FR-22).
* *Main Success Scenario:*
  1. The driver specifies the number of available passenger seats (FR-22).
  2. A passenger submits a request to join the ride (FR-03, FR-22).
  3. The driver reviews the request (FR-22).
  4. The driver accepts or rejects the request (FR-22).
  5. If accepted, the system updates the available-seat count (FR-22).
  6. The system displays the passenger's request status (FR-22).
* *Exception Paths:*
  * *E1:* If the request exceeds the remaining available seats, the system prevents acceptance (FR-22).
  * *E2:* If the passenger violates the approved eligibility rules, the system prevents acceptance (FR-22).
* *Postcondition:* The passenger request has an updated status and the available-seat count reflects accepted requests (FR-22).

## 8. Concrete Scenarios

> *Illustrative Note:* The particulars below are realistic illustrative examples for modelling and walkthroughs; they do not represent real-world claims about actual users or trips.

### Scenario 1: A Driver Posts an Available Ride (UC-01)
* *Requirement Trace:* FR-01, FR-20, FR-22, FR-23

| Field | Details |
| :--- | :--- |
| *Driver* | Chinedu Okafor, a student driver |
| *Destination* | Nile University of Nigeria, Abuja |
| *Departure Date* | 12 January 2027 |
| *Departure Time* | 07:30 WAT |
| *Available Seats* | 3 |
| *Pricing Category* | Paid |

* *Scenario Description:* Chinedu logs into the NileCars application and selects *Post a Ride. He enters *Nile University of Nigeria, Abuja as his destination and selects 12 January 2027 at 07:30 WAT as his departure date and time. He indicates that 3 passenger seats are available and selects the *Paid* pricing category. The system validates the required information and publishes the ride so it appears in the available-rides list for passengers to find.
* *Expected Result:* The ride is successfully published with its destination, departure date, departure time, available seats, and paid-ride category (FR-01, FR-20, FR-22, FR-23).

### Scenario 2: A Passenger Searches for an Available Ride (UC-02)
* *Requirement Trace:* FR-02, FR-11, FR-19

| Field | Details |
| :--- | :--- |
| *Passenger* | Amaka Eze, a student passenger |
| *Destination* | Nile University of Nigeria, Abuja |
| *Travel Date* | 12 January 2027 |
| *Preferred Travel Time* | 07:30 WAT |
| *Transportation Option* | Private car ride (if supported by final scope) |

* *Scenario Description:* Amaka logs into the application and opens the ride-search function. She enters Nile University of Nigeria, Abuja as her destination and selects 12 January 2027 as her travel date. She enters 07:30 WAT as her preferred travel time and selects the supported car transportation option. The system compares her search criteria against published ride offers, finds Chinedu's ride matching her destination and date, and displays the available ride details.
* *Expected Result:* Chinedu's ride appears in Amaka's search results because it matches the specified destination, date, and supported criteria (FR-02, FR-11, FR-19).

### Scenario 3: A Passenger Responds to a Ride Offer (UC-03)
* *Requirement Trace:* FR-03, FR-06, FR-09, FR-22

| Field | Details |
| :--- | :--- |
| *Passenger* | Amaka Eze, a student passenger |
| *Driver* | Chinedu Okafor, a student driver |
| *Selected Ride* | Chinedu's ride to Nile University of Nigeria, Abuja |
| *Departure Date* | 12 January 2027 |
| *Departure Time* | 07:30 WAT |

* *Scenario Description:* After finding Chinedu's ride, Amaka opens the ride details. Before confirming her request, she views the driver's profile picture, vehicle registration number, vehicle type, and vehicle colour. Amaka submits a response indicating that she wants to join the ride, and the system records her response and makes it available to Chinedu. Chinedu reviews the request and accepts it because a seat is available and the request satisfies the applicable eligibility rules. He proposes a transportation cost, which the system displays to Amaka. Amaka accepts the proposed cost, and the system records the cost agreement.
* *Expected Result:* Amaka's response is recorded, Chinedu can view it, the passenger request is accepted (updating available seats from 3 to 2), and the transportation cost is recorded as agreed (FR-03, FR-06, FR-09, FR-22).

---

## 9. Conceptual Data Model & Relationships 

> *Data-Model Qualification:* The entity structures, attributes, and relationship cardinalities below are proposed modelling choices derived from FR-01–FR-23 and NFR-01–NFR-04. Technical record identifiers (*ID) and unverified structural choices (such as whether a driver may register multiple vehicles) are explicitly flagged in **Section 11.1 (Elements with No Requirement)** rather than treated as approved requirements.

### 9.1 Entity Definitions

#### 1. User Entity
Stores information about people who use the application as drivers or passengers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| UserID | Identifies each user record. | No explicit requirement; see Section 11.1. |
| UserRole | Identifies whether the user is acting as a driver or passenger. | FR-01, FR-02, FR-03 |
| AuthenticationStatus | Indicates whether the user is authenticated. | FR-01, FR-02, FR-03, FR-19, FR-22 |
| UniversityAffiliation | Stores the user's available university affiliation information. | FR-12 |
| ProfilePicture | Stores the driver's profile picture. | FR-09, FR-15 |

#### 2. Vehicle Entity
Stores vehicle details associated with a driver and ride.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| VehicleID | Identifies each vehicle record. | No explicit requirement; see Section 11.1. |
| DriverID | Identifies the driver associated with the vehicle. | FR-09 |
| RegistrationNumber | Stores the vehicle registration number. | FR-07, FR-09, NFR-01 |
| VehicleType | Stores the type of vehicle. | FR-08, FR-09, NFR-01 |
| VehicleColour | Stores the registered vehicle colour. | FR-14, FR-09, NFR-01 |

#### 3. Ride Entity
Stores information about rides published by drivers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| RideID | Identifies each ride offer. | No explicit requirement; see Section 11.1. |
| DriverID | Identifies the driver who publishes the ride. | FR-01, FR-09 |
| Destination | Stores the intended ride destination. | FR-01, FR-02 |
| DepartureDate | Stores the planned departure date. | FR-01, FR-02, FR-11, FR-23 |
| DepartureTime | Stores the planned departure time. | FR-01, FR-10, FR-11, FR-23 |
| AvailableSeats | Stores the number of passenger seats available. | FR-01, FR-22 |
| PricingCategory | Indicates whether the ride is free or paid. | FR-20 |
| RideStatus | Indicates whether the ride is available, active, or cancelled. | FR-03, FR-17, FR-18 |

#### 4. Passenger Response Entity
Stores passenger responses to published ride offers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| ResponseID | Identifies each passenger response. | No explicit requirement; see Section 11.1. |
| RideID | Identifies the ride being responded to. | FR-03 |
| PassengerID | Identifies the passenger submitting the response. | FR-03, FR-12 |
| ResponseStatus | Records the response or request status. | FR-03, FR-22 |
| CancellationStatus | Records whether the passenger has cancelled an accepted ride arrangement. | FR-17 |
| ResponseDateTime | Records when the response was submitted. | No explicit requirement; see Section 11.1. |

#### 5. Pickup Point Entity
Stores proposed and confirmed pickup information.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| PickupPointID | Identifies each pickup-point record. | No explicit requirement; see Section 11.1. |
| RideID | Identifies the ride associated with the pickup point. | FR-04 |
| ProposedLocation | Stores the location proposed by the driver or passenger. | FR-04, FR-13 |
| Landmark | Stores a recognised landmark entered as the pickup location. | FR-13 |
| ConfirmationStatus | Indicates whether the pickup point has been mutually confirmed. | FR-04 |

#### 6. Shared Location Entity
Stores location information submitted by passengers for pickup coordination.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| LocationID | Identifies each shared-location record. | No explicit requirement; see Section 11.1. |
| PassengerID | Identifies the passenger sharing the location. | FR-05 |
| RideID | Identifies the associated ride. | FR-05 |
| LocationDetails | Stores the passenger's submitted location information. | FR-05 |
| AuthorisedDriverID | Identifies the driver authorised to view the shared location. | FR-05, NFR-04 |

#### 7. Cost Agreement Entity
Stores proposed transportation costs and passenger agreement.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| CostAgreementID | Identifies each cost-agreement record. | No explicit requirement; see Section 11.1. |
| RideID | Identifies the ride associated with the proposed cost. | FR-06 |
| DriverID | Identifies the driver proposing the cost. | FR-06 |
| PassengerID | Identifies the passenger responding to the proposed cost. | FR-06 |
| ProposedCost | Stores the transportation cost proposed by the driver. | FR-06 |
| AgreementStatus | Indicates whether the passenger accepted or rejected the proposed cost, or whether it remains unconfirmed. | FR-06 |

#### 8. Driver Review Entity
Stores reviews associated with drivers.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| ReviewID | Identifies each review record. | No explicit requirement; see Section 11.1. |
| DriverID | Identifies the driver being reviewed. | FR-16 |
| ReviewContent | Stores the submitted review. | FR-16 |
| ReviewAvailability | Indicates whether reviews are available for display. | FR-16, NFR-02 |

#### 9. Transportation Option Entity
Stores the transportation options supported by the application.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| TransportOptionID | Identifies each transportation option. | No explicit requirement; see Section 11.1. |
| TransportOptionName | Stores the name of the selected transportation option. | FR-19 |

#### 10. Fare Calculation Entity
Stores information used to calculate a distance-based proposed fare.

| Attribute | Description | Requirement Justification |
| :--- | :--- | :--- |
| FareCalculationID | Identifies each fare-calculation record. | No explicit requirement; see Section 11.1. |
| RideID | Identifies the ride associated with the calculation. | FR-21 |
| VehicleCurrentLocation | Stores the vehicle's current location used in the calculation. | FR-21 |
| PassengerDestination | Stores the passenger's specified destination. | FR-21 |
| RelevantDistance | Stores the distance determined by the system. | FR-21 |
| CalculatedFare | Stores the calculated proposed fare. | FR-21 |
| FareCalculationRule | Identifies the approved rule applied to calculate the fare. | FR-21 |

---

### 9.2 Entity Relationship Diagram (ERD) And Explanations

* One driver can publish many rides (FR-01).
* A user acting as a driver can be associated with a vehicle record (FR-09).
* One ride can receive many passenger responses (FR-03).
* One passenger can submit responses to different rides (FR-03).
* One ride can have proposed pickup-point records before a point is confirmed (FR-04).
* A passenger can share location information for an associated ride (FR-05).
* A ride can have cost-agreement records involving its driver and interested passengers (FR-06).
* A driver can have multiple submitted reviews (FR-16).
* A ride or search request can be associated with a transportation option (FR-19).
* A ride can have a distance-based fare calculation (FR-21).

> *Scope Note:* The cardinalities and table splits above are conceptual design proposals. The requirements establish the data and behaviour needed, not the final database schema or whether a driver may register multiple vehicles. These points must be validated during detailed system design.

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
* *Requirement Trace:* FR-01, FR-20, FR-22, FR-23
* *Story:* As a student driver, I want to publish a ride with my destination, departure date, departure time, available seats, and pricing category so that interested passengers can find and respond to my ride.
* *Acceptance Criteria:*
  1. *Successful ride publication (FR-01):* *Given* the driver is authenticated, *When* the driver enters a valid destination, departure date, departure time, and available-seat count and submits the ride, *Then* the system shall publish the ride and display its details in the available-rides list.
  2. *Pricing category selection (FR-20):* *Given* the driver is creating a ride, *When* the driver selects either the free or paid pricing category, *Then* the system shall record and display the selected category in the ride details.
  3. *Missing mandatory information (FR-01):* *Given* the driver has not entered all mandatory ride information, *When* the driver attempts to publish the ride, *Then* the system shall reject the submission and identify the fields requiring correction.

### User Story 2: Searching for Available Rides
* *Requirement Trace:* FR-02, FR-11, FR-19
* *Story:* As a student passenger, I want to search for rides using my destination, travel date, preferred travel time, and supported transportation option so that I can identify rides that match my travel requirements.
* *Acceptance Criteria:*
  1. *Searching for rides (FR-02):* *Given* the passenger is authenticated, *When* the passenger enters a destination and travel date and submits a search, *Then* the system shall display published rides matching the specified criteria.
  2. *Using preferred travel time (FR-11):* *Given* the passenger enters or selects a travel time, *When* the passenger submits the search, *Then* the system shall use the specified travel time when identifying matching rides.
  3. *No matching rides (FR-02):* *Given* no published rides match the passenger's search criteria, *When* the search is completed, *Then* the system shall display a message indicating that no matching rides are available.
  4. *Unsupported transportation option (FR-19):* *Given* the passenger selects a transportation option, *When* the selected option is not supported by the application, *Then* the system shall notify the passenger and request another selection.

### User Story 3: Responding to a Ride Offer
* *Requirement Trace:* FR-03, FR-06, FR-09, FR-22
* *Story:* As a student passenger, I want to view the available ride and driver information, submit a request to join the ride, and agree on the transportation cost so that I can arrange my journey with the driver.
* *Acceptance Criteria:*
  1. *Responding to a ride offer (FR-03):* *Given* the passenger is authenticated and has selected an available ride, *When* the passenger submits a response to the ride offer, *Then* the system shall record the response and make it available to the driver.
  2. *Viewing driver and vehicle information (FR-09):* *Given* the passenger opens the ride details, *When* the ride information is retrieved, *Then* the system shall display the available driver profile picture, vehicle registration number, vehicle type, and vehicle colour before seat confirmation.
  3. *Accepting a passenger request (FR-22):* *Given* the driver has received a passenger request and has an available seat, *When* the driver accepts the request, *Then* the system shall update the passenger's request status and the available-seat count.
  4. *Agreeing on transportation costs (FR-06):* *Given* the driver has proposed a transportation cost, *When* the passenger accepts or rejects the proposed cost, *Then* the system shall record the cost agreement status and make it visible to both parties.

---

## 11. Unjustified Model Elements & New Questions Raised — Stage 10

### 11.1 Elements with No Requirement Behind Them

The following elements were introduced to make the Stage 10 use cases and conceptual data model workable, but they are not explicitly justified by FR-01–FR-23 or NFR-01–NFR-04. For each item, the team must decide whether to add a supporting requirement or remove the element before finalizing the SRS.

| No. | Element Introduced | Where It Appears | Why No Requirement Currently Supports It | Team Decision (Add Req / Remove / Keep as Technical Design) |
| :- | :--- | :--- | :--- | :--- |
| 1 | UserID | User entity | The requirements do not explicitly specify a unique user identifier. | To be decided (Technical identifier / Add Req) |
| 2 | VehicleID | Vehicle entity | The requirements request vehicle information but do not specify a unique vehicle record identifier. | To be decided |
| 3 | RideID | Ride entity & related entities | The requirements imply rides must be distinguishable, but do not explicitly require a unique ride identifier. | To be decided |
| 4 | ResponseID | Passenger response entity | No requirement specifies a unique identifier for each response. | To be decided |
| 5 | ResponseDateTime | Passenger response entity | No requirement specifies storing the timestamp of when a passenger submits a response. | To be decided |
| 6 | PickupPointID | Pickup point entity | No requirement specifies a unique pickup-point identifier. | To be decided |
| 7 | LocationID | Shared location entity | No requirement specifies a unique shared-location identifier. | To be decided |
| 8 | CostAgreementID | Cost agreement entity | No requirement specifies a unique cost-agreement identifier. | To be decided |
| 9 | ReviewID | Driver review entity | No requirement specifies a unique review identifier. | To be decided |
| 10 | TransportOptionID | Transportation option entity | No requirement specifies a unique transportation-option identifier. | To be decided |
| 11 | FareCalculationID | Fare calculation entity | No requirement specifies a unique fare-calculation identifier. | To be decided |
| 12 | RideStatus | Ride entity | Requirements refer to available, active, and cancelled rides, but do not define a complete status model or permitted values. | Add Req / Define status list |
| 13 | UserRole | User entity | The system has driver and passenger actors, but no requirement explicitly specifies a stored role attribute or role-management function. | To be decided |
| 14 | ConfirmationStatus | Pickup point entity | FR-04 requires confirmation of a pickup point, but does not state it must be stored as a separate database attribute. | To be decided |
| 15 | ReviewAvailability | Driver review entity | FR-16 requires showing a message when no reviews exist, but does not specify a separate availability attribute. | To be decided (Derive from empty query instead) |
| 16 | SearchRequest entity | Search function | FR-02 and FR-11 require searching, but do not specify saving search history as stored records. | Remove unless search history is requested |
| 17 | Notifications entity | Response, cancellation & other use cases | FR-03, FR-17, and FR-18 require notifying users, but do not specify a notification-history database. | Remove or add Req |
| 18 | Separate driver–vehicle association | User & Vehicle entities | FR-09 refers to a vehicle associated with a driver, but does not define whether drivers can register multiple vehicles or how that link is maintained. | Confirm with stakeholder |

### 11.2 New Questions & Clarifications Raised by Modelling

| Issue | Relevant Requirement | Clarification Needed | Authority / Stakeholder to Confirm | Status |
| :--- | :--- | :--- | :--- | :--- |
| *Passenger identification* | FR-12 | Which identity and university-affiliation fields should the driver see? | Project sponsor / Product owner & SH-02 | Pending |
| *Location sharing* | FR-05, NFR-04 | Should passengers share GPS locations, manually entered locations, or both? | Project sponsor / Product owner & SH-01, SH-02 | Pending |
| *Fare calculation* | FR-21 | What distance source, fare rate, and calculation formula should the system use? | Project sponsor / Product owner & SH-02 | Pending |
| *Transport options* | FR-19 | Are bus, Bolt, bike, and keke all within the application scope, or only private cars? | Project sponsor / Product owner | Pending |
| *Passenger eligibility* | FR-12, FR-22 | Who qualifies to join a ride (all campus members vs. known contacts), and how will eligibility be checked? | Project sponsor, SH-01, SH-02 & university reps | Pending |
| *Ride status* | FR-17, FR-18 | What exact statuses should a ride and a passenger request have? | Product owner & Specification Editor | Pending |
| *Driver & vehicle information* | FR-07–FR-09 | Must all identification fields be present before a ride is published, or only before a passenger confirms a seat? | Project sponsor & SH-01 | Pending |
| *Cost sharing* | FR-06 | Does the system need to calculate equal cost-sharing between passengers (SH-01 CR-11), or only record a driver's proposed cost? | Project sponsor, SH-01 & SH-02 | Pending |

> *Important Requirement Gap:* SH-01 CR-11 specifically mentioned dividing shared transport costs equally by the number of passengers. Because the current FR-06 only covers a driver proposing a cost and a passenger accepting or rejecting it, automatic equal cost-sharing has *not* been assumed in the data model or user stories. Adding it requires a revised or new requirement confirmed by stakeholders.

**Rules:**
* Use only my material.
* Where a section of the standard has no content from me, write "GAP – not yet elicited" and list what I must go and find. Do not write filler. An empty section honestly marked is worth more than a paragraph you invented.
* Every requirement carries a unique stable identifier, a source (which stakeholder or which document), a rationale, and a priority.
* Include a section listing every assumption this specification depends on.

**AI Reponse:**
>**NILECARS**

**Software Requirements Specification (SRS)**
Draft v0.1 · SEN 207 Group Project · 2026/2027

Project title: NileCars – Campus & Daily Commuter Shared-Ride Coordination System

Specification standard: ISO/IEC/IEEE 29148

Document status: Draft for review and stakeholder validation

Prepared by: Specification Editor

Version: 0.1

Document-control note: This is a draft based on the material gathered and developed in the earlier project stages. It does not claim that unconfirmed requirements, assumptions or targets have been approved. Sections without sufficient evidence are marked GAP – not yet elicited.

**Document contents**
1. Introduction
2. Overall description
3. Stakeholders and user characteristics
4. System scope and context
5. Business goals and verification criteria
6. Constraints, assumptions and dependencies
7. External interface requirements
8. Functional requirements
9. Non-functional requirements
10. Business rules and data requirements
11. Use case model
12. Concrete scenarios
13. Conceptual data model
14. User stories and acceptance criteria
15. Traceability and prioritisation
16. Elements with no requirement
17. Outstanding gaps and elicitation questions
18. Approval and sign-off

**1. Introduction**
1.1 Purpose
This Software Requirements Specification defines the functional and non-functional requirements identified for NileCars, a campus and daily commuter shared-ride coordination system.

The document provides a reference for understanding the proposed system's intended functions, quality expectations, stakeholders, scope and outstanding requirements.

It is intended for the project team, specification editor, project sponsor or product owner, and stakeholders involved in validating the proposed system.

Source: SEN 207 group project material; SH-01 and SH-02 interview records; DOC-01, DOC-02 and DOC-03.

**1.2 Scope**

1.2.1 Problem framing
Nile University of Nigeria is a private university in Abuja whose students and staff commute daily along fixed routes between surrounding residential districts and the campus.

Currently, commuters rely on informal word-of-mouth and messaging channels to coordinate shared rides. This creates coordination problems, including:
- Unconfirmed identities.
- Ride information being buried in messages.
- Double bookings.
- High commercial transportation expenses.
- Empty seats in private vehicles.
Students and staff who commute between residential districts and campus therefore experience difficulties coordinating shared journeys through informal arrangements. These difficulties can result in higher transport costs and underused vehicle seats.

Source: Project problem-framing material; SH-01 and SH-02.

**1.2.2 Proposed system**

NileCars is proposed as a campus and daily commuter shared-ride coordination system.

The current requirements describe a system through which authenticated drivers can publish available rides and passengers can search for rides, respond to offers, coordinate pickup points, share locations and agree on transportation costs.

The proposed system also provides information about drivers and vehicles to help passengers make informed decisions before confirming a seat request.

Source: FR-01 to FR-23; NFR-01 to NFR-04.

**1.2.3 Intended benefits**

The project identifies four intended business goals:
1. Reduce commuter transportation expenditure.
2. Increase vehicle seat occupancy.
3. Improve ride coordination reliability.
4. Strengthen identity and safety assurance.
The verification approaches for these goals are documented in Section 5.

**1.3 Definitions and abbreviations**

| Term |	Meaning |
|------|----------|
| SRS |	Software Requirements Specification |
| FR |	Functional Requirement |
| NFR |	Non-Functional Requirement |
| SH-01 |	Undergraduate Commuter Rider interviewed |
| SH-02 |	Private Car Driver interviewed |
| DOC-01 |	Lecture Block Start/End Time document |
| DOC-02 |	Vehicle Parking Permit Status document |
| DOC-03 |	Matric/Staff ID Number document |
| MoSCoW |	Must Have, Should Have, Could Have and Won't Have prioritisation |
| GAP |	Information not yet elicited or confirmed |
| TARGET_TO_BE_AGREED |	A measurable target awaiting stakeholder approval |

**1.4 References and source material**
The following are the source materials identified in the project work:

| Reference ID |	Source |	Information provided |
|--------------|---------|-----------------------|
| SH-01 |	Undergraduate Commuter Rider interview |	Passenger experiences, ride sharing, pickup arrangements, cost sharing, safety and vehicle identification needs |
| SH-02	| Private Car Driver interview |	Ride availability, passenger responses, departure schedules, passenger eligibility, pricing and seat availability |
| DOC-01 |	Lecture schedule document |	Lecture block start and end times |
| DOC-02 |	Vehicle parking permit document |	Vehicle parking permit status |
| DOC-03 |	University identification document |	Matriculation or staff identification number |

**GAP – not yet elicited**
- Full document titles, dates, authors and versions for DOC-01 to DOC-03.
- Interview dates and interview-record versions for SH-01 and SH-02.
- The formal project sponsor or approving authority.
- Any additional university policies or institutional documents that govern campus ride-sharing.

**1.5 Document overview**
This SRS describes the system's context, users, scope, constraints, assumptions, functional requirements, non-functional requirements, use cases, scenarios, data model and acceptance criteria.

It also records unsupported model elements and outstanding questions that require stakeholder decisions.

**2. Overall description**

**2.1 Product perspective**
NileCars is proposed as a system for coordinating shared rides among students and staff commuting between surrounding residential districts and Nile University of Nigeria.

The existing problem context describes informal word-of-mouth and messaging arrangements. The proposed system is intended to provide a more organised way to publish, search for and respond to ride offers.

**Source:** Project problem framing; FR-01, FR-02 and FR-03.

**GAP – not yet elicited**
- Whether NileCars will be a web application, mobile application or both.
- Whether it will operate independently or integrate with existing university systems.
- Whether it will replace existing communication channels or operate alongside them.
- The system's deployment and hosting environment.
- Whether the system is intended for a prototype, pilot or production deployment.

**2.2 Product functions**
Based on the current requirements, the system is expected to support the following functions:

1. Publishing available rides. (FR-01)
2. Searching for available rides. (FR-02)
3. Responding to ride offers. (FR-03)
4. Agreeing on pickup points. (FR-04)
5. Sharing passenger locations. (FR-05)
6. Agreeing on transportation costs. (FR-06)
7. Displaying driver and vehicle information. (FR-07, FR-08, FR-09, FR-14, FR-15)
8. Coordinating departure times. (FR-10)
9. Supporting lecture-related travel schedules. (FR-11)
10. Identifying potential passengers. (FR-12)
11. Using landmarks as pickup locations. (FR-13)
12. Viewing driver reviews. (FR-16)
13. Managing passenger cancellations. (FR-17)
14. Allowing drivers to continue journeys after passenger cancellations. (FR-18)
15. Supporting different transportation options. (FR-19)
16. Specifying free or paid rides. (FR-20)
17. Calculating distance-based fares. (FR-21)
18. Controlling passenger acceptance and available seats. (FR-22)
19. Supporting flexible departure times. (FR-23)

**2.3 User classes and characteristics**

| User class |	Description |	Needs supported by requirements |	Source |
|------------|--------------|---------------------------------|--------|
| Driver |	A student or commuter who publishes a ride offer. |	Publish rides, specify seats, view passenger responses and manage requests. |	SH-02; FR-01, FR-12, FR-22 |
| Passenger |	A student or commuter seeking to join an available ride. |	Search for rides, respond to offers, view driver and vehicle information, agree on costs and coordinate pickup. |	SH-01; FR-02 to FR-09 |
| Driver and passenger participants |	Users associated with the same ride. |	Agree on pickup points and departure times. |	SH-01, SH-02; FR-04, FR-10 |

**GAP – not yet elicited**
- Whether university staff and students have different access privileges.
- Whether one account can act as both driver and passenger.
- Whether administrators or university transport personnel will use the system.
- User accessibility requirements and technical skill levels.
- The minimum device or internet access expected of users.

**2.4 Operating environment**
**GAP – not yet elicited**

The following details have not been established:
- Supported operating systems and browsers.
- Minimum device specifications.
- Internet connectivity requirements.
- Server and database environment.
- Location-service dependencies.
- Supported screen sizes and accessibility standards.

**2.5 Design and implementation constraints**
The project material identifies these constraints:
| ID |	Constraint |	Source |
|----|-------------|---------|
| CON-01 |	The project follows a remote-first student group workflow for SEN 207 (2026/2027). |	Project material |
| CON-02 |	The SRS must follow the structure and traceability expectations of ISO/IEC/IEEE 29148. |	Project material |
| CON-03 |	Unconfirmed information must not be presented as an approved requirement. |	Project material |
| CON-04 |	Unconfirmed numerical targets must use TARGET_TO_BE_AGREED. |	Project material |

**GAP – not yet elicited**
- Programming-language and technology constraints.
- University IT infrastructure restrictions.
- Budget and implementation-time limits.
- Applicable data protection and institutional security policies.
- Any restrictions on third-party mapping or location services.

**3. Stakeholders and user characteristics**
**3.1 Identified stakeholders**

| Stakeholder ID |	Stakeholder |	Category |	Wants and needs |	Fears and risks |	Reachable |
|----------------|--------------|----------|------------------|-----------------|-----------|
| SH-01 |	Undergraduate Commuter Rider |	User |	Affordable, predictable seat to campus. |	Being stranded or riding with unverified drivers. |	Yes |
| SH-02 |	Private Car Driver |	User |	Offset high commuting and fuel expenses by sharing rides. |	Liability and accidents. |	Yes |

The stakeholder material also identifies a specific need for SH-01 to view verified driver status and remaining seats.

**Source:** Stakeholder identification material.

**3.2 Stakeholders requiring further identification**
**GAP – not yet elicited**

The following potentially relevant stakeholders have not been formally identified or interviewed in the available project material:
- Project sponsor or product owner.
- University management.
- University transport or campus security representatives.
- University IT personnel.
- Data protection or information security representatives.
- Additional student passengers.
- Additional private-car drivers.
- Staff commuters.
- System administrators.

These stakeholders may have authority over institutional access, passenger eligibility, vehicle clearance, identity verification and privacy rules.

**4. System scope and context**
**4.1 In-scope functions**
The current proposed scope includes the functions listed in Section 2.2, subject to the priority classifications and outstanding clarifications in this document.

**4.2 Out-of-scope or not currently established**
The following items have not been established as current system requirements:

| Candidate |	Reason |	Source |
|-----------|--------|---------|
| Managing traffic difficulties |	Traffic was identified as a problem, but no specific system solution was established. |	SH-01 CR-02; SH-02 CR-02 |
| A specific Maitama route |	A particular route does not establish a general system function. |	SH-02 CR-06 |
| "A precise flexible-departure rule based on ""It depends""" |	The statement does not define a testable system behaviour. |	SH-01 CR-08 |
| "A departure rule based on ""Whenever I'm bored""" |	The statement describes personal behaviour, not a defined scheduling rule. |	SH-02 CR-08 |
| Automatic alternative-ride matching after cancellation |	SH-01 indicated that she finds her own alternative ride. |	SH-01 CR-05 |
| Automatic access to university lecture timetables |	The source supports lecture-related schedules but not system integration. |	SH-02 CR-01 |

**4.3 Context boundary**
**GAP – not yet elicited**

A verified system-context diagram showing the NileCars boundary and its external actors or systems has not been supplied.

The team must establish whether the system interacts with:
- University identity or student-record systems.
- University timetable systems.
- Vehicle permit records.
- GPS or mapping services.
- Email, SMS or push-notification services.

These integrations must not be treated as approved features until confirmed.

**5. Business goals and verification criteria**
The project material identifies four business goals.

| Goal ID |	Business goal |	Verification approach |	Status |
|---------|---------------|-----------------------|--------|
| BG-01 |	Reduce commuter transportation expenditure. |	Compare average daily or monthly commuting costs reported by participating students and staff against baseline commercial transport costs. |	Baseline and target not yet established. |
| BG-02 |	Increase vehicle seat occupancy. |	Measure average occupied seats per private commute trip along fixed routes against baseline occupancy. |	Baseline and target not yet established. |
| BG-03 |	Improve ride coordination reliability. |	Track scheduling conflicts, double bookings and unfulfilled ride arrangements against current informal coordination baselines. |	Baseline and target not yet established. |
| BG-04 |	Strengthen identity and safety assurance. |	Track the proportion of trips taken with confirmed participant identity against baseline informal coordination. |	Identity-confirmation rules and target not yet established. |

**GAP – not yet elicited**

The project must obtain baseline measurements, define the measurement period and agree numerical success targets with the project sponsor or product owner. No numerical business-goal targets are approved in this draft.

**6. Assumptions and dependencies**
This section records assumptions on which the current specification depends. They are not automatically approved facts.

**6.1 Assumptions**
| ID |	Assumption |	Related requirement or source |	Validation needed |
|----|-------------|--------------------------------|-------------------|
| ASM-01 |	The intended users include students and staff who commute between residential districts and Nile University of Nigeria. |	Project problem framing |	Confirm with project sponsor. |
| ASM-02 |	Drivers and passengers will be authenticated before using the relevant ride functions. |	FR-01, FR-02, FR-03 |	Confirm the authentication method and user eligibility. |
| ASM-03 |	A driver can publish a ride offer containing destination, departure date, departure time and available seats. |	FR-01 |	Confirm with SH-02 and project sponsor. |
| ASM-04 |	Passengers can search for rides using destination and travel date. |	FR-02 |	Confirm with SH-01. |
| ASM-05 |	Driver and vehicle information will be available for display before passenger seat confirmation. |	FR-07 to FR-09, FR-14, FR-15 |	Confirm mandatory fields and completeness rules. |
| ASM-06 |	A passenger's shared location should only be available to authorised users associated with the ride. |	FR-05, NFR-04 |	Confirm access permissions and sharing method. |
| ASM-07 |	Drivers and passengers can communicate proposed pickup points and departure times through the system. |	FR-04, FR-10 |	Confirm the communication mechanism. |
| ASM-08 |	A driver can choose whether a ride is free or paid. |	FR-20 |	Confirm pricing policy with SH-01, SH-02 and sponsor. |
| ASM-09 |	The application may support different transport options. |	FR-19 |	Confirm whether the scope includes bus, Bolt, bike and keke or only private cars. |
| ASM-10 |	A driver may continue a journey after a passenger cancels. |	FR-18 |	Confirm cancellation and journey rules. |
| ASM-11 |	Lecture-related travel times can be entered or selected manually. |	FR-11 |	Confirm with SH-02. |
| ASM-12 |	Distance-based fare calculation may be supported if a fare rule is approved. |	FR-21 |	Obtain the fare formula and distance source. |

**6.2 Dependencies**
| ID |	Dependency |	Related requirement |	Status |
|----|-------------|----------------------|--------|
| DEP-01 |	Authentication capability. |	FR-01, FR-02, FR-03, FR-05 |	Implementation method not yet elicited. |
| DEP-02 |	Driver and vehicle information records. |	FR-07, FR-08, FR-09, FR-14, FR-15 |	Data source and verification method not yet elicited. |
| DEP-03 |	Location information capability. |	FR-05, FR-21, NFR-04 |	GPS versus manual entry not yet decided. |
| DEP-04 |	Approved fare-calculation rule. |	FR-21 |	Not yet supplied. |
| DEP-05 |	Passenger eligibility policy. |	FR-12, FR-22 |	Not yet approved. |
| DEP-06 |	University affiliation information. |	FR-12, DOC-03 |	Verification method not yet defined. |
| DEP-07 |	University timetable information, if integration is later required. |	FR-11, DOC-01 |	No integration requirement established. |
| DEP-08 |	Vehicle parking permit information, if campus clearance is required. |	DOC-02 |	No system requirement for checking permit status established. |

**7. External interface requirements**
**7.1 User interfaces**
The current requirements imply that users will interact with functions for posting, searching, responding, viewing ride details, sharing locations and managing ride information.

| Interface function |	Supporting requirement |
|--------------------|-------------------------|
| Ride-posting interface |	FR-01 |
| Ride-search interface |	FR-02 |
| Ride-response interface |	FR-03 |
| Pickup-point communication interface |	FR-04 |
| Location-sharing interface |	FR-05 |
| Cost-agreement interface |	FR-06 |
| Driver and vehicle details interface |	FR-07, FR-08, FR-09, FR-14, FR-15 |
| Departure-time coordination interface |	FR-10 |
| Lecture-related travel-time interface |	FR-11 |
| Passenger response information interface |	FR-12 |
| Landmark entry interface |	FR-13 |
| Driver reviews interface |	FR-16 |
| Cancellation interface |	FR-17, FR-18 |
| Transportation-option selection interface |	FR-19 |
| Pricing selection interface |	FR-20 |
| Fare calculation interface |	FR-21 |
| Seat and passenger request management interface |	FR-22 |
| Flexible departure entry interface |	FR-23 |

**GAP – not yet elicited**
- Screen layouts and navigation structure.
- Input-field formats and validation messages beyond those already stated.
- Accessibility and language requirements.
- Interface prototypes or approved wireframes.
- Whether the interface is mobile, web or both.

**7.2 Hardware interfaces**
**GAP – not yet elicited**

No specific hardware interface requirements have been supplied.

**7.3 Software interfaces**
**GAP – not yet elicited**

No confirmed external software interfaces have been supplied. In particular, integration with university identity, timetable, parking-permit, mapping or messaging systems has not been approved.

**7.4 Communications interfaces**
**GAP – not yet elicited**

The communication protocols, network requirements and notification delivery mechanisms have not been established.

**8. Functional requirements**
Each requirement below has a unique identifier, source, rationale and priority. The detailed trigger, precondition, behaviour, output and exception specifications are retained from the earlier requirements work.

**8.1 Must Have**
| ID |	Requirement |	Source |	Rationale |	Priority |
|----|--------------|--------|------------|----------|
| FR-01 |	Post available rides |	SH-02 CR-04 |	Drivers must be able to publish ride availability so passengers can find rides. |	Must |
| FR-02 |	Search for available rides |	SH-01 CR-04; SH-02 CR-03 |	Supports the core passenger need to find available shared rides. |	Must |
| FR-03 |	Respond to ride offers |	SH-02 CR-04 |	Allows passengers to express interest in published rides. |	Must |
| FR-04 |	Agree on pickup points |	SH-01 CR-07; SH-02 CR-07 |	Provides a way for drivers and passengers to coordinate where they will meet. |	Must |
| FR-05 |	Share passenger locations |	SH-02 CR-07 |	Supports pickup coordination by making passenger location information available to the associated driver. |	Must |
| FR-06 |	Agree on transportation costs |	SH-01 CR-12; SH-02 CR-11 |	Allows the driver and passenger to establish the cost arrangement before departure. |	Must |
| FR-09 |	Display driver and vehicle information |	SH-01 CR-10, CR-13–CR-16 |	Gives passengers driver and vehicle information before confirming a seat request. |	Must |
| FR-07 |	Display vehicle registration numbers |	SH-01 CR-13 |	Supports identification of the vehicle associated with the ride. |	Must; child of FR-09 |
| FR-08 |	Display vehicle types |	SH-01 CR-15 |	Helps passengers identify the vehicle associated with the ride. |	Must; child of FR-09 |

**FR-01: Post available rides**

**Statement:** The system shall allow an authenticated driver to create and publish a ride offer by entering the destination, departure date and time, and available seats.

**Source:** SH-02 CR-04.
**Rationale:** A driver must be able to communicate ride availability to potential passengers.
**Priority:** Must.

**Part---Specification**
* Trigger:	Driver selects the option to post a ride.
* Precondition:	Driver is authenticated and has access to the ride-posting function.
* Behaviour:	The system shall accept the destination, departure date, departure time and available-seat information and validate the required fields.
* Output/effect:	A successfully submitted ride shall appear in the list of available rides with its details.
* Exception:	If mandatory information is missing or invalid, the system shall reject the submission and identify the fields requiring correction.

**FR-02: Search for available rides**
**Statement:** The system shall allow an authenticated passenger to search for available rides using a specified destination and travel date.

**Source:** SH-01 CR-04; SH-02 CR-03.
**Rationale:** Passengers need to identify rides that match their intended journey.
**Priority:** Must.

**Part---Specification**
* Trigger:	Passenger submits a ride-search request.
* Precondition:	Passenger is authenticated and the ride-search function is available.
* Behaviour:	The system shall compare the search criteria against published rides and identify matching available rides.
* Output/effect:	The system shall display matching rides with their available ride details.
* Exception:	If no matching rides exist, the system shall display a message indicating that no available rides match the search criteria.

**FR-03: Respond to ride offers**
**Statement:** The system shall allow an authenticated passenger to submit a response to an available ride offer.

**Source:** SH-02 CR-04.
**Rationale:** Passengers need a way to communicate their interest in joining a published ride.
**Priority:** Must.

**Part---Specification**
* Trigger:	Passenger selects a published ride and submits a response.
* Precondition :	Passenger is authenticated and the selected ride is published and available.
* Behaviour :	The system shall record the passenger's response and associate it with the selected ride.
* Output/effect :	The system shall display confirmation of the submitted response and make the response available to the driver.
* Exception:	If the ride is no longer available or the response cannot be submitted, the system shall notify the passenger and shall not record a successful response.

**FR-04: Agree on pickup points**
**Statement:** The system shall allow a driver and a passenger to propose and confirm a pickup point for a selected ride.

**Source:** SH-01 CR-07; SH-02 CR-07.
**Rationale:** Both parties need to establish a mutually agreed meeting point.
**Priority:** Must.

**Part---Specification**
* Trigger:	A driver or passenger submits a proposed pickup point for a ride.
* Precondition:	The ride exists and the driver and passenger are associated with the ride.
* Behaviour:	The system shall allow the proposed pickup point to be communicated to the other party and allow either party to confirm or propose an alternative.
* Output/effect:	The system shall display the mutually confirmed pickup point to both parties.
* Exception:	If the parties have not agreed on a pickup point, the system shall indicate that the pickup point remains unconfirmed.

**FR-05: Share passenger locations**
**Statement:** The system shall allow an authenticated passenger to submit their current location to the driver associated with a selected ride for pickup coordination.

**Source:** SH-02 CR-07.
**Rationale:** Sharing passenger location information supports pickup coordination.
**Priority:** Must.

**Part---Specification**
* Trigger:	Passenger selects the option to share their location.
* Precondition:	Passenger is authenticated, associated with the selected ride and has granted the necessary location permission.
* Behaviour:	The system shall obtain or accept the passenger's location and make it available to the associated driver.
* Output/effect:	The driver shall be able to view the shared passenger location.
* Exception:	If location permission is denied or location information cannot be obtained, the system shall notify the passenger and allow another location-sharing method, if supported.
* Clarification: SH-02 described sending location details through text messages. GPS-based location sharing, manual location entry or both must be confirmed.

**FR-06: Agree on transportation costs**
**Statement:** The system shall allow a driver to propose a transportation cost for a ride and allow the associated passenger to accept or reject the proposed cost before departure.

**Source:** SH-01 CR-12; SH-02 CR-11.
**Rationale:** Both parties need to know whether the proposed transportation cost has been accepted.
**Priority:** Must.

**Part---Specification**
* Trigger:	Driver submits a proposed transportation cost.
* Precondition:	A ride has been created and a passenger has expressed interest in joining it.
* Behaviour:	The system shall display the proposed cost and allow the passenger to accept or reject it.
* Output/effect:	The system shall record the cost agreement status and make it visible to both parties.
* Exception:	If the passenger rejects the proposed cost or no agreement is reached, the system shall indicate that the cost remains unconfirmed.

**FR-09: Display driver and vehicle information**
**Statement:** The system shall display the driver's profile picture, vehicle registration number, vehicle colour and vehicle type on the ride details screen before the passenger confirms a seat request.

**Source:** SH-01 CR-10, CR-13–CR-16.
**Rationale:** Passengers need identifying information about the driver and vehicle before confirming a ride.
**Priority:** Must.

**Part---Specification**
* Trigger:	Passenger opens the details of an available ride.
* Precondition:	The ride is associated with a driver and a registered vehicle record.
* Behaviour:	The system shall retrieve and display the available driver and vehicle information.
* Output/effect:	The passenger shall be able to view the driver's profile picture and the specified vehicle information before confirming a seat request.
* Exception:	If any required information is missing, the system shall identify the missing information and prevent confirmation until the required information is available.
* Parent/child relationship: FR-09 is the parent requirement for FR-07, FR-08, FR-14 and FR-15. These child requirements should not be double-counted as separate features.

**FR-07: Display vehicle registration numbers**
**Statement:** The system shall display the registration number associated with a driver's vehicle on the ride details screen before the passenger confirms a seat request.

**Source:** SH-01 CR-13.
**Rationale:** Vehicle registration information helps passengers identify the intended vehicle.
**Priority:** Must; child of FR-09.

**Part---Specification**
* Trigger:	Passenger opens the details of an available ride.
* Precondition:	The ride has an associated vehicle registration number.
* Behaviour:	The system shall retrieve and display the vehicle registration number.
* Output/effect:	The passenger shall be able to view the registration number before confirming the seat request.
* Exception:	If the registration number is unavailable, the system shall indicate that the vehicle identification information is incomplete and prevent the ride from being confirmed until the required information is provided.

**FR-08: Display vehicle types**
**Statement:** The system shall display the type of vehicle associated with an available ride on the ride details screen before the passenger confirms a seat request.

**Source:** SH-01 CR-15.
**Rationale:** Vehicle type helps passengers identify the intended vehicle.
**Priority:** Must; child of FR-09.

**Part---Specification**
* Trigger:	Passenger opens an available ride's details.
* Precondition:	The ride has an associated vehicle type.
* Behaviour:	The system shall retrieve and display the vehicle type.
* Output/effect:	The passenger shall be able to identify the vehicle type before confirming a seat request.
* Exception:	If vehicle type information is unavailable, the system shall display an appropriate information-unavailable message.

**8.2 Should Have**
| ID |	Requirement |	Source |	Rationale |	Priority |
|----|--------------|--------|------------|----------|
| FR-10 |	Coordinate departure times |	SH-01 CR-03 |	Allows drivers and passengers to coordinate departure arrangements. |	Should |
| FR-11 |	Support lecture-related travel schedules |	SH-02 CR-01 |	Supports users whose commuting times are influenced by lecture schedules. |	Should |
| FR-12 |	Identify potential passengers |	SH-01 CR-09; SH-02 CR-09 |	Helps drivers view information about passengers responding to ride offers. |	Should |
| FR-13 |	Identify pickup points using landmarks |	SH-01 CR-06 |	Allows familiar landmarks to be used when identifying pickup points. |	Should |
| FR-14 |	Display vehicle colours |	SH-01 CR-14 |	Provides additional vehicle identification information. |	Should; child of FR-09 |
| FR-15 |	Display drivers' profile pictures |	SH-01 CR-16 |	Provides a visual means of identifying the driver. |	Should; child of FR-09 |
| FR-16 |	View driver reviews |	SH-01 CR-17 |	Allows passengers to view submitted information about driver performance. |	Should |
| FR-17 |	Manage ride cancellations and alternative arrangements |	SH-01 CR-05 |	Allows a passenger to cancel an accepted ride arrangement and informs the driver. |	Should |
| FR-18 |	Allow drivers to continue journeys after cancellations |	SH-02 CR-05 |	Prevents a passenger cancellation from automatically cancelling the driver's ride. |	Should |

**FR-10: Coordinate departure times**
**Statement:** The system shall allow drivers and passengers associated with a ride to propose and agree on a departure time before the ride begins.

**Source:** SH-01 CR-03.
**Rationale:** Different lecture closing times can affect when passengers are ready to travel.
**Priority:** Should.

**Part---Specification**
* Trigger:	A driver or passenger submits a proposed departure time.
* Precondition:	A ride has been published and passengers have expressed interest.
* Behaviour:	The system shall communicate the proposed departure time to the other associated party and allow confirmation or submission of an alternative time.
* Output/effect:	The system shall display the agreed departure time to the driver and participating passengers.
* Exception:	If no agreement is reached, the system shall indicate that the departure time remains unconfirmed.

**FR-11: Support lecture-related travel schedules**
**Statement:** The system shall allow users to enter or select travel times corresponding to their lecture schedules when searching for or publishing rides.

**Source:** SH-02 CR-01.
**Rationale:** Lecture schedules influence the travel times of student commuters.
**Priority:** Should.

**Part---Specification**
* Trigger:	A driver or passenger enters travel-schedule information.
* Precondition:	The user is authenticated and has access to the ride-posting or searching function.
* Behaviour:	The system shall accept the specified travel date and time and use them when identifying or publishing matching rides.
* Output/effect:	The system shall display rides matching the specified travel schedule.
* Exception:	If no rides match the specified schedule, the system shall display a no-matching-rides message.
* Clarification: Automatic access to university timetables has not been established. The current requirement is limited to manually entered or selected times.

**FR-12: Identify potential passengers**
**Statement:** The system shall allow a driver to view the identity and university affiliation information of passengers who have responded to the driver's ride offer, subject to the agreed passenger eligibility rules.

**Source:** SH-01 CR-09; SH-02 CR-09.
**Rationale:** Drivers need information about responding passengers before deciding whether to accept their requests.
**Priority:** Should.

**Part---Specification**
* Trigger:	Driver opens the passenger responses associated with a ride.
* Precondition:	At least one passenger has responded to the ride offer.
* Behaviour:	The system shall retrieve and display the available identifying information for each responding passenger.
* Output/effect:	The driver shall be able to view the list of responding passengers and their available identification information.
* Exception:	If no passengers have responded, the system shall display an empty-response message.
* Clarification: The exact identity details and passenger eligibility rules must be confirmed.

**FR-13: Identify pickup points using landmarks**
**Statement:** The system shall allow users to enter a recognised landmark as a pickup location when proposing a meeting point.

**Source:** SH-01 CR-06.
**Rationale:** Landmarks can help drivers and passengers identify meeting points.
**Priority:** Should.

**Part---Specification**
* Trigger:	Driver or passenger enters a pickup location.
* Precondition:	A ride exists and the user is authorised to propose a pickup point.
* Behaviour:	The system shall accept and store the landmark entered as the proposed pickup location.
*Output/effect:	The proposed landmark shall be displayed in the ride's pickup-point information.
* Exception:	If the location cannot be accepted or is incomplete, the system shall request a valid location entry.

**FR-14: Display vehicle colours**
**Statement:** The system shall display the registered colour of the vehicle associated with an available ride before a passenger confirms a seat request.

**Source:** SH-01 CR-14.
**Rationale:** Vehicle colour provides an additional means of identifying the intended vehicle.
**Priority:** Should; child of FR-09.

**Part---Specification**
* Trigger:	Passenger opens the ride details.
* Precondition:	The ride has an associated vehicle record containing its colour.
* Behaviour:	The system shall retrieve and display the vehicle colour.
* Output/effect:	The passenger shall be able to view the vehicle colour before confirming a seat request.
* Exception:	If the colour is unavailable, the system shall indicate that the information is unavailable.

**FR-15: Display drivers' profile pictures**
**Statement:** The system shall display the profile picture associated with a driver on the ride details screen before the passenger confirms a seat request.

**Source:** SH-01 CR-16.
**Rationale:** A profile picture provides additional information to help passengers identify the driver.
**Priority:** Should; child of FR-09.

**Part---Specification**
* Trigger:	Passenger opens an available ride's details.
* Precondition:	The driver has an associated profile picture.
* Behaviour:	The system shall retrieve and display the driver's profile picture.
* Output/effect:	The passenger shall be able to view the driver's profile picture.
* Exception:	If the profile picture is unavailable, the system shall display an appropriate placeholder and indicate that the picture is unavailable.

**FR-16: View driver reviews**
**Statement:** The system shall allow passengers to view submitted reviews associated with a driver before confirming a seat request.

**Source:** SH-01 CR-17.
**Rationale:** Driver reviews provide passengers with additional information when considering a ride.
**Priority:** Should.

**Part---Specification**
* Trigger:	Passenger selects the driver's reviews option.
* Precondition:	The driver has at least one submitted review.
* Behaviour:	The system shall retrieve and display the reviews associated with the selected driver.
* Output/effect:	The passenger shall be able to read the available driver reviews.
* Exception:	If the driver has no reviews, the system shall display a message indicating that no reviews are available.

**FR-17: Manage ride cancellations and alternative arrangements**
**Statement:** The system shall allow a passenger to cancel an accepted ride arrangement and record the cancellation status.

**Source:** SH-01 CR-05.
**Rationale:** Passengers need a way to communicate that they will no longer participate in an accepted ride arrangement.
**Priority:** Should.

**Part---Specification**
* Trigger:	Passenger selects the cancel-ride option.
* Precondition:	The passenger has an accepted ride arrangement that has not yet started.
* Behaviour:	The system shall update the passenger's ride status to cancelled and notify the associated driver.
* Output/effect:	The system shall display the updated cancellation status and make the driver aware of the cancellation.
**Exception:**	If the ride has already started or cancellation is not permitted under the applicable rules, the system shall reject the request and display the reason.
Scope clarification: Automatic alternative-ride matching is not included. SH-01 indicated that she finds her own alternative ride.

**FR-18: Allow drivers to continue journeys after cancellations**
**Statement:** The system shall allow a driver to retain an active ride offer or proceed with the journey after a passenger cancels their participation, provided the driver has not cancelled the ride.

**Source:** SH-02 CR-05.
**Rationale:** A passenger cancellation should not automatically prevent the driver from continuing the journey.
**Priority:** Should.

**Part---Specification**
* Trigger:	A passenger cancels their participation in a ride.
* Precondition:	The driver has an active ride and the journey has not been cancelled by the driver.
* Behaviour:	The system shall update the affected passenger's status without automatically cancelling the driver's ride.
* Output/effect:	The driver shall be able to view the updated ride status and continue with the journey.
* Exception:	If the driver cancels the ride or the journey cannot proceed under the applicable rules, the system shall update the ride status and notify affected passengers.

**8.3 Could Have**
| ID |	Requirement |	Source |	Rationale |	Priority |
|----|--------------|--------|------------|----------|
| FR-19 |	Support different transportation options |	SH-01 CR-01 |	Accommodates different transport preferences, subject to the final system scope. |	Could |
| FR-20 |	Allow drivers to offer free or paid rides |	SH-02 CR-10 |	Allows drivers to identify the pricing category of a ride. |	Could |
| FR-21 |	Calculate distance-based fares |	SH-02 CR-10 |	Supports a distance-based pricing approach if an approved fare rule is supplied. |	Could |
| FR-22 |	Control passenger acceptance and available seats |	SH-02 CR-12 |	Gives drivers control over available seats and passenger requests. |	Could |
| FR-23 |	Support flexible departure times |	SH-02 CR-08 |	Allows drivers to specify a departure date and time of their choice. |	Could |

 FR-19: Support different transportation options

**Statement:** The system shall allow users to select a transportation option from the transport modes supported by the application when creating or searching for a journey.

**Source:** SH-01 CR-01.
**Rationale:** The interviewee uses different transportation options, suggesting a possible need to accommodate different transport modes.
**Priority:** Could.

**Part---Specification**
* Trigger: 	User selects the transportation option when creating or searching for a journey.
* Precondition: 	User is authenticated and the transportation-selection function is available.
* Behaviour: 	The system shall display the supported transportation options and allow the user to select one.
* Output/effect: 	The selected transportation option shall be associated with the journey or search request.
* Exception: 	If the selected option is not supported, the system shall notify the user and request another selection.
* Clarification: The interview mentions bus, Bolt, bike and keke. The project sponsor must confirm whether all four modes are within the application's scope.

**FR-20: Allow drivers to offer free or paid rides**
Statement: The system shall allow a driver to specify whether a published ride is free or paid when creating a ride offer.

**Source:** SH-02 CR-10.
**Rationale:** The driver identified both free and paid ride arrangements as possible options.
**Priority:** Could.

**Part---Specification**
* Trigger:	Driver selects the ride-pricing option when creating a ride.
* Precondition:	Driver is authenticated and has initiated the ride-posting process.
* Behaviour:	The system shall allow the driver to select either free or paid and record the selected pricing category.
* Output/effect:	The selected pricing category shall be displayed in the published ride details.
* Exception:	If the driver does not select a pricing category, the system shall request the missing information before publishing the ride.

**FR-21: Calculate distance-based fares**
**Statement:** The system shall calculate the proposed transportation fare using the distance between the vehicle's current location and the passenger's specified destination, based on an approved fare-calculation rule.

**Source: SH-02 CR-10.
**Rationale: The interviewee identified distance as a possible basis for charging passengers.
**Priority: Could.

**Part---Specification**
* Trigger:	Driver requests a distance-based fare calculation.
* Precondition:	The vehicle's current location, passenger's destination and approved fare-calculation rule are available.
* Behaviour:	The system shall determine the relevant distance and apply the approved fare-calculation rule.
* Output/effect:	The system shall display the calculated proposed fare to the driver for review and communication to the passenger.
* Exception:	If location information or the approved fare-calculation rule is unavailable, the system shall not generate a calculated fare and shall notify the driver.
* Clarification: The interview does not specify a rate per kilometre, minimum fare or pricing formula. These must be agreed before the requirement can be fully verified.

**FR-22: Control passenger acceptance and available seats**
Statement: The system shall allow a driver to specify the number of available passenger seats and accept or reject passenger requests for those seats.

**Source:** SH-02 CR-12.
**Rationale:** Drivers need to control how many passengers can join a ride.
**Priority:** Could.

**Part---Specification**
* Trigger:	Driver creates a ride or receives a passenger request.
* Precondition:	Driver is authenticated and has an active ride offer.
* Behaviour:	The system shall allow the driver to specify available seats and accept or reject passenger requests, subject to the approved passenger eligibility rules.
* Output/effect:	The system shall update the available-seat count and display the passenger request status.
* Exception:	If a request exceeds the remaining available seats or violates the eligibility rules, the system shall prevent acceptance and notify the driver.

**FR-23: Support flexible departure times**
**Statement:** The system shall allow a driver to specify a departure date and time of their choice when publishing a ride offer, rather than requiring the departure time to follow a fixed lecture schedule.

**Source:** SH-02 CR-08.
**Rationale:** Driver-controlled departure times may accommodate non-routine journeys.
**Priority:** Could.

**Part---Specification**
* Trigger:	Driver enters the departure details when creating a ride.
* Precondition:	Driver is authenticated and has initiated the ride-posting process.
* Behaviour:	The system shall accept a valid departure date and time specified by the driver.
* Output/effect:	The selected departure date and time shall be displayed in the published ride details.
* Exception:	If the departure date or time is invalid or does not satisfy the agreed scheduling rules, the system shall reject the entry and request correction.
* Clarification: "Whenever I'm bored" does not establish a specific scheduling rule. The broader interpretation of driver-controlled departure times requires validation with SH-02.

**9. Non-functional requirements**
The following non-functional requirements have been identified. Their target values remain unapproved.
| ID |	Quality attribute |	Source |	Rationale |	Priority |
|----|--------------------|--------|------------|----------|
| NFR-01 |	Safety |	SH-01 CR-10, CR-13–CR-16 |	Passengers need required driver and vehicle identification information before confirming a ride. |	Must |
| NFR-02 |	Trust and transparency |	SH-01 CR-10, CR-17 |	Passengers need access to driver identification information and submitted reviews, where available. |	Must |
| NFR-03 |	Usability |	SH-01, SH-02 |	Users should be able to post, search for and respond to rides without assistance. |	Should |
| NFR-04 |	Privacy and access control |	SH-02 CR-07 |	Passenger location information should only be available to authorised users. |	Should |

**9.1 NFR-01: Safety**
**Statement:** The system shall make the required driver and vehicle identification information available to passengers before they confirm a seat request.

**Source:** SH-01 CR-10, CR-13–CR-16.
**Rationale:** The passenger stated that trust and personal safety are important when choosing someone to share a ride with.

| Element |	Specification |
|---------|---------------|
| Quality | attribute	Safety |
| Metric |	Percentage of eligible ride listings displaying all mandatory driver and vehicle identification fields. |
| Target value |	TARGET_TO_BE_AGREED |
| Measurement condition |	Test all eligible ride listings before seat confirmation and verify the presence of the required identification information. |

**9.2 NFR-02: Trust and transparency**
**Statement:** The system shall make available the driver's identification information and submitted driving reviews, where available, before a passenger confirms a seat request.

**Source:** SH-01 CR-10, CR-17.
**Rationale:** Driver information and submitted reviews can help passengers make informed decisions.

| Element |	Specification |
|---------|---------------|
| Quality | attribute	Trust and transparency |
| Metric |	Percentage of eligible driver profiles for which the required identification and available review information can be successfully retrieved and displayed. |
| Target value |	TARGET_TO_BE_AGREED |
| Measurement condition |	Test a representative sample of driver profiles, including profiles with reviews and profiles without reviews, before seat confirmation. |

**Clarification:** The earlier wording used "verified identification information". The current source material establishes a need for driver identification information, but does not establish the identity-verification process. Verification must be confirmed before it is included as an implemented system capability.

**9.3 NFR-03: Usability**
**Statement:** The system shall enable users to complete the ride-posting, ride-searching and ride-response tasks using the available interface without requiring assistance from another person.

**Source:** SH-01; SH-02.
**Rationale:** Users need to complete the core ride-sharing tasks independently.

| Element |	Specification |
|---------|---------------|
| Quality | attribute	Usability |
| Metric 1 |	Percentage of users who successfully complete each specified task without assistance. |
| Metric 2 |	Time taken to complete each specified task. |
| Target value |	TARGET_TO_BE_AGREED for both metrics. |
| Measurement condition |	Conduct usability tests with representative student drivers and passengers performing ride posting, ride searching and ride responding. |

**9.4 NFR-04: Privacy and access control**
**Statement:** The system shall restrict access to passengers' shared location information to the driver associated with the relevant ride and other users explicitly authorised to access that information.

**Source:** SH-02 CR-07.
**Rationale:** Passenger location information should not be accessible to unrelated users.

| Element |	Specification |
|---------|---------------|
| Quality | attribute	Privacy and access control |
| Metric 1 |	Number of successful unauthorised attempts to access passenger location information. |
| Metric 2 |	Percentage of authorised location-access requests successfully processed. |
| Target value |	TARGET_TO_BE_AGREED for both metrics. |
| Measurement condition |	Conduct access-control tests using authorised drivers, unrelated drivers, unrelated passengers and unauthenticated users attempting to access shared location information. |

**9.5 TARGET_TO_BE_AGREED register**
The suggested ranges below are proposals from the earlier requirements work, not approved requirements.

|Requirement |	Metric |	Target in SRS |	Suggested range only |	Authority to set target |
|------------|---------|----------------|----------------------|--------------------------|
| NFR-01 |	Complete driver/vehicle information displayed |	TARGET_TO_BE_AGREED |	95%–100% |	Project sponsor/product owner, passenger representatives and campus security |
| NFR-02 |	Required driver information and available reviews displayed |	TARGET_TO_BE_AGREED |	90%–100% |	Project sponsor/product owner, SH-01 and drivers |
| NFR-03 |	Unassisted task completion rate |	TARGET_TO_BE_AGREED |	85%–95% |	Project sponsor/product owner, SH-01, SH-02 and usability testers |
| NFR-03 |	Time to search, post and respond |	TARGET_TO_BE_AGREED |	Search: 30–90 seconds; posting: 1–3 minutes; response: 15–60 seconds |	Project sponsor/product owner and usability testers |
| NFR-04 |	Successful unauthorised access attempts |	TARGET_TO_BE_AGREED | 	Zero successful attempts in the defined test suite	Project sponsor/product owner and campus IT security |
| NFR-04 |	Successful authorised access requests |	TARGET_TO_BE_AGREED |	95%–100%	Project sponsor/product owner and campus IT/security |

**Evidence required before approval:**
- SH-01's safety and identification concerns.
- Driver and passenger feedback.
- Campus security and university data protection policies.
- Prototype usability tests.
- Location-access and permission tests.
- A defined test environment and representative test cases.

**10. Business rules and data requirements**
**10.1 Business rules**
The following rules are supported by the current interviews or functional requirements. Some still require approval.

| Rule ID |	Business rule |	Source |	Status |
|---------|---------------|--------|---------|
| BR-01 | A driver must be authenticated to publish a ride. |	FR-01 |	Included in requirement |
| BR-02 |	A passenger must be authenticated to search for and respond to ride offers. |	FR-02, FR-03 |	Included in requirement |
| BR-03 |	A passenger and driver must agree on a pickup point for it to be treated as confirmed. |	FR-04 |	Included in requirement |
| BR-04	|Passenger location information is to be made available to the associated driver and other explicitly authorised users only. |	FR-05, NFR-04 |	Included in requirement |
| BR-05 |	A proposed transportation cost must be accepted or rejected by the associated passenger. |	FR-06 |	Included in requirement |
| BR-06 |	Required driver and vehicle information must be available before seat confirmation. |	FR-07, FR-08, FR-09, FR-14, FR-15 |	Included in requirement; completeness policy requires validation |
| BR-07 |	A passenger cancellation must not automatically cancel the driver's ride. |	FR-17, FR-18 |	Included in requirement |
| BR-08 |	A driver may accept passenger requests only within the available-seat limit and approved eligibility rules. |	FR-22 |	Eligibility rules require confirmation |
| BR-09 |	A ride may be identified as free or paid. |	FR-20 |	Could Have; pricing policy requires confirmation |
| BR-10 |	Distance-based fares may only be calculated using an approved fare-calculation rule. |	FR-21 |	Could Have; fare rule not yet supplied |

**10.2 Extracted data items**
| Data item |	Source document |	Purpose recorded in project material |
|-----------|-----------------|--------------------------------------|
| Matriculation/staff ID number |	DOC-03 |	Used to verify university affiliation. |
| Lecture block start/end time |	DOC-01 |	Informs peak morning/evening commute windows. |
| Vehicle parking permit status |	DOC-02 |	Confirms whether a car is cleared for campus entry. |

**Important:** These extracted data items are not automatically approved database attributes or system functions. Their use in NileCars must be confirmed.

**10.3 Conceptual data entities and attributes**
The entities below are a conceptual model derived from the current requirements. The model does not establish a final physical database design.

**Entity 1: User**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| UserID |	Identifies each user record. |	No explicit requirement; see Section 16. |
| UserRole |	Identifies whether the user is acting as a driver or passenger. |	FR-01, FR-02, FR-03; stored role not explicitly required. |
| AuthenticationStatus |	Indicates whether the user is authenticated. |	FR-01, FR-02, FR-03, FR-19, FR-22 |
| UniversityAffiliation |	Stores available university affiliation information. |	FR-12 |
| ProfilePicture |	Stores the driver's profile picture. |	FR-09, FR-15 |

**Entity 2: Vehicle**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| VehicleID |	Identifies each vehicle record. |	No explicit requirement; see Section 16. |
| DriverID |	Identifies the driver associated with the vehicle. |	FR-09 |
| RegistrationNumber |	Stores the vehicle registration number. |	FR-07, FR-09, NFR-01 |
| VehicleType |	Stores the vehicle type. |	FR-08, FR-09, NFR-01 |
| VehicleColour |	Stores the registered vehicle colour. |	FR-14, FR-09, NFR-01 |

**Entity 3: Ride**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| RideID |	Identifies each ride offer. |	No explicit requirement; see Section 16. |
| DriverID |	Identifies the driver who publishes the ride. |	FR-01, FR-09 |
| Destination |	Stores the intended ride destination. |	FR-01, FR-02 |
| DepartureDate |	Stores the planned departure date. |	FR-01, FR-02, FR-11, FR-23 |
| DepartureTime |	Stores the planned departure time. |	FR-01, FR-10, FR-11, FR-23 |
| AvailableSeats |	Stores the number of passenger seats available. |	FR-01, FR-22 |
| PricingCategory |	Indicates whether the ride is free or paid. |	FR-20 | 
|RideStatus |	Indicates whether the ride is available, active or cancelled. |	FR-03, FR-17, FR-18; exact status values require confirmation |

**Entity 4: Passenger Response**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| ResponseID |	Identifies each passenger response. |	No explicit requirement; see Section 16. |
| RideID |	Identifies the ride being responded to. |	FR-03 |
| PassengerID |	Identifies the passenger submitting the response. |	FR-03, FR-12 |
| ResponseStatus |	Records the response or request status. |	FR-03, FR-22 |
| CancellationStatus |	Records whether the passenger has cancelled an accepted ride arrangement. |	FR-17 |
| ResponseDateTime |	Records when the response was submitted. |	No explicit requirement; see Section 16. |

**Entity 5: Pickup Point**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| PickupPointID |	Identifies each pickup-point record. |	No explicit requirement; see Section 16. |
| RideID |	Identifies the associated ride. |	FR-04 |
| ProposedLocation |	Stores the proposed pickup location. |	FR-04, FR-13 |
| Landmark |	Stores a recognised landmark entered as the pickup location. |	FR-13 |
| ConfirmationStatus |	Indicates whether the pickup point has been mutually confirmed. |	FR-04 |

**Entity 6: Shared Location**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| LocationID |	Identifies each shared-location record. |	No explicit requirement; see Section 16. |
| PassengerID |	Identifies the passenger sharing the location. |	FR-05 |
| RideID |	Identifies the associated ride. |	FR-05 |
| LocationDetails |	Stores the passenger's submitted location information. |	FR-05 |
| AuthorisedDriverID |	Identifies the driver authorised to view the shared location. |	FR-05, NFR-04 |

**Entity 7: Cost Agreement**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| CostAgreementID |	Identifies each cost-agreement record. |	No explicit requirement; see Section 16. |
| RideID |	Identifies the associated ride. |	FR-06 |
| DriverID |	Identifies the driver proposing the cost. |	FR-06 |
| PassengerID |	Identifies the passenger responding to the proposed cost. |	FR-06 |
|ProposedCost |	Stores the proposed transportation cost. |	FR-06 |
| AgreementStatus |	Indicates whether the passenger accepted or rejected the proposed cost, or whether it remains unconfirmed. |	FR-06 |

**Entity 8: Driver Review**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| ReviewID |	Identifies each review record. |	No explicit requirement; see Section 16. |
| DriverID |	Identifies the driver being reviewed. |	FR-16 |
| ReviewContent |	Stores the submitted review. |	FR-16 |
| ReviewAvailability |	Indicates whether reviews are available for display. |	FR-16, NFR-02; may be derived from whether review records exist. |

**Entity 9: Transportation Option**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| TransportOptionID |	Identifies each transportation option. |	No explicit requirement; see Section 16. |
| TransportOptionName |	Stores the name of the selected transportation option. |	FR-19 |

**Entity 10: Fare Calculation**
| Attribute |	Description |	Requirement justification |
|-----------|-------------|---------------------------|
| FareCalculationID |	Identifies each fare-calculation record. |	No explicit requirement; see Section 16. |
| RideID |	Identifies the associated ride. |	FR-21 |
| VehicleCurrentLocation |	Stores the vehicle's current location used in the calculation. | FR-21 |
| PassengerDestination |	Stores the passenger's specified destination. |	FR-21 |
| RelevantDistance |	Stores the distance determined by the system. |	FR-21 |
| CalculatedFare |	Stores the calculated proposed fare. |	FR-21 |
| FareCalculationRule |	Identifies the approved rule applied to calculate the fare. |	FR-21 |

**10.4 Entity relationships**

The following conceptual relationships are proposed:

1. One driver can publish many rides. (FR-01)
2. A user acting as a driver can be associated with a vehicle record. (FR-09)
3. One ride can receive many passenger responses. (FR-03)
4. One passenger can submit responses to different rides. (FR-03)
5. One ride can have proposed pickup-point records before a point is confirmed. (FR-04)
6. A passenger can share location information for an associated ride. (FR-05)
7. A ride can have cost-agreement records involving its driver and interested passengers. (FR-06)
8. A driver can have multiple submitted reviews. (FR-16)
9. A ride or search request can be associated with a transportation option. (FR-19)
10. A ride can have a distance-based fare calculation. (FR-21)

**Invalid or unsupported diagram**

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
**Data-model qualification:** The relationship cardinalities and table divisions are conceptual modelling proposals. The requirements do not establish the final database schema or whether a driver may register multiple vehicles. These matters require validation during detailed design.

**11. Use case model**
The use cases below are based on the functional requirements. Each use case includes its actors, preconditions, main success scenario, exception paths and postcondition.

**11.1 UC-01: Post an available ride**
Requirement trace: FR-01, FR-20, FR-22, FR-23.
- Primary actor: Driver.
- Preconditions: Driver is authenticated and can access ride posting. (FR-01)
- Main success scenario:
  1. Driver selects Post a Ride. (FR-01)
  2. System displays ride-posting fields. (FR-01)
  3. Driver enters destination, departure date, departure time and available seats. (FR-01, FR-22, FR-23)
  4. Driver selects free or paid pricing category. (FR-20)
  5. System validates the information. (FR-01)
  6. System publishes the ride. (FR-01)
- Exception paths:
  - E1: Mandatory information is missing or invalid; system rejects submission and identifies the fields requiring correction. (FR-01)
  - E2: Driver has not selected a pricing category; system requests the missing selection. (FR-20)
  - E3: Departure date or time violates agreed scheduling rules; system rejects the entry and requests correction. (FR-23)
- Postcondition: Ride is published with its details. (FR-01, FR-20, FR-22, FR-23)

**11.2 UC-02: Search for available rides**
Requirement trace: FR-02, FR-11, FR-19.
- Primary actor: Passenger.
- Preconditions: Passenger is authenticated and the search function is available. (FR-02)
- Main success scenario:
  1. Passenger opens ride search. (FR-02)
  2. Passenger enters destination and travel date. (FR-02)
  3. Passenger enters or selects a travel time, where applicable. (FR-11)
  4. Passenger selects a supported transportation option, where applicable. (FR-19)
  5. System compares criteria against published rides. (FR-02)
  6. System displays matching rides. (FR-02, FR-11)
- Exception paths:
  - E1: No published ride matches; system displays a no-matching-rides message. (FR-02, FR-11)
  - E2: Selected transportation option is unsupported; system requests another selection. (FR-19)
- Postcondition: Matching rides are displayed, or the passenger is informed that none match. (FR-02, FR-11, FR-19)

**11.3 UC-03: Respond to a ride offer**
Requirement trace: FR-03, FR-22.
- Primary actor: Passenger.
- Supporting actor: Driver.
- Preconditions: Passenger is authenticated and selected ride is published and available. (FR-03)
- Main success scenario:
  1. Passenger selects an available ride. (FR-03)
  2. Passenger submits a response. (FR-03)
  3. System records the response against the selected ride. (FR-03)
  4. System confirms the response to the passenger. (FR-03)
  5. System makes the response available to the driver. (FR-03)
  6. Driver reviews and accepts or rejects the request, subject to seats and eligibility rules. (FR-22)
- Exception paths:
  - E1: Ride is no longer available; system notifies passenger and does not record a successful response. (FR-03)
  - E2: Response cannot be submitted; system notifies passenger. (FR-03)
  - E3: Request exceeds remaining seats or violates eligibility rules; system prevents acceptance. (FR-22)
- Postcondition: Passenger response is recorded and available to the driver; if accepted, available seats are updated. (FR-03, FR-22)

**11.4 UC-04: Agree on a pickup point**
Requirement trace: FR-04, FR-13.
- Primary actors: Driver and passenger.
- Preconditions: Ride exists and both parties are associated with it. (FR-04)
- Main success scenario:
  1. Either party proposes a pickup point. (FR-04)
  2. The proposing party enters a location or landmark. (FR-13)
  3. System communicates the proposed point to the other party. (FR-04)
  4. Other party confirms or proposes an alternative. (FR-04)
  5. Parties agree on the pickup point. (FR-04)
  6. System displays the confirmed point to both parties. (FR-04)
- Exception paths:
  - E1: Location is incomplete or cannot be accepted; system requests a valid entry. (FR-13)
  - E2: Parties do not agree; system indicates that the pickup point remains unconfirmed. (FR-04)
- Postcondition: Pickup point is mutually confirmed or remains unconfirmed. (FR-04, FR-13)

**11.5 UC-05: Share a passenger's location**
Requirement trace: FR-05, NFR-04.
- Primary actor: Passenger.
- Supporting actor: Associated driver.
- Preconditions: Passenger is authenticated, associated with the ride and has granted necessary location permission if GPS is used. (FR-05)
- Main success scenario:
  1. Passenger selects Share Location. (FR-05)
  2. System obtains or accepts the passenger's location. (FR-05)
  3. System makes the location available to the associated driver. (FR-05, NFR-04)
  4. Associated driver views the shared location. (FR-05)
- Exception paths:
  - E1: Location permission is denied; system notifies passenger. (FR-05)
  - E2: Location cannot be obtained; system notifies passenger and offers another supported sharing method, if available. (FR-05)
  - E3: Unrelated or unauthenticated user attempts access; system denies access. (NFR-04)
- Postcondition: Shared location is available to authorised users associated with the ride only. (FR-05, NFR-04)

**11.6 UC-06: Agree on transportation costs**
Requirement trace: FR-06, FR-20, FR-21.
- Primary actors: Driver and passenger.
- Preconditions: Ride has been created and passenger has expressed interest. (FR-06)
- Main success scenario:
  1. Driver enters a proposed transportation cost. (FR-06)
  2. System displays the proposed cost to the passenger. (FR-06)
  3. Passenger accepts the proposed cost. (FR-06)
  4. System records the agreement status. (FR-06)
  5. System makes the status visible to both parties. (FR-06)
- Exception paths:
  - E1: Passenger rejects the proposed cost; system records that the cost has not been agreed. (FR-06)
  - E2: No agreement is reached; system displays the cost as unconfirmed. (FR-06)
  - E3: Distance-based fare is requested but location or approved fare rule is unavailable; system does not generate a calculated fare. (FR-21)
- Postcondition: Cost is recorded as agreed or remains unconfirmed. (FR-06)

**11.7 UC-07: View driver and vehicle information**
Requirement trace: FR-07, FR-08, FR-09, FR-14, FR-15, NFR-01, NFR-02.
- Primary actor: Passenger.
- Precondition: Passenger opens an available ride's details. (FR-09)
- Main success scenario:
  1. Passenger opens ride details. (FR-09)
  2. System retrieves driver's profile picture. (FR-09, FR-15)
  3. System retrieves vehicle registration number. (FR-07)
  4. System retrieves vehicle type. (FR-08)
  5. System retrieves vehicle colour. (FR-14)
  6. System displays available information before seat confirmation. (FR-09, NFR-01)
- Exception paths:
  - E1: Registration number is unavailable; system identifies missing information and prevents confirmation until required information is supplied. (FR-07)
  - E2: Vehicle type or colour is unavailable; system displays an information-unavailable message. (FR-08, FR-14)
  - E3: Driver profile picture is unavailable; system displays a placeholder and indicates that the picture is unavailable. (FR-15)
- Postcondition: Passenger can view available driver and vehicle identification information before confirming a seat request. (FR-09, NFR-01, NFR-02)

**11.8 UC-08: View driver reviews**
Requirement trace: FR-16, NFR-02.
- Primary actor: Passenger.
- Precondition: Passenger has opened the selected driver's information or ride details. (FR-16)
- Main success scenario:
  1. Passenger selects the driver's reviews option. (FR-16)
  2. System retrieves reviews associated with the driver. (FR-16)
  3. System displays available reviews. (FR-16, NFR-02)
- Exception paths:
  - E1: Driver has no submitted reviews; system displays a no-reviews message. (FR-16)
  - E2: Reviews cannot be retrieved; system informs passenger that reviews are unavailable. (FR-16)
- Postcondition: Passenger can view available reviews or is informed that none are available. (FR-16, NFR-02)

**11.9 UC-09: Identify potential passengers**
Requirement trace: FR-12.
- Primary actor: Driver.
- Precondition: At least one passenger has responded to the ride offer. (FR-12)
- Main success scenario:
  1. Driver opens passenger responses. (FR-12)
  2. System retrieves responding passengers' available identification and university-affiliation information. (FR-12)
  3. System displays responding passengers and available information. (FR-12)
- Exception paths:
  - E1: No passenger has responded; system displays an empty-response message. (FR-12)
  - E2: Identifying information is unavailable for a responding passenger; system indicates that the information is unavailable. (FR-12)
- Postcondition: Driver can view available identification information for responding passengers. (FR-12)

**11.10 UC-10: Coordinate departure times**
Requirement trace: FR-10, FR-11, FR-23.
- Primary actors: Driver and passenger.
- Preconditions: Ride has been published and a passenger has expressed interest. (FR-10)
- Main success scenario:
  1. Driver or passenger proposes a departure time. (FR-10)
  2. System communicates the proposed time to the other party. (FR-10)
  3. Other party confirms or proposes an alternative. (FR-10)
  4. Parties agree on a departure time. (FR-10)
  5. System displays the agreed time to the driver and participating passengers. (FR-10)
- Exception paths:
  - E1: No agreement is reached; system indicates that the time remains unconfirmed. (FR-10)
  - E2: Entered date or time is invalid or violates agreed scheduling rules; system requests correction. (FR-23)
- Postcondition: Agreed departure time is displayed or remains unconfirmed. (FR-10, FR-23)

**11.11 UC-11: Cancel a passenger's ride arrangement**
Requirement trace: FR-17, FR-18.
- Primary actor: Passenger.
- Supporting actor: Driver.
- Precondition: Passenger has an accepted ride arrangement that has not yet started. (FR-17)
- Main success scenario:
  1. Passenger selects the cancel-ride option. (FR-17)
  2. System updates passenger's ride status to cancelled. (FR-17)
  3. System notifies the associated driver. (FR-17)
  4. System retains the driver's active ride offer unless the driver cancels it. (FR-18)
  5. Driver views the updated status and can continue with the journey. (FR-18)
- Exception paths:
  - E1: Ride has already started; system rejects the cancellation and displays the reason. (FR-17)
  - E2: Cancellation is not permitted under applicable rules; system rejects the request and displays the reason. (FR-17)
  - E3: Driver cancels the ride; system updates the ride status and notifies affected passengers. (FR-18)
- Postcondition: Passenger cancellation is recorded and driver is notified; driver's ride remains active unless the driver cancels it. (FR-17, FR-18)

**11.12 UC-12: Select a transportation option**
Requirement trace: FR-19.
- Primary actor: User (driver or passenger).
- Precondition: User is authenticated and transportation selection is available. (FR-19)
- Main success scenario:
  1. User starts creating a ride or searching for a journey. (FR-19)
  2. System displays supported transportation options. (FR-19)
  3. User selects an option. (FR-19)
  4. System associates the selected option with the ride or search request. (FR-19)
- Exception paths:
  - E1: Selected option is unsupported; system notifies user. (FR-19)
  - E2: Required option is not selected; system requests a selection. (FR-19)
- Postcondition: Selected transportation option is associated with the ride or search request. (FR-19)

**11.13 UC-13: Calculate a distance-based fare**
Requirement trace: FR-21.
- Primary actor: Driver.
- Preconditions: Driver has initiated a distance-based fare calculation; vehicle location, passenger destination and approved fare rule are available. (FR-21)
- Main success scenario:
  1. Driver requests a distance-based fare calculation. (FR-21)
  2. System determines the relevant distance between vehicle current location and passenger destination. (FR-21)
  3. System applies the approved fare rule. (FR-21)
  4. System displays the proposed fare to the driver. (FR-21)
- Exception paths:
  - E1: Vehicle current location is unavailable; system does not calculate the fare. (FR-21)
  - E2: Passenger destination is unavailable; system does not calculate the fare. (FR-21)
  - E3: Approved fare rule is unavailable; system does not generate a calculated fare. (FR-21)
- Postcondition: Proposed fare is displayed, or the system reports why it could not calculate one. (FR-21)

**11.14 UC-14: Manage passenger seats and requests**
Requirement trace: FR-22, FR-03.
- Primary actor: Driver.
- Supporting actor: Passenger.
- Preconditions: Driver is authenticated and has an active ride offer. (FR-22)
- Main success scenario:
  1. Driver specifies the number of available passenger seats. (FR-22)
  2. Passenger submits a request to join the ride. (FR-03, FR-22)
  3. Driver reviews the request. (FR-22)
  4. Driver accepts or rejects the request. (FR-22)
  5. If accepted, system updates available-seat count. (FR-22)
  6. System displays passenger request status. (FR-22)
- Exception paths:
  - E1: Request exceeds remaining available seats; system prevents acceptance. (FR-22)
  - E2: Passenger violates approved eligibility rules; system prevents acceptance. (FR-22)
- Postcondition: Passenger request status and available-seat count are updated. (FR-22)

**12. Concrete scenarios**
The following are concrete illustrative instances, not verified records of actual users or journeys.

**12.1 Scenario 1: Driver posts an available ride**
**Use case:** UC-01
**Requirement trace:** FR-01, FR-20, FR-22, FR-23.

| Field |	Details |
|-------|---------|
| Driver |	Chinedu Okafor, a student driver |
| Destination |	Nile University of Nigeria, Abuja |
| Departure date |	12 January 2027 |
| Departure time |	07:30 WAT |
| Available seats |	3 |
| Pricing category |	Paid |

**Scenario description:** Chinedu logs into the application and selects Post a Ride. He enters Nile University of Nigeria, Abuja, as the destination and selects 12 January 2027 at 07:30 WAT as the departure date and time. He indicates that three passenger seats are available and selects the paid-ride option.

The system validates the information and publishes the ride. The ride appears in the available-rides list.

Expected result: The ride is published with its destination, departure date, departure time, available seats and paid-ride category. (FR-01, FR-20, FR-22, FR-23)

**12.2 Scenario 2:** Passenger searches for an available ride
**Use case:** UC-02
**Requirement trace:** FR-02, FR-11, FR-19.

| Field |	Details |
|-------|---------|
| Passenger |	Amaka Eze, a student |
| Destination |	Nile University of Nigeria, Abuja |
| Travel date |	12 January 2027 |
| Preferred travel time |	07:30 WAT |
| Transportation option |	Car ride, subject to supported options |

Scenario description: Amaka logs into the application and opens the ride-search function. She enters Nile University of Nigeria, Abuja, as the destination and selects 12 January 2027 as the travel date. She enters 07:30 WAT as her preferred travel time and selects the supported car transportation option.

The system compares her search criteria against published rides and finds Chinedu's ride.

Expected result: Chinedu's ride appears in Amaka's search results because it matches her specified destination and travel date. (FR-02, FR-11, FR-19)

**12.3 Scenario 3: Passenger responds to a ride offer**
**Use case:** UC-03
**Requirement trace:** FR-03, FR-06, FR-09, FR-22.

| Field |	Details |
|-------|---------|
| Passenger |	Amaka Eze |
| Driver |	Chinedu Okafor |
| Selected ride |	Chinedu's ride to Nile University of Nigeria, Abuja |
| Departure date |	12 January 2027 |
| Departure time |	07:30 WAT |

Scenario description: After finding Chinedu's ride, Amaka opens the ride details. Before confirming her request, she views the driver's profile picture, vehicle registration number, vehicle type and vehicle colour.

Amaka submits a response indicating that she wants to join the ride. The system records her response and makes it available to Chinedu.

Chinedu reviews the request and accepts it because a seat is available and the request satisfies the applicable eligibility rules. He proposes a transportation cost, which the system displays to Amaka. Amaka accepts the proposed cost, and the system records the cost agreement.

Expected result: Amaka's response is recorded, Chinedu can view it, the passenger request is accepted, available seats are updated from three to two, and the transportation cost is recorded as agreed. (FR-03, FR-06, FR-09, FR-22)

**13. User stories and acceptance criteria**
**13.1 User Story 1: Posting an available ride**
**Requirement trace:** FR-01, FR-20, FR-22, FR-23.

**Story:** As a student driver, I want to publish a ride with my destination, departure date, departure time, available seats and pricing category so that interested passengers can find and respond to my ride.

**Acceptance criteria:**

1. Given the driver is authenticated, When the driver enters a valid destination, departure date, departure time and available-seat count and submits the ride, Then the system shall publish the ride and display its details in the available-rides list. (FR-01)

2. Given the driver is creating a ride, When the driver selects either the free or paid pricing category, Then the system shall record and display the selected category in the ride details. (FR-20)

3. Given the driver has not entered all mandatory ride information, When the driver attempts to publish the ride, Then the system shall reject the submission and identify the fields requiring correction. (FR-01)

**13.2 User Story 2: Searching for available rides**
**Requirement trace:** FR-02, FR-11, FR-19.

**Story:** As a student passenger, I want to search for rides using my destination, travel date, preferred travel time and supported transportation option so that I can identify rides that match my travel requirements.

**Acceptance criteria:**

1. Given the passenger is authenticated, When the passenger enters a destination and travel date and submits a search, Then the system shall display published rides matching the specified criteria. (FR-02)

2. Given the passenger enters or selects a travel time, When the passenger submits the search, Then the system shall use the specified travel time when identifying matching rides. (FR-11)

3. Given no published rides match the passenger's search criteria, When the search is completed, Then the system shall display a message indicating that no matching rides are available. (FR-02)

4. Given the passenger selects a transportation option, When the selected option is not supported by the application, Then the system shall notify the passenger and request another selection. (FR-19)

**13.3 User Story 3: Responding to a ride offer**
**Requirement trace:** FR-03, FR-06, FR-09, FR-22.

**Story:** As a student passenger, I want to view the available ride and driver information, submit a request to join the ride and agree on the transportation cost so that I can arrange my journey with the driver.

**Acceptance criteria:**

1. Given the passenger is authenticated and has selected an available ride, When the passenger submits a response to the ride offer, Then the system shall record the response and make it available to the driver. (FR-03)

2. Given the passenger opens the ride details, When the ride information is retrieved, Then the system shall display the available driver profile picture, vehicle registration number, vehicle type and vehicle colour before seat confirmation. (FR-09)

3. Given the driver has received a passenger request and has an available seat, When the driver accepts the request, Then the system shall update the passenger's request status and the available-seat count. (FR-22)

4. Given the driver has proposed a transportation cost, When the passenger accepts or rejects the proposed cost, Then the system shall record the cost agreement status and make it visible to both parties. (FR-06)

**14. Traceability and prioritisation**
**14.1 Requirement-to-source traceability**

| Requirement |	Source trace |
|-------------|--------------|
| FR-01	| SH-02 CR-04 |
| FR-02	| SH-01 CR-04; SH-02 CR-03 |
| FR-03 |	SH-02 CR-04 |
| FR-04	| SH-01 CR-07; SH-02 CR-07 |
| FR-05 |	SH-02 CR-07 |
| FR-06 |	SH-01 CR-12; SH-02 CR-11 |
| FR-07 |	SH-01 CR-13 |
| FR-08	| SH-01 CR-15 |
| FR-09	| SH-01 CR-10, CR-13–CR-16 |
| FR-10	| SH-01 CR-03 |
| FR-11	| SH-02 CR-01 |
| FR-12 |	SH-01 CR-09; SH-02 CR-09 |
| FR-13 |	SH-01 CR-06 |
| FR-14 | SH-01 CR-14 |
| FR-15 |	SH-01 CR-16 |
| FR-16 |	SH-01 CR-17 |
| FR-17 |	SH-01 CR-05 |
| FR-18 |	SH-02 CR-05 |
| FR-19 |	SH-01 CR-01 |
| FR-20 |	SH-02 CR-10 |
| FR-21 |	SH-02 CR-10 |
| FR-22 |	SH-02 CR-12 |
| FR-23 |	SH-02 CR-08 |
| NFR-01 |	SH-01 CR-10, CR-13–CR-16 |
| NFR-02 |	SH-01 CR-10, CR-17 |
| NFR-03 |	SH-01; SH-02 |
| NFR-04 |	SH-02 CR-07 |

**14.2 Provisional MoSCoW prioritisation**
The priorities are provisional and require approval by the project sponsor or product owner.

| Priority |	Requirements |
|----------|----------------|
| Must Have |	FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, NFR-01, NFR-02 |
| Should Have |	FR-10, FR-11, FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, NFR-03, NFR-04 |
| Could Have |	FR-19, FR-20, FR-21, FR-22, FR-23 |
| Won't Have | in current scope	Traffic management, a specific Maitama route, undefined flexible-departure statements and automatic alternative-ride matching |

**Prioritisation note:** FR-07, FR-08, FR-14 and FR-15 are child requirements of FR-09. They are listed individually for traceability, not to inflate the feature count.

**15. Elements with no requirement**
The following elements were introduced during modelling but are not explicitly justified by the current functional or non-functional requirements.

The team must decide whether to add a supporting requirement, retain the element as a technical design decision, or remove it.

| No. |	Element |	Where it appears |	Reason it has no explicit requirement |	Suggested team action |
|-----|---------|------------------|----------------------------------------|-----------------------|
| 1 |	UserID |	User entity |	No requirement explicitly specifies a unique user identifier. |	Keep as technical identifier or add requirement. |
| 2 |	VehicleID |	Vehicle entity |	No requirement specifies a unique vehicle record identifier. |	Keep as technical identifier. |
| 3 |	RideID |	Ride entity and related entities |	Rides must be distinguishable in the model, but no explicit identifier requirement exists. |	Keep as technical identifier. |
| 4 |	ResponseID |	Passenger Response entity |	No requirement specifies a unique response identifier. |	Keep as technical identifier. |
| 5 |	ResponseDateTime |	Passenger Response entity |	No requirement specifies storing when a passenger submits a response.	| Remove or add requirement. |
| 6 |	PickupPointID |	Pickup Point entity	 |No requirement specifies a unique pickup-point identifier. |	Keep as technical identifier. |
| 7 |	LocationID |	Shared Location entity |	No requirement specifies a unique shared-location identifier. |	Keep as technical identifier. |
| 8 |	CostAgreementID |	Cost Agreement entity |	No requirement specifies a unique cost-agreement identifier. |	Keep as technical identifier. |
| 9 |	ReviewID |	Driver Review entity |	No requirement specifies a unique review identifier. |	Keep as technical identifier. |
| 10 |	TransportOptionID |	Transportation Option entity |	No requirement specifies a unique transportation-option identifier. |	Keep as technical identifier. |
| 11 |	FareCalculationID |	Fare Calculation entity |	No requirement specifies a unique fare-calculation identifier. |	Keep as technical identifier. |
| 12 |	RideStatus |	Ride entity |	Requirements mention available, active and cancelled rides, but do not define the complete status model. |	Define and approve status values. |
| 13 |	UserRole |	User entity |	Driver and passenger actors exist, but stored role management is not explicitly specified. |	Confirm account-role design. |
| 14 |	ConfirmationStatus |	Pickup Point entity |	FR-04 requires mutual confirmation, but does not specify a separate database attribute. |	Keep as a possible implementation attribute. |
| 15 |	ReviewAvailability |	Driver Review entity |	FR-16 requires a no-reviews message, but availability can be derived from whether reviews exist. |	Derive from review records or remove. |
| 16 |	SearchRequest entity |	Search function |	FR-02 and FR-11 require searching, but do not require saving search history. |	Remove unless search history is requested. |
| 17 |	Notifications entity |	Response and cancellation functions |	Some requirements require notifications, but do not specify a notification-history database. |	Remove or add a requirement. |
| 18 |	Separate driver–vehicle association |	User and Vehicle entities |	The requirements do not define whether a driver can register multiple vehicles. |	Confirm with stakeholders. |

Technical identifier distinction: IDs such as UserID and RideID may be necessary database implementation choices. Their absence as functional requirements does not necessarily mean they should be removed from the database design. The team should distinguish technical design decisions from user-visible system requirements.

 **16. Outstanding gaps and elicitation questions**

The following matters remain unresolved. They should be investigated before the SRS is approved as a baseline.

**16.1 Requirement clarification register**
| No. |	Issue |	Related requirement |	Question to resolve |	Authority/stakeholder |	Status |
|-----|-------|---------------------|---------------------|-----------------------|--------|
| GAP-01 |	Passenger identification |	FR-12 |	Which identity and university-affiliation fields should drivers see? |	Project sponsor/product owner and SH-02 |	Pending |
| GAP-02 |	Location sharing |	FR-05, NFR-04 |	Should passengers share GPS locations, manually entered locations, or both? |	Project sponsor/product owner, SH-01 and SH-02 |	Pending |
| GAP-03 |	Fare calculation |	FR-21 |	What distance source, fare rate and calculation formula should be used? |	Project sponsor/product owner and SH-02 |	Pending |
| GAP-04 |	Transportation options |	FR-19 |	Are bus, Bolt, bike and keke all within the application scope, or only private cars? |	Project sponsor/product owner |	Pending |
| GAP-05 |	Passenger eligibility	| FR-12, FR-22 |	Who qualifies to join a ride: all campus members, friends, classmates or friends of friends? | How will eligibility be checked?	Project sponsor, SH-01, SH-02 and university representatives |	Pending |
| GAP-06 |	Ride status |	FR-17, FR-18 |	What exact statuses should a ride and a passenger request have? |	Product owner |	Pending |
| GAP-07 |	Driver and vehicle information |	FR-07 to FR-09 |	Must all identification fields be present before a ride is published or only before a passenger confirms a seat? |	Project sponsor and SH-01 |	Pending |
| GAP-08 |	Cost sharing |	FR-06 |	Should the system calculate equal cost-sharing between passengers, or only record a driver's proposed cost? |	Project sponsor, SH-01 and SH-02 |	Pending |
| GAP-09 |	Authentication |	FR-01, FR-02, FR-03 |	How will student and staff accounts be authenticated? |	Project sponsor and university IT |	Pending |
| GAP-10 |	Identity verification |	NFR-01, NFR-02 |	What process establishes that a driver's identity and vehicle details are verified? |	University representatives and project sponsor |	Pending |
| GAP-11 |	University affiliation |	FR-12, DOC-03 |	Will matriculation/staff ID be used for verification, and which system or authority will verify it? |	University administration and IT |	Pending |
| GAP-12 |	Parking permit |	DOC-02 | Must the system check vehicle parking permit status before a vehicle can be used for a campus ride? |	University transport/security authority |	Pending |
| GAP-13 |	Timetable integration |	FR-11, DOC-01 |	Should users enter lecture times manually, or should the application retrieve them from a university timetable system? |	Project sponsor and university IT |	Pending |
| GAP-14 |	Cancellation rules |	FR-17, FR-18 |	What cancellation conditions apply, and what happens when a driver cancels? |	Project sponsor, SH-01 and SH-02 |	Pending |
| GAP-15 |	Reviews |	FR-16	 | Who can submit driver reviews, when can they submit them, and what review format is allowed? |	Project sponsor, drivers and passengers |	Pending |
| GAP-16 |	Privacy |	NFR-04 |	How long should shared location information remain accessible, and when should access end? |	Project sponsor and university data protection/security representatives |	Pending |
| GAP-17 |	Quality targets |	NFR-01 to NFR-04 |	What numerical targets should be used for safety, trust, usability and privacy?	Project sponsor/product owner and relevant stakeholders |	Pending |
| GAP-18 |	Application platform |	Product perspective |	Is NileCars intended as a web application, mobile application or both? |	Project sponsor/product owner |	Pending |
| GAP-19 |	Deployment |	Product perspective	Where will the application and its data be hosted? |	Project sponsor and technical team |	Pending |
| GAP-20 |	Communication |	FR-03, FR-17, FR-18 |	How will users receive response and cancellation notifications? |	Project sponsor/product owner |	Pending |

**16.2 Missing information from the project material**
The following SRS sections cannot yet be completed honestly.

| SRS area |	Current status |	Information to obtain |
|----------|-----------------|------------------------|
| Formal project approval |	GAP – not yet elicited |	Project sponsor and approval authority. |
| System platform |	GAP – not yet elicited |	Web, mobile or both. |
| External software interfaces |	GAP – not yet elicited |	Confirmed university or third-party integrations. |
| Hardware interfaces	| GAP – not yet elicited |	Any required hardware or device integration. |
| Communication protocols |	GAP – not yet elicited |	Network and messaging requirements. |
| Performance requirements |	GAP – not yet elicited |	Response-time, capacity and availability targets. |
| Reliability requirements |	GAP – not yet elicited |	Recovery, backup and failure-handling expectations. |
| Maintainability requirements |	GAP – not yet elicited |	Maintenance and update expectations. |
| Portability requirements |	GAP – not yet elicited |	Supported platforms and environments. |
| Legal and regulatory requirements |	GAP – not yet elicited |	Applicable university and data-protection policies. |
| Data retention requirements |	GAP – not yet elicited |	Retention and deletion rules for personal and location data. |
| Security requirements beyond location access |	GAP – not yet elicited |	Authentication, authorisation, account protection and security testing requirements. |
| Acceptance and approval procedure |	GAP – not yet elicited |	Who tests, approves and signs off the SRS and final system.  |

**16.3 Conflicts and tensions requiring resolution**
The interview material reveals several potential conflicts or policy differences. These are not all confirmed contradictions.

| Issue |	Evidence |	Nature of issue |	Decision authority |
|-------|----------|------------------|--------------------|
| Equal cost-sharing versus distance-based pricing |	SH-01 CR-11; SH-02 CR-10 |	Different pricing approaches may not produce the same result. |	Project sponsor/product owner and both interviewees |
| Free rides versus paid rides |	SH-02 CR-10 |	Both may be supported, but the applicable pricing policy is not defined. |	Project sponsor/product owner |
| Familiar passengers versus broader passenger eligibility |	SH-01 CR-09; SH-02 CR-09 |	Different preferences concerning who may share rides. |	Project sponsor, both interviewees and university representatives |
| Scheduled versus flexible departure |	SH-01 CR-03; SH-02 CR-08 |	May coexist, but scheduling rules need definition. |	Project sponsor and both interviewees |
| Multiple transportation modes versus private-car ride-sharing |	SH-01 CR-01; SH-02's private-car context |	The intended scope of the application is uncertain. |	Project sponsor/product owner |

**Important requirement gap – equal cost-sharing**

SH-01 CR-11 specifically states that shared transport costs should be divided equally by the number of passengers.

The current FR-06 only covers a driver proposing a cost and a passenger accepting or rejecting it. Therefore, automatic equal cost-sharing is not included in the approved functional requirement set.

A new or revised requirement is needed if the team intends to include this function.

**17. SRS review and validation checklist**
Before treating this document as the approved requirements baseline, the team should complete the following checks.

| Review item |	Current status |
|-------------|----------------|
| Project title and scope documented |	Drafted |
| Problem context documented |	Drafted |
| Business goals documented |	Drafted; targets pending |
| Stakeholders identified |	Partially complete |
| Functional requirements assigned stable IDs |	Drafted |
| Functional requirements linked to sources |	Drafted |
| Functional requirement rationale documented |	Drafted |
| Functional requirement priorities assigned |	Provisional |
| Non-functional requirements documented |	Drafted |
| Non-functional targets agreed |	Pending |
| Use cases prepared |	Drafted |
| Three concrete scenarios prepared |	Drafted |
| Conceptual data model prepared |	Drafted |
| Data attributes traced to requirements |	Drafted, with unsupported elements identified |
| User stories prepared |	Drafted |
| Acceptance criteria prepared |	Drafted |
| Assumptions listed |	Drafted; validation pending |
| External interfaces confirmed |	GAP |
| Security and privacy rules fully defined |	GAP |
| Outstanding stakeholder questions resolved |	Pending |
| Sponsor/product owner approval |	GAP |

**17.1 Requirement quality checks**
The team should verify that:

1. Every requirement has a unique and stable identifier.
2. Every requirement has a source stakeholder or document.
3. Every requirement has a rationale.
4. Every requirement has a priority.
5. Each requirement describes one identifiable system capability or quality expectation.
6. Requirements can be verified through inspection, demonstration, analysis or testing.
7. No unconfirmed target is presented as approved.
8. No unsupported system capability is presented as an established requirement.
9. Parent and child requirements are traceable without double-counting features.
10. Every assumption and unresolved issue is recorded.

**17.2 Approval**
| Approval role |	Name |	Signature |	Date |	Status |
|---------------|------|------------|------|---------|
| Project sponsor/product owner |	GAP – not yet elicited |	GAP |	GAP |	Pending |
| Specification Editor |	GAP – not yet elicited |	GAP |	GAP |	Pending |
| Stakeholder representative – SH-01 |	GAP – not yet elicited |	GAP |	GAP |	Pending |
| Stakeholder representative – SH-02 |	GAP – not yet elicited |	GAP |	GAP |	Pending |

**18. Draft status and GAP count**
Draft v0.1 – Not approved
This document is a working SRS based on the project material currently available. It should not yet be treated as a final or approved requirements baseline.

The explicit unresolved-question register contains 20 GAP items, numbered GAP-01 to GAP-20. Other sections also contain GAP markers for missing platform, interface, operating-environment, approval and quality information.

The number of gaps is intentional: the project has not yet obtained all the evidence needed to make those decisions.

**Main matters to resolve before SRS approval**
1. Confirm the system's scope: private-car ride-sharing only or multiple transportation modes.
2. Agree on the pricing policy, including whether equal cost-sharing is required.
3. Establish passenger eligibility and identity-verification rules.
4. Decide the location-sharing method and privacy rules.
5. Confirm the mandatory driver and vehicle information.
6. Establish measurable quality targets.
7. Identify the project sponsor and formal approval authority.

**End of SRS Draft v0.1.**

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

