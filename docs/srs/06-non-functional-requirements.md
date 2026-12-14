# 6. Non-Functional Requirements
## 6.1 Performance Requirements
- **NFR-01: Page & API Response time:** Browsing rides along fixed regions around NILE University, viewing landmarks, departure time, and the available seats shall load within 2.5 seconds normally and 4 seconds during peek computer hours.
- **NFR-02:Seat Reservations & Concurrency:** Seat reservations and cancellations shall process within 2 seconds, using database transactions or locking to prevent double-booking the last  available seat.

- **NFR-03:Search & Filtering:** Filtering rides by fixed region, landmark, departure time, or cost shall complete in under 1 second.

- **NFR-04:Peak Load Heading:** The system shall support at least 500 concurrent users during morning arrival and afternoon dismissal rushes without dropping request.

- **NFR-05:Mobile Network Efficiency:** API payloads and assets shall remain lightweight so screen loads smoothly on mid raged smart phones over variable cellular connections.

## 6.2 Security and Privacy Requirements
- **NFR-06:Verification & Role Access:** Only verified Nile University student and vetteds daily computers may access active driver or rider features, enforced vai Role Based Access Control (RBAC).

- **NFR-07:Authentication & Passwords:** Passwords must be hashed using strong algorithms and user sessions must rely on secure, expiring tokens invalidation immediately on logout.

- **NFR-08:Data Encryption:** All network traffic must use HTTPS(TLS 1.2+), and sensitive data at rest must be encrypted. 

- **NFR-09:Input Validation:** All user inputs must be validation server side to prevent SQL injection, XSS, CSRF, and unauthorized record access.

- **NFR-10:Privacy & Audit Logs:** Users shall only see minimal personal details required to coordinate a confirmed ride with account deletion controls and audit logs tracking key security and booking events.

## 6.3 Usability and Availabiity
- **NFR-11:Simple Booking & Posting Flow:** verified users shall be to browse fixed regions, check seats, departure time, landmarks, and cost, and reserve or post a ride in 3 steps.

- **NFR-12:clear feedback & Error states:** Key ride details must be clearly visible, and failed action must display plain language messages instead of raw error code.

- ** NFR-13:Responsive & Accessible UI:** The interface shall work smoothly across mobile and desktop screen with readable contrast, clear labels, and status indicators that do not rely on color alone.

- **NFR-14:System Uptime:** The platform shall target 99.5% availability during active campus hours, scheduling routine maintenance during low traffic night windows. 

- **NFR-15:Backup % Recovery:** Automated daily backups shall be maintained off host with a recovery pinot object(RPO) under 24 hours and a Recovery Time Objective(RTO) under 2 hours. 

