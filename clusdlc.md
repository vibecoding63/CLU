SOFTWARE DEVELOPMENT LIFE CYCLE PAKAGE FOR THE REDEPLOYMENT OF THE CHRISLAND UNIVERSITY STUDENT PORTAL

A) Clarified Idea Summary
Project Name Options
1.	Chrisland SmartCampus Portal

2.	Chrisland Unified Student System (CUSS)

3.	Chrisland Digital Academic Platform (CDAP)

Chosen Name: Chrisland SmartCampus Portal
________________________________________
One-Sentence Pitch	
A modern, secure, modular student portal that integrates admissions, academic records, course registration, payments, and academic services into one scalable digital platform.
________________________________________
Problem Statement
Students, lecturers, and administrators at Chrisland University experience system failures, security risks, and slow performance due to an outdated student portal built on Python 2.7 and deprecated frameworks.
________________________________________
Target Users
Primary Users
●	Undergraduate students

●	BMS students

●	Postgraduate students

Secondary Users
●	Academic staff

●	ICT administrators

●	Registry staff

●	Finance department

________________________________________
Core Feature
Integrated Student Information System (SIS) that centralizes student data, academic records, course registration, and financial transactions.
________________________________________
Must-Have Features
1.	Secure authentication system

2.	Course registration system

3.	Fee payment & harmonized ledger

4.	Results processing & GPA computation

5.	Student information management

________________________________________
Nice-to-Have Features
1.	Mobile-friendly progressive web app

2.	AI academic advisor

3.	Hostel accommodation system

4.	Notifications system

5.	LMS integration

________________________________________
Constraints
Platform
●	Web-based

●	Cloud + on-prem hybrid hosting

Budget
Estimated project cost: $45,000 – $75,000
Compliance
●	Nigerian Data Protection Regulation (NDPR)

●	Academic data confidentiality

Operational
●	Must handle peak loads during registration periods.

________________________________________

Assumptions
1.	Chrisland ICT Directorate will manage internal servers.

2.	Student data migration from the existing portal is available.

3.	Payment gateway integrations are available (Paystack/Flutterwave).

4.	ICT team has DevOps capability.

5.	LMS integration will use REST APIs.

________________________________________
MVP Scope Statement
The MVP will deliver the core academic and financial workflow required for the 2026/2027 session.
MVP Includes
●	Authentication

●	Student dashboard

●	Course registration

●	Fee payment

●	Results viewing

●	Student profile

●	Admin dashboard

Out of Scope for MVP
●	AI academic advisor

●	Hostel system

●	Alumni portal

●	Mobile native app

●	Advanced analytics

________________________________________
B) Planning Brief
Project Name
Chrisland SmartCampus Portal
________________________________________
Problem Statement
The existing portal is built on deprecated technologies causing performance issues, security vulnerabilities, and integration limitations. A modern architecture is required to support academic growth and scalability.
________________________________________
Objectives (SMART)
Objective	Metric
Improve portal uptime	99.9% uptime
Reduce page load times	<2 seconds
Handle concurrent users	10,000 users
Improve security	OWASP compliance
Integrate university systems	LMS + Payment gateway
________________________________________
Target Personas
Student
Needs fast course registration, fee payment, and result access.
Lecturer
Needs tools to upload grades and manage students.
Admin
Needs centralized academic and financial management.
________________________________________
Core Feature
Unified Student Information System.
________________________________________
Must-Have Features
●	Authentication

●	Student dashboard

●	Course registration

●	Fee payment

●	Results viewing

________________________________________
Nice-to-Have
●	Notifications

●	Messaging

●	Hostel allocation

●	Mobile app

●	Analytics dashboard

________________________________________
Success Criteria
Metric	Target
System uptime	99.9%
Registration crash rate	<1%
User satisfaction	90% positive
Payment success rate	98%
________________________________________
Risks & Mitigation
Risk	Mitigation
Data migration errors	staged migration testing
System overload	Redis caching
Security breaches	JWT + OAuth2
Integration failures	API versioning
________________________________________
Delivery Milestones
Phase 1 (MVP) – 6 Months
Core portal functions.
Phase 2 – 3 Months
Hostel, messaging, transcript automation.
Phase 3 – 3 Months
AI analytics and system integrations.
________________________________________
C) Software Requirements Specification (SRS)
1. Purpose
Define system requirements for the Chrisland SmartCampus Portal.
________________________________________
2. Scope
In Scope
●	Student accounts

