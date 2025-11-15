#  Deliverable 4 – Final Product and Evaluation  
**Project:** TalentMatch  
**Course:** Proyecto Integrador 1  
**University:** EAFIT  
**Team Members:** Samuel Molina | Juan Pablo Padilla | Santiago Ramírez  

---

##  1. Architecture and Design

This section summarizes the final architecture and design of the TalentMatch MVP, including deployment, components, and data models.

---

### **1.1 Deployment Diagram**
**Description:**  
TalentMatch runs in a local development environment using Python and Django.  
The system executes through Django’s internal development server (`runserver`) and serves static files directly from the `templates/` folder.  
The database used is SQLite3, which stores user, job, and application data.  
The source code is managed in GitHub, where each member contributes through commits and branches.

**Diagram (Final Version):**  
<img width="804" height="556" alt="image" src="https://github.com/user-attachments/assets/25ce4823-25a4-49e9-94db-125ad41080a9" />

---

### **1.2 Component Diagram**
**Description:**  
This diagram shows the software architecture, components, and dependencies of the TalentMatch platform.  
It includes modules for user management, job management, and candidate applications, as well as services for reporting and AI-based analysis.

**Diagram (v2):**  
<img width="914" height="719" alt="image" src="https://github.com/user-attachments/assets/7d964965-d633-4b99-8201-49df39977bba" />

---

### **1.3 Data Model**
**Description:**  
The Relational Data Schema (RDS) illustrates the database structure for TalentMatch.  
It defines relationships between recruiters, candidates, and job postings.

**Diagram (v2):**  
<img width="922" height="633" alt="image" src="https://github.com/user-attachments/assets/d9de28d3-1db6-47d4-aa02-3d6545e4ef93" /> 


---

### **1.4 Mockups / Final UI Screens**
**Description:**  
Below are the final mockups and screenshots of the implemented interface, showing both recruiter and candidate views.  

**Images:**  
<img width="1742" height="742" alt="image" src="https://github.com/user-attachments/assets/eb38995f-159c-4b68-9d15-0cf47e7216ed" />
<img width="1743" height="735" alt="image" src="https://github.com/user-attachments/assets/e8412d16-582f-41a0-92c7-2bf18bf321c6" />
<img width="1750" height="703" alt="image" src="https://github.com/user-attachments/assets/47a2af52-1c6e-482c-8f3e-227d1053d1ec" />
<img width="1750" height="784" alt="image" src="https://github.com/user-attachments/assets/4f91bd1c-c8fe-4687-9cce-d5dc1ca18e37" />

 

---

##  2. Functional Requirements Validation

This section summarizes the functional requirements defined at the beginning of the project and their final implementation status.

| ID | Short Description | Main Actor | Priority | Status |
|----|--------------------|-------------|-----------|----------|
| FR-1 | User registration and login for both recruiters and candidates | Both | High | ✅ Implemented | |
| FR-2 | User chooses between Recruiter and Candidate roles on main panel | Both | High | ✅ Implemented |  
| FR-3 | Display all job offers and their details | Both | High | ✅ Implemented |  
| FR-4 | Recruiter dashboard to manage and view actions | Recruiter | High | ✅ Implemented |  
| FR-5 | Job creation and posting by recruiter | Recruiter | High | ✅ Implemented |  
| FR-6 | Recruiter views history of vacancies and applications | Recruiter | Medium | ✅ Implemented |  
| FR-7 | Candidate uploads CV (PDF) | Candidate | High | ✅ Implemented |  
| FR-8 | System analyzes CVs using AI-powered match | System | High |  Mock implemented |  
| FR-9 | Advanced job filtering by keywords, location, and salary | Candidate | Medium |  Partial |  
| FR-10 | Recruiter manages application status | Recruiter | Medium | ✅ Implemented |  
| FR-11 | Candidate tracks submitted applications | Candidate | Medium | ✅ Implemented |  
| FR-12 | Real-time notifications for status updates | Both | Medium | ❌ Pending |  
| FR-13 | Export recruitment reports (CSV/PDF) | Recruiter | Medium | ✅ Implemented |  
| FR-14 | CV storage and retrieval from cloud | System | Medium |  Partial |  
| FR-15 | Recruiter bookmarks or flags candidates | Recruiter | Medium | ❌ Not implemented |  
| FR-16 | Candidate updates personal profile and CV | Candidate | Medium | ✅ Implemented |  
| FR-17 | Job expiration after deadline | System | Low |  Partial |  
| FR-18 | Pagination for job listings | Candidate | Low |  Partial |  
| FR-19 | Candidates download job description in PDF | Candidate | Low | ✅ Implemented |  
| FR-20 | Admin role and permissions management | Admin | Low | ✅ Implemented |  

---

##  3. Usability Evaluation


  
| Metric       | Description                                        | Result |
|--------------|----------------------------------------------------|--------|
| Learnability | Ease of understanding system functions             | Users quickly understood the basic navigation flow (home, login, job offers). The application process was intuitive, although one user suggested adding brief instructions when uploading a CV. |
| Efficiency   | Time required to complete a task                   | Participants completed key tasks (register, search for a job, apply) in under 3 minutes. Filling out the candidate profile took slightly longer due to the CV upload step, but it did not negatively impact the experience. |
| Errors       | Number and type of errors detected                 | Minor errors occurred: one user attempted to apply without logging in (proper error message displayed), and another initially missed the edit profile button. No critical failures were observed. |
| Satisfaction | Overall user perception                            | Overall perception was positive: users highlighted the clean interface, simplicity of the workflow, and fast response times. One user suggested improving the visibility of the main menu and emphasizing the dashboard section. |





---

##  5. Project Management

### **5.1. Backlog**

https://github.com/users/Sramirezr/projects/1/views/1

---

### **5.2. Weekly Meetings**

 [Weekly](./Weekly) 
---

### **5.3. Retrospective**

https://github.com/Sramirezr/TalentMatch.git

---

##  6. Sprint Review

**Structure:**  
1. Pitch presentation by one member.  
2. Functional demo showing:  
   - User registration and login  
   - Job creation and management  
   - Candidate CV upload and analysis  
   - Dashboard navigation  
3. Product Owner feedback and Q&A  

**Note:**  
Sprint Review will be conducted during class.  

---

##  7. Final Product Summary

TalentMatch has reached a **fully functional MVP phase**, with all core features completed:  
- User registration and authentication  
- Job creation and application workflow  
- Recruiter and candidate dashboards  
- CV upload and basic AI scoring  
- Exportable reports and polished UI  

**Pending Features:**  
- Real-time notifications    
- Cloud storage integration  

---

