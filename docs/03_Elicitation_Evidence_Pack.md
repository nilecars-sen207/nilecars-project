# Elicitation Evidence Pack - NileCars (v1.0)

* **Course / Project:** SEN 207 Group Project (2026/2027)
* **Project Name:** NileCars
* **Prepared By:** Elicitation Lead (JEDIDIAH OBI-NWANKWO)

---

## 1. Elicitation Plan

### 1.1 Objectives
* Gather verified, first-hand evidence from Nile University of Nigeria stakeholders regarding daily commuting between residential districts in Abuja and the campus.

* Validate problem framing, business goals, and system boundary before finalizing requirements.

* Establish concrete facts around commuter verification, fixed routes, landmarks, departure times, seat availability, and cost-sharing without inventing numbers or assuming institutional authority.

### 1.2 Stakeholder Register & Influence-Interest Grid

#### Stakeholder Register
| Stakeholder Role | Category | Wants / Needs | Fears / Risks | Unique Requirement Supplied | Reachable (YES/NO) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Undergraduate Commuter Rider | User | Affordable, predictable seat to campus | Being stranded or riding with unverified drivers | View verified driver status and remaining seats | YES |
| Private Car Driver | User | Offset high commute/fuel expenses by sharing rides | Liability and Accidents |   | YES |

#### Influence-Interest Grid & Engagement Strategy
| Quadrant | Stakeholders | Engagement Strategy |
| :--- | :--- | :--- |
| **High Influence, High Interest** *(Manage Closely)* | Student/Staff Private Car Drivers, Daily Commuter Riders | Interview directly, validate route/cost rules, and walk through prototype. |
| **High Influence, Low Interest** *(Keep Satisfied)* | NDPC | Document relevant compliance requirements, review applicable laws and regulations. |
| **Low Influence, High Interest** *(Keep Informed)* | University security personnel, nearby residential community members | Conduct targeted consultations (where possible), document potential negative feedback. |
| **Low Influence, Low Interest** *(Monitor)* | University community members who do not regularly commute along the routes covered by the application | Monitor changes in their interest, Reassess their relevance if the project scope changes. |

#### Named List of Stakeholders Selected for Interview
| Interview ID | Role (Category) | Confirmed Access Method | Target Interview Date |
| :--- | :--- | :--- | :--- |
| INT-01 | Student Rider (User) | Whatsapp voice call | 2026-12-18 |
| INT-02 | Student Driver | Whatsapp voice call | 2026-12-19 |

### 1.3 Methods
* **Interviews (Semi-structured)**
* **Direct Observation**
* **Document & Message Evidence Collection**

### 1.4 Ethical & Privacy Guardrails
* Obtain explicit consent before recording notes, capturing screenshots/messages, or photographing documents.
* Record exact quotes and factual statements; clearly label inferences or unverified claims as [UNVERIFIED] or [TARGET_TO_BE_AGREED].

---

## 2. Question Sets

### 2.1 Stage 1 Framing Questions & Stakeholder Answers
| # | Stage 1 Question | Stakeholder SH-01 Answer | Stakeholder SH-02 Answer | Status / Notes |
| :--- | :--- | :--- | :--- | :--- |
| Q1 | Who are the exact stakeholder groups involved(e.g., undergraduates, postgraduates, faculty, administrative staff, security/transport office), and what are their respective priorities and constraints? |    |    |    |
| Q2 | What constitutes a "confirmed identity" in this context, and what business rules or institutional policies govern who may offer or take a shared ride? |    |    |    |
| Q3 | Which surrounding residential districts and fixed routes are in scope, and how do commute schedules vary across days, semesters, or arrival/departure times? |    |    |    |
| Q4 | What financial model or business rules apply to shared rides (e.g., free carpooling, cost-splitting, or payment caps), and are there legal or university rules affecting cost-sharing? |    |    |    |
| Q5 | What current baseline metrics exist (e.g., how many students/staff commute daily, average current commercial transport speed, current seat utilization, and frequency of double bookings or unconfirmed riders)? |    |    |    |
| Q6 | What constraints (such as budget, institutional policy, safety, liability rules, or operational ownership) bound what the university or group can put in place? |    |    |    |
| Q7 | What are the target quality attributes (such as reliability, availability during peak commute hours, security/privacy of commuter data, and ease of use) that matter most to stakeholders? |    |    |    |

### 2.2 Semi-Structured Interview Question Set

* **Target Interviewees:** Student riders, Student drivers
* **Planned Duration:** 10-15 minutes per remote call
* **Purpose:** To understand real daily commuting experiences, route/landmark habits, safety/verification concerns, and cost/booking expectations for the **Nile Campus Carpool and Commuter Web Application (NileCars)**.

#### Opening Script
>
 Good day. My name is Jedidiah Obi-Nwankwo, and I am a Software Engineering student at Nile University. I am conducting this interview as part of our SEN 207 group project, **NileCars**. The interview will take about 10-15 minutes. Your answer will be used strictly for academic requirements gathering, and I will take notes so your points are accurately represented. There are no right or wrong answers - we are interested in your honest experiences.

