<html>
<body>
<!--StartFragment--><h3><strong>NSU Advising System Documentation</strong></h3><hr><h2><strong>Table of Contents</strong></h2><ol><li>Introduction<br>1.1 Overview<br>1.2 Scope</li><li>System Features</li><li>User Stories</li><li>Database Design<br>4.1 Entities and Attributes<br>4.2 Entity-Relationship Diagram</li><li>UI Design</li><li>API Endpoints</li><li>Security Features</li><li>Testing Strategy</li><li>Deployment and Maintenance</li></ol><hr><h2><strong>1. Introduction</strong></h2><h3><strong>1.1 Overview</strong></h3><p>The NSU Advising System automates and simplifies the academic advising process for students, advisors, and administrators at North South University. The system facilitates course registration, advising approvals, and progress tracking to enhance efficiency and transparency.</p><h3><strong>1.2 Scope</strong></h3><p>The system serves three types of users:</p><ul><li><strong>Students</strong>: Course selection and advising requests.</li><li><strong>Advisors</strong>: Approval/rejection of advising requests and monitoring student progress.</li><li><strong>Administrators</strong>: Managing users, course catalogs, and system settings.</li></ul><hr><h2><strong>2. System Features</strong></h2><ol><li><p><strong>Role-Based Access</strong></p><ul><li>Secure login for students, advisors, and administrators.</li></ul></li><li><p><strong>Course Selection and Advising</strong></p><ul><li>Students select courses and submit advising requests.</li><li>Advisors approve or reject requests with feedback.</li></ul></li><li><p><strong>Progress Tracking</strong></p><ul><li>Displays academic progress for students and advisors.</li></ul></li><li><p><strong>Admin Panel</strong></p><ul><li>User and course management.</li></ul></li></ol><hr><h2><strong>3. User Stories</strong></h2><p>Refer to the <a rel="noopener" href="#"><span>User</span><span> Story</span><span> Section</span></a> for detailed scenarios for students, advisors, and administrators.</p><hr><h2><strong>4. Database Design</strong></h2><h3><strong>4.1 Entities and Attributes</strong></h3><h4><strong>Primary Entities</strong></h4><ol><li><p><strong>User</strong>:</p><ul><li><code>user_id</code> (PK), <code>username</code>, <code>password_hash</code>, <code>role</code>, <code>email</code>.</li></ul></li><li><p><strong>Student</strong>:</p><ul><li><code>student_id</code> (PK), <code>user_id</code> (FK), <code>degree_program</code>, <code>completed_credits</code>, <code>current_courses</code>.</li></ul></li><li><p><strong>Advisor</strong>:</p><ul><li><code>advisor_id</code> (PK), <code>user_id</code> (FK), <code>department</code>.</li></ul></li><li><p><strong>Admin</strong>:</p><ul><li><code>admin_id</code> (PK), <code>user_id</code> (FK), <code>permissions</code>.</li></ul></li><li><p><strong>Course</strong>:</p><ul><li><code>course_id</code> (PK), <code>course_name</code>, <code>prerequisites</code>.</li></ul></li><li><p><strong>Advising</strong>:</p><ul><li><code>advising_id</code> (PK), <code>student_id</code> (FK), <code>advisor_id</code> (FK), <code>selected_courses</code>, <code>approval_status</code>.</li></ul></li><li><p><strong>Registration</strong>:</p><ul><li><code>registration_id</code> (PK), <code>student_id</code> (FK), <code>course_id</code> (FK), <code>registration_status</code>.</li></ul></li></ol><h3><strong>4.2 Entity-Relationship Diagram</strong></h3><p>Refer to the <a rel="noopener" href="#"><span>ER</span><span> Diagram</span><span> Section</span></a>.</p><hr><h2><strong>5. UI Design</strong></h2><h3><strong>5.1 Key Screens</strong></h3><ol><li><p><strong>Login Page</strong>: Role-based login.</p></li><li><p><strong>Student Dashboard</strong>:</p><ul><li>Academic progress tracking.</li><li>Course selection and advising status.</li></ul></li><li><p><strong>Advisor Dashboard</strong>:</p><ul><li>Approve/reject advising requests.</li><li>View student progress.</li></ul></li><li><p><strong>Admin Panel</strong>:</p><ul><li>Manage users and courses.</li></ul></li></ol><p>Refer to the <a rel="noopener" href="#"><span>UI</span><span> Flow</span><span> Diagram</span></a>.</p><hr><h2><strong>6. API Endpoints</strong></h2>
Endpoint | Method | Description | Role
-- | -- | -- | --
/login | POST | Authenticates users | All Users
/students/courses | GET | Fetches available courses | Students
/students/advising | POST | Submits selected courses for approval | Students
/advisors/requests | GET | Retrieves pending advising requests | Advisors
/advisors/approve | POST | Approves/rejects advising requests | Advisors
/admin/users | POST, PUT | Adds or edits users | Admins
/admin/courses | POST, PUT | Manages the course catalog | Admins