●	Course registration

●	Fee payments

●	Results processing

●	Academic records

Out of Scope
●	Alumni portal

●	AI advising system

●	Mobile apps

________________________________________
3. Users & Use Cases
ID	Use Case
UC1	Student login
UC2	Register courses
UC3	Pay school fees
UC4	View results
UC5	Update profile
UC6	Admin manage students
UC7	Lecturer upload results
UC8	View financial ledger
________________________________________
4. Functional Requirements
FR1 Authentication
Priority: Must
Description: Users must securely log in.
Acceptance Criteria
 Given valid credentials
 When user logs in
 Then dashboard loads.
________________________________________
FR2 Student Dashboard
Priority: Must
Displays academic overview.
Acceptance
 Given login
 When dashboard loads
 Then GPA and notifications display.
________________________________________
FR3 Course Registration
Priority: Must
Students register semester courses.
Acceptance
 Given available courses
 When student selects courses
 Then system validates credits.
________________________________________
FR4 Fee Payment
Priority: Must
Students pay fees via payment gateway.
Acceptance
 Given unpaid fees
 When payment completes
 Then ledger updates.
________________________________________
FR5 Results Viewing
Priority: Must
Students view academic results.
Acceptance
 Given results uploaded
 When student opens results page
 Then grades display.
________________________________________
FR6 Profile Management
Priority: Should
Students update personal data.
________________________________________
FR7 Admin Student Management
Priority: Must
Admins manage student records.
________________________________________
FR8 Lecturer Result Upload
Priority: Must
Lecturers upload grades.
________________________________________
FR9 Notification System
Priority: Should
Portal sends alerts.
________________________________________
FR10 Transcript Request
Priority: Could
Students request transcripts.
________________________________________
FR11 System Integration API
Priority: Should
Portal connects with LMS.
________________________________________
FR12 Audit Logs
Priority: Must
Track all system activities.
________________________________________
5. Non-Functional Requirements
Performance
●	Response time <2s

Security
●	OAuth2 authentication

●	HTTPS encryption

●	OWASP compliance

Privacy
●	NDPR compliant

Reliability
●	99.9% uptime

Accessibility
●	WCAG 2.1 standards

________________________________________
6. Risks
●	Data corruption

●	Integration failure

●	Peak load crashes

________________________________________
7. Acceptance Checklist
✔ Secure login
 ✔ Course registration works
 ✔ Payments update ledger
 ✔ Results display correctly
 ✔ Admin panel functional
________________________________________
D) Design Document Specification (DDS)
1. Overview
The system uses a micro-modular architecture with REST APIs.
________________________________________
2. Architecture
Frontend
Next.js + Tailwind
Backend
Django REST API
Storage
PostgreSQL + Redis cache
________________________________________
3. Pages & Navigation
Page	Route
Login	/login
Dashboard	/dashboard
Profile	/profile
Course Registration	/courses
Fees	/fees
Results	/results
Admin Panel	/admin
________________________________________
4. Components
1.	Navbar

2.	Sidebar

3.	LoginForm

4.	CourseTable

5.	PaymentButton

6.	ResultTable

7.	NotificationPanel

8.	ProfileCard

9.	GPAWidget

10.	LedgerTable

11.	AdminStudentTable

12.	UploadResultsForm

________________________________________
5. Data Model
Student
●	id

●	matric_number

●	name

●	department

Course
●	id

●	course_code

●	units

Registration
●	student_id

●	course_id

Payment
●	student_id

●	amount

●	status

Result
●	student_id

●	course_id

●	grade

________________________________________
6. Data Flow
1.	Student logs in

2.	JWT token issued

3.	Frontend calls API

4.	API queries database

5.	Redis caches response

6.	Data displayed

________________________________________
7. API Endpoints
Endpoint	Method
/api/login	POST
/api/student	GET
/api/courses	GET
/api/register	POST
/api/pay	POST
/api/results	GET
________________________________________
8. Deployment
●	GitHub repository

●	Docker containers

●	Vercel frontend

●	DigitalOcean VPS backend

________________________________________
9. Folder Structure
/src
/components
/pages
/api
/lib
/styles
/hooks
/utils
________________________________________
10. Design System
Style Keywords
Academic, Clean, Professional
Colors
Primary
 #1A4D8F
