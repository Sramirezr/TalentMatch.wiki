#  Deliverable 4 – Final Product and Evaluation  
**Project:** TalentMatch  
**Course:** ST0251 – Software Architecture  
**University:** EAFIT  
**Team Members:** Samuel Molina | Juan Pablo Padilla | Santiago Ramírez  

---

##  1. Architecture and Design

This section summarizes the final architecture and design of the TalentMatch MVP, including deployment, components, and data models.

---

### **1.1 Deployment Diagram**
**Description:**  
The final deployment diagram represents the environment in which TalentMatch operates.  
The system runs locally using Django’s internal development server (`runserver`), SQLite as the database, and local static templates for rendering.  
It may later be deployed in a cloud environment with Docker and Gunicorn for production scalability.

**Diagram (Final Version):**  
*(Insert final deployment diagram image here — e.g., `deployment_v4.png`)*  

---

### **1.2 Component Diagram**
**Description:**  
The final component diagram defines the main modules of the system and their interactions.  
It shows dependencies between the backend (Django apps), database, and user interface components.  

**Diagram (Final Version):**  
*(Insert final component diagram image here — e.g., `component_v4.png`)*  

---

### **1.3 Data Model**
**Description:**  
This relational data model (RDS) illustrates the structure and relationships of the database entities implemented in Django ORM.  

**Diagram (Final Version):**  
*(Insert final relational data model image here — e.g., `rds_v4.png`)*  

---

### **1.4 Mockups / Final UI Screens**
**Description:**  
Below are the final mockups and screenshots of the implemented interface, showing both recruiter and candidate views.  

**Images:**  
*(Insert screenshots or mockups here — e.g., recruiter dashboard, candidate profile, login screen)*  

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
| FR-8 | System analyzes CVs using AI-powered match | System | High | 🧠 Mock implemented |  
| FR-9 | Advanced job filtering by keywords, location, and salary | Candidate | Medium | ⚙️ Partial |  
| FR-10 | Recruiter manages application status | Recruiter | Medium | ✅ Implemented |  
| FR-11 | Candidate tracks submitted applications | Candidate | Medium | ✅ Implemented |  
| FR-12 | Real-time notifications for status updates | Both | Medium | ❌ Pending |  
| FR-13 | Export recruitment reports (CSV/PDF) | Recruiter | Medium | ✅ Implemented |  
| FR-14 | CV storage and retrieval from cloud | System | Medium | ⚙️ Partial |  
| FR-15 | Recruiter bookmarks or flags candidates | Recruiter | Medium | ❌ Not implemented |  
| FR-16 | Candidate updates personal profile and CV | Candidate | Medium | ✅ Implemented |  
| FR-17 | Job expiration after deadline | System | Low | ⚙️ Partial |  
| FR-18 | Pagination for job listings | Candidate | Low | ⚙️ Partial |  
| FR-19 | Candidates download job description in PDF | Candidate | Low | ✅ Implemented |  
| FR-20 | Admin role and permissions management | Admin | Low | ❌ Not implemented |  

---

##  3. Usability Evaluation

**Objective:**  
To evaluate how effectively and intuitively users (recruiters and candidates) can interact with TalentMatch.  

**Test Type:**  
Cognitive walkthrough and observation during interaction with the MVP.

**Participants:**  
*(Insert number or description of test users, e.g., “3 volunteer users (1 recruiter, 2 candidates)”)*
  
**Evaluation Criteria:**  
| Metric | Description | Result |
|--------|--------------|---------|
| Learnability | Ease of understanding system functions | *(Add observation here)* |
| Efficiency | Time required to complete a task | *(Add note or N/A if not tested)* |
| Errors | Number and type of user mistakes | *(Add summary)* |
| Satisfaction | Overall user perception | *(Add simulated feedback summary)* |

**Summary of Findings:**  
*(Insert 3–5 short points summarizing user observations or simulated results)*

---

##  4. Video

Agrega el enlace al video, asegurando acceso (YouTube, Vimeo).  

• All members must appear at some point in the video.  
• Length of the video: 00:04:00 to 00:05:00 minutes.  

**Video structure:**  
1. Pitch, presented by ONE of the members (1 minute)  
   - Team members  
   - Project name  
   - Problem  
   - Solution  
   - Current status and future goals  
2. Brief explanation (without reading) of the requirements addressed in this delivery (1 minute).  
3. Evidence of compliance with planned requirements for this iteration (2 minutes).  
4. Product Owner and/or potential user feedback (1 minute).  

---

##  5. Project Management

### **5.1. Backlog**

[Include updated requirements with acceptance criteria, status, tasks, and responsible member.]

*(Insert updated backlog link or image here)*  

---

### **5.2. Weekly Meetings**

[Document weekly meetings and answers to:  
- What did you do last week?  
- What will you do next week?  
- Were there any blockers?  
Include meetings with Product Owner and follow-up actions.]  

*(Insert summary or link to meeting logs)*  

---

### **5.3. Retrospective**

[After the Sprint Review, answer:  
- What should we continue doing (good practices)?  
- What should we start doing (process improvements)?  
- What should we stop doing (bottlenecks or problems)?]  

*(Insert retrospective notes here)*  

---

## 🧠 6. Sprint Review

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

## ✅ 7. Final Product Summary

TalentMatch has reached a **fully functional MVP phase**, with all core features completed:  
- User registration and authentication  
- Job creation and application workflow  
- Recruiter and candidate dashboards  
- CV upload and basic AI scoring  
- Exportable reports and polished UI  

**Pending Features:**  
- Real-time notifications  
- Admin role management  
- Cloud storage integration  

---

✅ **This Markdown is ready to paste directly into your GitHub Wiki.**  
Add your diagrams, screenshots, backlog link, and final video link where marked.