<hr><h2><strong>7. Security Features</strong></h2><ol><li><strong>Authentication</strong><ul><li>Single Sign-On (SSO) for login.</li></ul></li><li><strong>Authorization</strong><ul><li>Role-based access control (RBAC).</li></ul></li><li><strong>Data Protection</strong><ul><li>SSL/TLS encryption for all data transmission.</li><li>Passwords hashed using bcrypt.</li></ul></li></ol><hr><h2><strong>8. Testing Strategy</strong></h2><ol><li><strong>Unit Testing</strong><ul><li>Tools: JUnit, Mocha.</li></ul></li><li><strong>Integration Testing</strong><ul><li>Testing interaction between the UI, APIs, and database.</li></ul></li><li><strong>Performance Testing</strong><ul><li>Simulate high traffic using JMeter.</li></ul></li></ol><hr><h2><strong>9. Deployment and Maintenance</strong></h2><ol><li><strong>Deployment</strong><ul><li>Deployed on a cloud platform (AWS, Azure).</li><li>Load balancers for scalability.</li></ul></li><li><strong>Maintenance</strong><ul><li>Periodic backups for the database.</li><li>Regular updates for security patches and new features.</li></ul></li></ol><!--EndFragment-->
</body>
</html>NSU Advising System Documentation
Table of Contents
Introduction
1.1 Overview
1.2 Scope
System Features
User Stories
Database Design
4.1 Entities and Attributes
4.2 Entity-Relationship Diagram
UI Design
API Endpoints
Security Features
Testing Strategy
Deployment and Maintenance
1. Introduction
1.1 Overview
The NSU Advising System automates and simplifies the academic advising process for students, advisors, and administrators at North South University. The system facilitates course registration, advising approvals, and progress tracking to enhance efficiency and transparency.

1.2 Scope
The system serves three types of users:

Students: Course selection and advising requests.
Advisors: Approval/rejection of advising requests and monitoring student progress.
Administrators: Managing users, course catalogs, and system settings.
2. System Features
Role-Based Access

Secure login for students, advisors, and administrators.
Course Selection and Advising

Students select courses and submit advising requests.
Advisors approve or reject requests with feedback.
Progress Tracking

Displays academic progress for students and advisors.
Admin Panel

User and course management.
3. User Stories
Refer to the [User Story Section](https://github.com/AlaminSheikhNaimNSU/CSE327-Project/wiki/_new#) for detailed scenarios for students, advisors, and administrators.

4. Database Design
4.1 Entities and Attributes
Primary Entities
User:

user_id (PK), username, password_hash, role, email.
Student:

student_id (PK), user_id (FK), degree_program, completed_credits, current_courses.
Advisor:

advisor_id (PK), user_id (FK), department.
Admin:

admin_id (PK), user_id (FK), permissions.
Course:

course_id (PK), course_name, prerequisites.
Advising:

advising_id (PK), student_id (FK), advisor_id (FK), selected_courses, approval_status.
Registration:

registration_id (PK), student_id (FK), course_id (FK), registration_status.
4.2 Entity-Relationship Diagram
Refer to the [ER Diagram Section](https://github.com/AlaminSheikhNaimNSU/CSE327-Project/wiki/_new#).

5. UI Design
5.1 Key Screens
Login Page: Role-based login.

Student Dashboard:

Academic progress tracking.
Course selection and advising status.
Advisor Dashboard:

Approve/reject advising requests.
View student progress.
Admin Panel:

Manage users and courses.
Refer to the [UI Flow Diagram](https://github.com/AlaminSheikhNaimNSU/CSE327-Project/wiki/_new#).

6. API Endpoints
Endpoint	Method	Description	Role
/login	POST	Authenticates users	All Users
/students/courses	GET	Fetches available courses	Students
/students/advising	POST	Submits selected courses for approval	Students
/advisors/requests	GET	Retrieves pending advising requests	Advisors
/advisors/approve	POST	Approves/rejects advising requests	Advisors
/admin/users	POST, PUT	Adds or edits users	Admins
/admin/courses	POST, PUT	Manages the course catalog	Admins
7. Security Features
Authentication
Single Sign-On (SSO) for login.
Authorization
Role-based access control (RBAC).
Data Protection
SSL/TLS encryption for all data transmission.
Passwords hashed using bcrypt.
8. Testing Strategy
Unit Testing
Tools: JUnit, Mocha.
Integration Testing
Testing interaction between the UI, APIs, and database.
Performance Testing
Simulate high traffic using JMeter.
9. Deployment and Maintenance
Deployment
Deployed on a cloud platform (AWS, Azure).
Load balancers for scalability.
Maintenance
Periodic backups for the database.
Regular updates for security patches and new features.