Secondary
 #0E9F6E
CTA
 #F59E0B
Background
 #F5F7FA
Text
 #1F2937
________________________________________
Typography
Headings: Inter
 Body: Roboto
________________________________________
UI Rules
●	Buttons radius 8px

●	Cards shadow-sm

●	Forms labeled

________________________________________
Accessibility Checklist
✔ keyboard navigation
 ✔ ARIA labels
 ✔ color contrast 4.5+
________________________________________
E) Test Plan
Test Strategy
Combination of:
●	Unit testing

●	Integration testing

●	End-to-end testing

________________________________________
Test Environment
●	Chrome

●	Firefox

●	PostgreSQL staging database

________________________________________
Test Cases (Sample of 25)
ID	FR	Feature	Steps	Expected	Negative
TC1	FR1	Login	Enter valid login	Dashboard loads	N
TC2	FR1	Login	Wrong password	Error message	Y
TC3	FR2	Dashboard	Login	Widgets display	N
TC4	FR3	Course	Select courses	Registration success	N
TC5	FR3	Course	Over credit	Validation error	Y
TC6	FR4	Payment	Pay fees	Ledger updates	N
TC7	FR4	Payment	Cancel payment	No update	Y
TC8	FR5	Results	View results	Grades display	N
TC9	FR5	Results	No result	Message shown	Y
TC10	FR6	Profile	Update phone	Saved	N
TC11	FR7	Admin	Add student	Record saved	N
TC12	FR7	Admin	Duplicate ID	Error	Y
TC13	FR8	Lecturer	Upload grades	Grades stored	N
TC14	FR8	Lecturer	Wrong format	Error	Y
TC15	FR9	Notification	Send message	Student receives	N
TC16	FR9	Notification	Empty message	Error	Y
TC17	FR10	Transcript	Request	Ticket created	N
TC18	FR11	LMS API	Sync courses	Data imported	N
TC19	FR11	LMS API	Invalid token	Reject	Y
TC20	FR12	Audit	Login event	Log stored	N
TC21	FR3	Course	Drop course	Removed	N
TC22	FR4	Payment	Retry payment	Success	N
TC23	FR2	Dashboard	Load heavy data	<2s	N
TC24	FR6	Profile	Upload photo	Saved	N
TC25	FR12	Audit	Admin action	Logged	N
________________________________________
Regression Checklist
●	Login

●	Registration

●	Payments

●	Results

●	Admin access

●	API endpoints

●	Performance

●	Security tokens

●	Data validation

●	Notifications

________________________________________
Bug Report Template
Title
 Environment
 Steps to Reproduce
 Expected Result
 Actual Result
 Severity
 Screenshots
________________________________________
F) Traceability Matrix
FR	Pages	Components	Test Cases
FR1	Login	LoginForm	TC1–TC2
FR2	Dashboard	GPAWidget	TC3
FR3	Courses	CourseTable	TC4–TC5
FR4	Fees	PaymentButton	TC6–TC7
FR5	Results	ResultTable	TC8–TC9
FR6	Profile	ProfileCard	TC10
FR7	Admin	AdminStudentTable	TC11–TC12
FR8	Lecturer	UploadResultsForm	TC13–TC14
FR9	Dashboard	NotificationPanel	TC15–TC16
FR10	Transcript	RequestForm	TC17
FR11	API	IntegrationService	TC18–TC19
FR12	All	AuditLogger	TC20–TC25
________________________________________
G) Build Prompt Pack
1️⃣ Repo Setup Prompt
Audit the repository structure.
Detect Next.js version and router type.
Set up environment variables and linting.
Initialize Tailwind and TypeScript configuration.
________________________________________
2️⃣ Database Setup Prompt
Design PostgreSQL schema for:
Students
Courses
Registrations
Payments
Results

Generate migrations and seed scripts.
________________________________________
3️⃣ UI Shell Prompt
Create a responsive layout with:

Sidebar navigation
Top navbar
Protected dashboard layout

Routes:
dashboard
courses
fees
results
profile
admin
________________________________________
4️⃣ Core Pages Prompt
Implement pages:

Dashboard
Course Registration
Fees Payment
Results
Profile

Use API calls and loading states.
________________________________________
5️⃣ Auth Prompt
Implement authentication using JWT.