#### Final Question Set

| Final # | Original AI Draft (Trimmed / Flagged) | Corrected Questions | Type |
| :--- | :--- | :--- | :--- |
| **1** | Q1: Can you describe how you normally travel to and from Nile University? | Can you describe how you normally travel to and from Nile University? | Open |
| **2** | Q4: What difficulties, if any, do you experience when travelling to or from the university? | What difficulties, if any, do you experience when travelling to and from the university? | Open |
| **3** | Q5: ~~Have you ever shared a ride with another student or staff member when travelling to and from the university? Can you describe the experience?~~ *(Closed opener + compound)* | Tell me about any experience you have had sharing a ride with another student or staff member to or from campus. | Open |
| **4** | Q6: ~~How do you normally find someone to share a ride with, or how do passengers find you if you offer rides?~~ *(Compound)* | *(For Riders):* How do you normally find someone to share a ride with?<br>*(For Drivers):* How do passengers normally find you when you offer rides? | Probing |
| **5** | Q7: What usually happens when a ride arrangement changes or someone cancels? | What usually happens when a ride arrangement changes or someone cancels? | Exception-seeking |
| **6** | Q9: Which areas or locations do you normally travel from when coming to the university? | Which areas or landmarks do you commonly travel from when coming to the university? | Open |
| **7** | Q10: ~~How do you normally decide where and when to meet someone when arranging a shared ride?~~ *(Compound)* | How do you normally decide **where** to meet someone? *(Follow-up: And how do you decide **when** to leave?)* | Probing |
| **8** | Q14: ~~How do you currently establish whether someone offering or requesting a ride is genuinely a member of the university community?~~ *(Leading)* | How do you currently know who the other person is before agreeing to share a ride? | Probing |
| **9** | Q16: ~~What would make you feel more confident about sharing a ride with another student or staff member?~~ *(Assumes low confidence)* | What affects your confidence when deciding whether to share a ride with another student or staff member? | Open |
| **10** | Q21: ~~How do you think the cost of a shared ride should be determined and communicated to passengers?~~ *(Compound)* | How do you think the cost of a shared ride should be determined? *(Follow-up: How should it be communicated before a trip?)* | Open |
| **11** | *(Role-specific - merged duplicate Q22/Q27 for Drivers and Q18/Q30 for Riders)* | *(For Drivers):* How do you manage available seats, and what do you need to know about a passenger before accepting them?<br>*(For Riders):* What information do you need to see before confirming a seat request? | Probing / Open |
| **12** | Q32: ~~Is there anything about your transportation experiences or expectations for the proposed carpool application that you think we should understand but have not discussed?~~ | **What have I not asked you about?** | Closing |

#### Summary of Changes Made from the AI Draft
* **Removed duplicates:** Merged overlapping questions (Q22/Q27 for drivers, Q18/Q30 for riders, and the duplicate Q32 closing question).

* **Fixed bias & structure issues missed by the AI in part (e):** Reworded the closed opener (Q5), split compound questions (Q5, Q6, Q10, Q21), and softened leading/presumptive wording (Q14, Q16).

* **Right-sized for time:** Trimmed the original 32-question list down to 12 core questions to fit comfortably inside a 10-15 minute remote interview.

* **Preserved closing standard:** Kept the exact closing question *"What have I not asked you about?"*.

#### Closing Script
Thank you for taking the time to speak with us and share your experiences. Within 24 hours, I will send you a brief written summary of what we understood from our conversation so you can confirm everything is accurate.


 ---

 ## 3. Interview Transcripts

 ### Transcript TR-01 - SH-01 (Student Rider)
 * **Date & Time:** 2026-12-18, 19:44 WAT
 * **Platform:** Whatsapp Voice Call
 * **Interviewer:** Godspower Ivan
 * **Notetaker:** Jedidiah Obi-Nwankwo
 * **Permission Given:** Yes

   **Interviewer:** Can you describe how you normally travel to and from Nile University?
   
   **SH-01:** I travel using the bus from my off-campus going and coming back, but I also use Bolt, bike or keke to come back as well.

   **Interviewer:** What difficulties, if any, do you experience when travelling to or from the university?
   
   **SH-01:** I experience traffics

   **Interviewer:** Tell me about any experience you have had sharing a ride with another student or staff member to and from the campus?

   **SH-01:** I have to wait extra in the bus because every other persons closing time for their lectures is different.

   **Interviewer:** How do you normally find someone to share a ride with?

   **SH-01:** I go with my friends.

   **Interviewer:** What usually happens when a ride arrangement changes or someone cancels?

   **SH-01:** Personally, I find my own ride if something happens with the person I'm suppose to share with.

   **Interviewer:** Which areas or landmarks do you commonly travel from when coming to the university?

   **SH-01:** Nile Flyover.

   **Interviewer:** How do you normally decide where to meet someone?

   **SH-01:** We'll meet up where the driver said we should after we've discussed how to split the bill.

   **Interviewer:** And how do you decide when to leave?

   **SH-01:** It depends.

   **Interviewer:** How do you currently know who the other person is before agreeing to share a ride?

   **SH-01:** Most of the time, it's people in my department who are in the same off-campus as me.

   **Interviewer:** What affects your confidence when deciding whether to share a ride with another student  or staff member?

   **SH-01:** It's not everyone you enter the car with. They have to feel trustworthy and I have to feel safe.

   **Interviewer:** How do you think the cost of a shared ride should be determined?

   **SH-01:** If it's two people you divide by 2, if it's three people, divide by 3. Quite simple.

   **Interviewer:** How should it be communicated before a trip?

   **SH-01:** Anyhow both sides agree on.

   **Interviewer:** What information do you need to see before confirming a seat request?

   **SH-01:** The plate number, color and type of car, driver's profile picture and reviews from other people on how good of a driver he is.

   **Interviewer:** What have I not asked you about?

   **SH-01:**

   ### Transcript TR-02 - SH-02 (Private Car Driver)
   * **Date & Time:** 2026-12-19, 19:08 WAT
   * **Platform:** Phone Call
   * **Interviewer:** Ndiokwelu Chukwuebuka
   * **Note-Taker:** Ndiokwelu Chukwuebuka
   * **Permission Given:** Yes

     **Interviewer:** Can you describe how you normally travel to and from Nile University?
     
