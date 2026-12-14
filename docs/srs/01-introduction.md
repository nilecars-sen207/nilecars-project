# 1. Introduction

## 1.1 Purpose
This document specifies the functional and non-functional requirements for NileCars, a web-based ride-sharing and seat-reservation platform designed for verified students and staff of Nile University of Nigeria. It also documents the requirements engineering lifecycle followed by the team-elicitation, analysis, specification, and validation-and serves as the baseline for system design and implementation.


## 1.2 Scope
NileCars connects verified student and staff drivers commuting along fixed corridors around Abuja (Jabi, Utako, LifeCamp, Kado, Wuse, and Airport Road) with verified campus riders. Drivers publish scheduled trips with departure times, ordered pickup/drop-off landmarks, available seats, and seat fares; riders search corridors and reserve seats.

- **In Scope:** University email/ID verification, driver vehicle verification, fixed-corridor trip publishing, landmark-based seat reservation, live seat-count updates, trip status tracking, and admin oversight.

- **Out of Scope (Version 1.0):** Automated in-app payment gateway processing (fares are settled directly between rider and driver upon boarding), live GPS turn-by-turn navigation, and unverified public-ride listings.


## 1.3 Definitions, Acronyms, and Abbreviations
- **SRS:** Software Requirements Specification

- **FR/NFR:** Functional Requirement/Non-Functional Requirement

- **RTM:** Requirements Traceability Matrix

- **UI/UX:** User Interface / User Experience

- **NileCars:** The web-based campus carpooling and seat-reservation platform.

- **Corridor:** A predefined commuting route connecting a residential/commercial zone in Abuja to Nile University (Research & Institution Area, Jabi Airport Bypass).

- **Landmark:** A recognized bus stop, junction, or public building along a corridor where riders board or alight.


## 1.4 Document Overview
This SRS is organized into seven modular sections:
1. **Introduction:** Defines project purpose, scope and terminology.

2. **Requirements Elicitation:** Details stakeholders, campus data-gathering methods, and user needs.

3. **Requirements Analysis & Modeling:** Examines feasibility, system workflows, and MoSCoW prioritization.

4. **Overall System Description:** Describes product perspective, user classes, and operating constraints.

5. **Functional Requirements:** Specifies core system behaviors ('FR-01' through 'FR-12').

6. **Non-Functional Requirements:** Defines performance, security, usability and reliability benchmarks ('NFR-01' through 'NFR-15').

7. **Requirements Validation & Traceability:** Provides validation criteria, a Requirements Traceability Matrix, and team sign-off.


## 1.5 References and Document Overview
- IEEE Std 830-1998/ ISO/IEC/IEEE 29148 - Life Cycle Processes - Requirements Engineering

- SEN 207 Lecture Notes - Software Requirements and Design, Nile University of Nigeria.