Login page
Token storage
Protected routes
Session expiration
________________________________________
6️⃣ API Routes Prompt
Create API endpoints:

/login
/student
/courses
/register
/pay
/results

Include validation and error handling.
________________________________________
7️⃣ State Management Prompt
Implement global state using React Context or Zustand.

Manage:

auth
student profile
course selections
notifications
________________________________________
8️⃣ Seed Data Prompt
Generate sample data for:

100 students
50 courses
sample results
sample payments
________________________________________
9️⃣ QA Prompt
Run functional tests for FR1–FR12.

Generate test results report.
________________________________________
🔟 Deployment Prompt
Deploy frontend to Vercel.

Backend to DigitalOcean.

Configure env variables:

DATABASE_URL
JWT_SECRET
PAYMENT_GATEWAY_KEY

Enable monitoring logs.
________________________________________
✅ This document now functions as a complete professional SDLC blueprint ready for:
●	software development teams

●	procurement approval

●	technical architecture review

●	implementation kickoff

SDLC package for the redevelopment of the Chrisland University Student Portal.
 Project Category Selected: Tech & SaaS (Education Technology / University Information System) 🎓💻
________________________________________
A) Clarified Idea Summary
Project Name Options
1.	Chrisland SmartCampus Portal

2.	Chrisland Unified Student System (CUSS)

3.	Chrisland Digital Academic Platform (CDAP)

Chosen Name: Chrisland SmartCampus Portal
________________________________________
One-Sentence Pitch
A modern, secure, modular student portal that integrates admissions, academic records, course registration, payments, and academic services into one scalable digital platform.
________________________________________
Problem Statement
Students, lecturers, and administrators at Chrisland University experience system failures, security risks, and slow performance due to an outdated student portal built on Python 2.7 and deprecated frameworks.
________________________________________
Target Users
Primary Users
●	Undergraduate students

●	BMS students

●	Postgraduate students

Secondary Users
●	Academic staff

●	ICT administrators

●	Registry staff

●	Finance department

________________________________________
Core Feature
Integrated Student Information System (SIS) that centralizes student data, academic records, course registration, and financial transactions.
________________________________________
Must-Have Features
1.	Secure authentication system

2.	Course registration system

3.	Fee payment & harmonized ledger

4.	Results processing & GPA computation

5.	Student information management

________________________________________
Nice-to-Have Features
1.	Mobile-friendly progressive web app

2.	AI academic advisor

3.	Hostel accommodation system

4.	Notifications system

5.	LMS integration

________________________________________
Constraints
Platform
●	Web-based

●	Cloud + on-prem hybrid hosting

Budget
Estimated project cost: $45,000 – $75,000
Compliance
●	Nigerian Data Protection Regulation (NDPR)

●	Academic data confidentiality

Operational
●	Must handle peak loads during registration periods.

________________________________________
Assumptions
1.	Chrisland ICT Directorate will manage internal servers.

2.	Student data migration from the existing portal is available.

3.	Payment gateway integrations are available (Paystack/Flutterwave).

4.	ICT team has DevOps capability.

5.	LMS integration will use REST APIs.

________________________________________
MVP Scope Statement
The MVP will deliver the core academic and financial workflow required for the 2026/2027 session.
MVP Includes
●	Authentication

●	Student dashboard

●	Course registration

●	Fee payment

●	Results viewing

●	Student profile

●	Admin dashboard

Out of Scope for MVP
●	AI academic advisor

●	Hostel system

●	Alumni portal

●	Mobile native app

●	Advanced analytics

________________________________________
B) Planning Brief
Project Name
Chrisland SmartCampus Portal
________________________________________
Problem Statement
The existing portal is built on deprecated technologies causing performance issues, security vulnerabilities, and integration limitations. A modern architecture is required to support academic growth and scalability.
________________________________________
Objectives (SMART)
Objective	Metric
Improve portal uptime	99.9% uptime
Reduce page load times	<2 seconds
Handle concurrent users	10,000 users
Improve security	OWASP compliance
Integrate university systems	LMS + Payment gateway
________________________________________
Target Personas
Student
Needs fast course registration, fee payment, and result access.
Lecturer
Needs tools to upload grades and manage students.
Admin
Needs centralized academic and financial management.
________________________________________
Core Feature
Unified Student Information System.
________________________________________
Must-Have Features
●	Authentication

●	Student dashboard

●	Course registration

