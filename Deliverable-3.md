 
# Deliverable 3 – MVP  

##  1. Architecture & Data

### **1.1 Deployment Diagram**
**Description:**  
TalentMatch runs in a local development environment using Python and Django.  
The system executes through Django’s internal development server (`runserver`) and serves static files directly from the `templates/` folder.  
The database used is SQLite3, which stores user, job, and application data.  
The source code is managed in GitHub, where each member contributes through commits and branches.

**Diagram:**  
 
<img width="922" height="768" alt="image" src="https://github.com/user-attachments/assets/293ff6c6-c733-4de8-b47f-4a2240034cd6" />


**Technologies:**
| Component | Technology | Version | Purpose |
|------------|-------------|----------|----------|
| OS | Windows  | — | Local development |
| Framework | Django | 5.x | Web backend |
| Language | Python | 3.x | Main programming language |
| Database | SQLite3 | — | Local data storage |
| Repository | GitHub | — | Version control |
| Templates | HTML/CSS | — | Frontend rendering |

---

### **1.2 Component Diagram**
**Description:**  
This diagram shows the software architecture, components, and dependencies of the TalentMatch platform.  
It includes modules for user management, job management, and candidate applications, as well as services for reporting and AI-based analysis.

**Diagram (v2):**  
<img width="914" height="719" alt="image" src="https://github.com/user-attachments/assets/7d964965-d633-4b99-8201-49df39977bba" />


**Changes from previous version:**  
- Improved readability and spacing between modules.  
- Added dependencies and clear direction of data flow.  
- Clarified interactions between backend, frontend, and database.  
- Defined external API points and internal service interfaces.  

---

### **1.3 Data Model**
**Description:**  
The Relational Data Schema (RDS) illustrates the database structure for TalentMatch.  
It defines relationships between recruiters, candidates, and job postings.

**Diagram (v2):**  
<img width="922" height="633" alt="image" src="https://github.com/user-attachments/assets/d9de28d3-1db6-47d4-aa02-3d6545e4ef93" /> 

**Main Entities:**  
- **User:** Stores authentication and personal info.  
- **Company:** Contains employer details.  
- **Job:** Manages job listings created by recruiters.  
- **Application:** Stores candidate submissions and statuses.  
- **CandidateProfile:** Connects users to uploaded CVs and skills.  
- **Skill:** Stores user abilities for AI evaluation.  

**Changes from previous version:**  
- Added model domains (Recruiter/Candidate).  
- Updated relations between `User`, `Job`, and `Application`.  
- Included new fields for AI analysis feedback.  

---

##  2. Corporate Image

**Brand Identity Elements:**  
- **Logo:**
<img width="350" alt="Logo TalentMatch" src="https://github.com/user-attachments/assets/303f93e9-6a28-4b17-9d5e-ae940b94f1c6" />


- **Color Palette:**  
  - Blue `#0077B6` 
  - Mint Green `#00B4D8` 
  - Light Gray `#E0E0E0` 

**Main UI Screens:**  
*(Insert screenshots showing the logo and color palette integrated in recruiter and candidate dashboards)*  

---

##  3. Repository

**GitHub Repository:**  
 (https://github.com/Sramirezr/TalentMatch.git) 



##  4. Video

https://drive.google.com/drive/folders/1zBatbuiPiJr2Vu3pSbyRtumYbx8Y-CHS