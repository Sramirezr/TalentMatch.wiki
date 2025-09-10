# Deliverable 2: Solution Design + Functionality Preview

---

## 1. Architecture & Data

### 1.1 Deployment Diagram
This diagram represents the deployment of TalentMatch, showing the interaction between client devices, the application server, the database, and external services.

This is the Deployment Diagram for our TalentMatch project. This diagram aims to show where and how the different components of the system, i.e., its infrastructure, are executed.
At the top is the user, who accesses the system from a web browser using the HTTPS protocol.
The application is deployed on a virtual machine in the cloud, represented as a Linux VM server. Within this server, we have three key execution elements:
Python, which is the language in which the project is developed.
Gunicorn, which acts as the WSGI application server responsible for executing Django.
Nginx, which functions as a web server to receive requests and redirect them to the backend.
The main application is Django (talentmatch_app), which uses a SQLite database to store information. Additionally, the repository where the source code is hosted is managed from GitHub.
In summary, this diagram allows us to visually understand the complete flow: from when the user makes a request in the browser, until it is processed on the server and the response is returned, showing all the components involved in the deployment of the application.


![Image](https://github.com/user-attachments/assets/31ca8f37-d4ab-40b2-91da-537b1cc34887)




---

### 1.2 Component Diagram
The following diagram describes the main software modules of TalentMatch and their relationships:
This is the TalentMatch Component Diagram. It divides the system into logical modules and their interfaces.
The central jobs module offers the homepage, statistics, job details, and recommendation pages; it also exposes operations for creating, updating, and deleting applications.
The candidates module manages profiles, skills, and CVs, which are queried by jobs to display information on job postings.
The accounts module concentrates registration, login, and logout; both modules (jobs and candidates) rely on accounts to control access and sessions.
On the left is the template UI that the user navigates through; this UI routes to the backend via urls.py and views.py, which in turn use models, forms, and services.
This way, we can visualize what components make up the application and who depends on whom, without yet going into servers or deployment.


![Image (3)](https://github.com/user-attachments/assets/7590ee2b-bf64-4119-97ca-893a7c6c9bd3)


---

### 1.3 Data Model
The relational database model for TalentMatch:
This is the Relational Data Model Diagram for our TalentMatch project. Here we represent how information is organized in tables, what attributes each table has, and how they relate to each other.
User table
First, we have the user table, which stores information about all system users. This table contains fields such as email, password, and role, which can be candidate, recruiter, or administrator. We also record whether the account is active and the date it was created.
Company table
Next, there is the company table, which stores company data: name, website, location, and description. Each company is linked to a user who acts as its owner or administrator.
Job table
The job table represents job postings. Each posting is associated with a company and has attributes such as title, description, employment type (for example, full-time or part-time), salary range, and the status of the vacancy, which can be open or closed.
Candidate_profile table
Next, we have the candidate_profile, which is the profile of each candidate. Personal information such as names, location, experience, a professional summary, and a link to the resume are stored here. Each candidate has a unique profile linked to their user.
application table
The application table manages applications to job openings. Each application links a candidate to a specific job and includes their status within the process (e.g., applied, in interview, rejected, or with an offer). It can also contain a cover letter.
skill table
Since skills are very important, we have a skill table that lists all available competencies, such as Python or Effective Communication.
Bridge tables: candidate_skill and job_skill
Finally, we have two bridge tables:
candidate_skill, which links candidates to the skills they possess, even indicating their proficiency level.
job_skill, which links job openings to the skills they require, indicating whether they are required or desired.
These two tables allow for matching between what companies are asking for and what candidates are offering.
In conclusion
Overall, this model ensures that information is well-organized, avoids duplication, and facilitates searches. Thanks to these relationships, the system can connect candidates with the most suitable offers based on their profiles and skills.



![Image (2)](https://github.com/user-attachments/assets/f2799dd3-cd6d-4b68-8903-a364cad41387)

---

## 2. Mockups
## 2. Mockups  

The following wireframes represent the main views of **TalentMatch**, aligned with the requirements addressed in Sprint 2.  
Each screen answers the questions:  
- **What?** The main content groups.  
- **Where?** The structure and organization of information.  
- **How?** The basic interaction of the user with the interface.  

---

### 2.1 Login / Registration  

**What:**  
- Form with email, password, and role (Recruiter / Candidate).  
- Login button and link to registration.  

**Where:**  
- Centered form fields with the action button below.  

**How:**  
- The user enters credentials, Django validates them, and redirects to the dashboard.  
- If the user does not have an account, they can navigate to the registration form.  

---

### 2.2 Job Listings (Candidate View)  

**What:**  
- List of available jobs (from the `Job` model).  
- Each card shows title, description, salary, and location.  

**Where:**  
- Job postings displayed in a grid or list.  
- "Apply" button on each card.  

**How:**  
- Candidate clicks on "Apply" → redirected to the application form.  

---

### 2.3 Candidate Application  

**What:**  
- Form for uploading a CV (PDF/DOCX).  
- Fields for personal information and job preferences.  

**Where:**  
- Top section: personal information.  
- Bottom section: CV upload button.  

**How:**  
- Candidate uploads their CV, which is stored in the configured Django folder.  
- Application is saved in the `Application` table.  

---

### 2.4 Recruiter Dashboard  

**What:**  
- List of candidates who applied to their jobs.  
- Information includes name, experience, and AI score (future).  
- Filters by score and date of application.  

**Where:**  
- Left sidebar: navigation (Dashboard, Jobs, Reports).  
- Central panel: candidate list in a table format.  

**How:**  
- Recruiter can update application status (shortlist, interview, rejected).  

---

### 2.5 Job Posting (Recruiter)  

**What:**  
- Job creation form (`JobCreateView`).  
- Fields: title, description, salary, location, deadline.  

**Where:**  
- Form fields displayed vertically.  
- "Publish" button at the bottom.  

**How:**  
- When submitted, Django saves the job in the `Job` table.  
- Job is then displayed in the Candidate job listing page.  

---


---

## 3. Repository

[TalentMatch Repository](https://github.com/Sramirezr/TalentMatch.git)  
---

## 4. Video
- Length: 4–5 minutes.  
- Structure:  
  1. **Pitch (1 min)** – team members, project name, problem, solution, roadmap.  
       - [Elevator Pitch](./Elevator-Pitch) 
  2. **Requirements (2 min)** – explain Sprint 2 functionalities implemented.  
  3. **Evidence (2 min)** – live demo of system features.  



---

## 5. Project Management

### Weekly Meetings

- [Weekly](./Weekly)
---


### Sprint Retrospective  

- **Continue:**  
  - Effective communication between team members.  
  - Clear and descriptive commits.  
  - Collaborative development in GitHub.  

- **Start:**  
 
  - Conducting code reviews before merging branches.  

- **Stop:**  
  - Advancing on tasks without documenting progress in the Wiki.  
  - Overloading one team member with multiple responsibilities.  


---