●	Fee payment

●	Results viewing

________________________________________
Nice-to-Have
●	Notifications

●	Messaging

●	Hostel allocation

●	Mobile app

●	Analytics dashboard

________________________________________
Success Criteria
Metric	Target
System uptime	99.9%
Registration crash rate	<1%
User satisfaction	90% positive
Payment success rate	98%
________________________________________
Risks & Mitigation
Risk	Mitigation
Data migration errors	staged migration testing
System overload	Redis caching
Security breaches	JWT + OAuth2
Integration failures	API versioning
________________________________________
Delivery Milestones
Phase 1 (MVP) – 6 Months
Core portal functions.
Phase 2 – 3 Months
Hostel, messaging, transcript automation.
Phase 3 – 3 Months
AI analytics and system integrations.
________________________________________
C) Software Requirements Specification (SRS)
1. Purpose
Define system requirements for the Chrisland SmartCampus Portal.
________________________________________
2. Scope
In Scope
●	Student accounts

●	Course registration

●	Fee payments

●	Results processing

●	Academic records

Out of Scope
●	Alumni portal

●	AI advising system

●	Mobile apps

________________________________________
3. Users & Use Cases
ID	Use Case
UC1	Student login
UC2	Register courses
UC3	Pay school fees
UC4	View results
UC5	Update profile
UC6	Admin manage students
UC7	Lecturer upload results
UC8	View financial ledger
________________________________________
4. Functional Requirements
FR1 Authentication
Priority: Must
Description: Users must securely log in.
Acceptance Criteria
 Given valid credentials
 When user logs in
 Then dashboard loads.
________________________________________
FR2 Student Dashboard
Priority: Must
Displays academic overview.
Acceptance
 Given login
 When dashboard loads
 Then GPA and notifications display.
________________________________________
FR3 Course Registration
Priority: Must
Students register semester courses.
Acceptance
 Given available courses
 When student selects courses
 Then system validates credits.
________________________________________
FR4 Fee Payment
Priority: Must
Students pay fees via payment gateway.
Acceptance
 Given unpaid fees
 When payment completes
 Then ledger updates.
________________________________________
FR5 Results Viewing
Priority: Must
Students view academic results.
Acceptance
 Given results uploaded
 When student opens results page
 Then grades display.
________________________________________
FR6 Profile Management
Priority: Should
Students update personal data.
________________________________________
FR7 Admin Student Management
Priority: Must
Admins manage student records.
________________________________________
FR8 Lecturer Result Upload
Priority: Must
Lecturers upload grades.
________________________________________
FR9 Notification System
Priority: Should
Portal sends alerts.
________________________________________
FR10 Transcript Request
Priority: Could
Students request transcripts.
________________________________________
FR11 System Integration API
Priority: Should
Portal connects with LMS.
________________________________________
FR12 Audit Logs
Priority: Must
Track all system activities.
________________________________________
5. Non-Functional Requirements
Performance
●	Response time <2s

Security
●	OAuth2 authentication

●	HTTPS encryption

●	OWASP compliance

Privacy
●	NDPR compliant

Reliability
●	99.9% uptime

Accessibility
●	WCAG 2.1 standards

________________________________________
6. Risks
●	Data corruption

●	Integration failure

●	Peak load crashes

________________________________________
7. Acceptance Checklist
✔ Secure login
 ✔ Course registration works
 ✔ Payments update ledger
 ✔ Results display correctly
 ✔ Admin panel functional
________________________________________
D) Design Document Specification (DDS)
1. Overview
The system uses a micro-modular architecture with REST APIs.
________________________________________
2. Architecture
Frontend
Next.js + Tailwind
Backend
Django REST API
Storage
PostgreSQL + Redis cache
________________________________________
3. Pages & Navigation
Page	Route
Login	/login
Dashboard	/dashboard
Profile	/profile
Course Registration	/courses
Fees	/fees
Results	/results
Admin Panel	/admin
________________________________________
4. Components
1.	Navbar

2.	Sidebar

3.	LoginForm

4.	CourseTable

5.	PaymentButton

6.	ResultTable

7.	NotificationPanel

8.	ProfileCard

9.	GPAWidget

10.	LedgerTable

11.	AdminStudentTable

12.	UploadResultsForm

________________________________________
5. Data Model
Student
●	id

●	matric_number

●	name

●	department

