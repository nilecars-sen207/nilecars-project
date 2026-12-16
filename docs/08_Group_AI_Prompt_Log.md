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

## Prompt #04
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