**SH_02:** I drive my own car to and from campus almost every weekday. Depending on my lecture schedule, I usually leave home early in the morning and head back late in the afternoon or early evening once my last class is done.

​**Interviewer:** What difficulties, if any, do you experience when travelling to or from the university?

**SH_02:** Traffic congestion around major junctions is horrible and fuel costs have also gone up quite a bit, so driving these days is expensive.

​**Interviewer:** Tell me about any experience you have had sharing a ride with another student or staff member to or from campus.

**SH_02:** Most of the time, I go out with a few friends from campus to different places, its nice.

​**Interviewer:** How do passengers normally find you when you offer rides?

**SH_02:** I usually just send messages letting people know what time I’m leaving and where I'm going, and anyone interested replies.

​**Interviewer:** What usually happens when a ride arrangement changes or someone cancels?

**SH_02:** I'll just leave on my own.

​**Interviewer:** Which areas or landmarks do you commonly travel from when coming to the university?

**SH_02:** I usually drive in from Maitama straight down

​**Interviewer:** How do you normally decide where to meet someone? (Follow-up: And how do you decide when to leave?)

**SH_02:** They send texts of where they are and then I meet them. Whenever I'm bored.

​**Interviewer:** How do you currently know who the other person is before agreeing to share a ride?

**SH_02:** I only take people I already know from class, my friends or friends of my close friends.

​**Interviewer:** What affects your confidence when deciding whether to share a ride with another student or staff member?

**SH_02:** Nothing does, honestly.

​**Interviewer:** How do you think the cost of a shared ride should be determined? (Follow-up: How should it be communicated before a trip?)

**SH_02:** I usually give free rides because they're my friends but if I were to charge, it would be based on distance of the place from where my car currently is at that time. We would agree before I start driving.

​**Interviewer:** How do you manage available seats, and what do you need to know about a passenger before accepting them?

**SH_02:** I go with my friends or alone if no one asks. I don't accept those I don't have connections with.

​**Interviewer:** What have I not asked you about?

**SH_02:** I don't know, you're the one doing the interview, I think that's all.
  

 ---

 ## 4. Documents

 ### 4.1 Document Inventory (Reliable vs. Unreliable Evidence)
 | Doc ID | Document Name | Source | Reliable Evidence About | Unreliable Evidence About |
 | :--- | :--- | :--- | :--- | :--- |
 | DOC-01 | Nile University Academic Timetable | PDF File | Official lecture start/end hours | Informal arrival habits / cancelled classes |
 | DOC-02 | Nile University Parking Policy | PDF File | Official vehicle access & parking rules | How strictly rules are enforced at the gate |
 | DOC-03 | Student & Staff ID Card Layout | Persons | Official identity fields (matric/staff ID, name) | Whether someone is currently allowed to drive |

 ### 4.2 Completed Reading Notes & Extracted Business Rules
 * **BR-01 (DOC-01):** Peak Lecture hours are between 9AM and 5PM.
 * **BR-02 (DOC-02):** All motor vehicles parked at the hostel or on campus must be registered with the security department and have a valid parking permit displayed from inside the vehicle.

### 4.3 Extracted Data Items
| Data Item | Source Document | Notes |
| :--- | :--- | :--- |
| Matric / Staff ID Number | DOC-03 | Used to verify university affiliation |
| Lecture Block Start/End Time | DOC-01 | Informs peak morning/evening commute windows |
| Vehicle Parking Permit Status | DOC-02 | Confirms whether a car is cleared for campus entry |

 ---
 
 ## 5. Observation Notes

 ---

 ## 6. Photographed Documents

 ---

 ## 7. Evidence Index for Traceability

 ---