Course
●	id

●	course_code

●	units

Registration
●	student_id

●	course_id

Payment
●	student_id

●	amount

●	status

Result
●	student_id

●	course_id

●	grade

________________________________________
6. Data Flow
1.	Student logs in

2.	JWT token issued

3.	Frontend calls API

4.	API queries database

5.	Redis caches response

6.	Data displayed

________________________________________
7. API Endpoints
Endpoint	Method
/api/login	POST
/api/student	GET
/api/courses	GET
/api/register	POST
/api/pay	POST
/api/results	GET
________________________________________
8. Deployment
●	GitHub repository

●	Docker containers

●	Vercel frontend

●	DigitalOcean VPS backend

________________________________________
9. Folder Structure
/src
/components
/pages
/api
/lib
/styles
/hooks
/utils
________________________________________
10. Design System
Style Keywords
Academic, Clean, Professional
Colors
Primary
 #1A4D8F
Secondary
 #0E9F6E
CTA
 #F59E0B
Background
 #F5F7FA
Text
 #1F2937
________________________________________
Typography
Headings: Inter
 Body: Roboto
________________________________________
UI Rules
●	Buttons radius 8px

●	Cards shadow-sm

●	Forms labeled

________________________________________
Accessibility Checklist
✔ keyboard navigation
 ✔ ARIA labels
 ✔ color contrast 4.5+
________________________________________
E) Test Plan
Test Strategy
Combination of:
●	Unit testing

●	Integration testing

●	End-to-end testing

________________________________________
Test Environment
●	Chrome

●	Firefox

●	PostgreSQL staging database

________________________________________
Test Cases (Sample of 25)
ID	FR	Feature	Steps	Expected	Negative
TC1	FR1	Login	Enter valid login	Dashboard loads	N
TC2	FR1	Login	Wrong password	Error message	Y
TC3	FR2	Dashboard	Login	Widgets display	N
TC4	FR3	Course	Select courses	Registration success	N
TC5	FR3	Course	Over credit	Validation error	Y
TC6	FR4	Payment	Pay fees	Ledger updates	N
TC7	FR4	Payment	Cancel payment	No update	Y
TC8	FR5	Results	View results	Grades display	N
TC9	FR5	Results	No result	Message shown	Y
TC10	FR6	Profile	Update phone	Saved	N
TC11	FR7	Admin	Add student	Record saved	N
TC12	FR7	Admin	Duplicate ID	Error	Y
TC13	FR8	Lecturer	Upload grades	Grades stored	N
TC14	FR8	Lecturer	Wrong format	Error	Y
TC15	FR9	Notification	Send message	Student receives	N
TC16	FR9	Notification	Empty message	Error	Y
TC17	FR10	Transcript	Request	Ticket created	N
TC18	FR11	LMS API	Sync courses	Data imported	N
TC19	FR11	LMS API	Invalid token	Reject	Y
TC20	FR12	Audit	Login event	Log stored	N
TC21	FR3	Course	Drop course	Removed	N
TC22	FR4	Payment	Retry payment	Success	N
TC23	FR2	Dashboard	Load heavy data	<2s	N
TC24	FR6	Profile	Upload photo	Saved	N
TC25	FR12	Audit	Admin action	Logged	N
________________________________________
Regression Checklist
●	Login

●	Registration

●	Payments

●	Results

●	Admin access

●	API endpoints

●	Performance

●	Security tokens

●	Data validation

●	Notifications

________________________________________
Bug Report Template
Title
 Environment
 Steps to Reproduce
 Expected Result
 Actual Result
 Severity
 Screenshots
________________________________________
F) Traceability Matrix
FR	Pages	Components	Test Cases
FR1	Login	LoginForm	TC1–TC2
FR2	Dashboad	GPAWidget	TC3
FR3	Courses	CourseTable	TC4–TC5
FR4	Fees	PaymentButton	TC6–TC7
FR5	Results	ResultTable	TC8–TC9
FR6	Profile	ProfileCard	TC10
FR7	Admin	AdminStudentTable	TC11–TC12
FR8	Lecturer	UploadResultsForm	TC13–TC14
FR9	Dashboad	NotificationPanel	TC15–TC16
FR10	Transcript	RequestForm	TC17
FR11	API	IntegrationService	TC18–TC19
FR12	All	AuditLogger	TC20–TC25
________________________________________


