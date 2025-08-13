# Deliverable 1: Project Definition and Software Requirements Specification

---

## 1. Introduction — Project Definition: TalentMatch

### 1.1 Product Perspective

TalentMatch is a standalone system within the recruitment process but can also be integrated with external systems such as job boards, enterprise platforms (ERP/CRM), and human resource management systems (HRM). Its main objective is to optimize recruitment using artificial intelligence to reduce bias in candidate selection.

The system includes the following interfaces:

- **a) System interfaces:** REST APIs that allow integration with external platforms.  
- **b) User interfaces:** An intuitive web application with customized dashboards for recruiters and candidates.  
- **c) Hardware interfaces:** Accessible from standard devices (PC, tablets, smartphones); no special hardware required.  
- **d) Software interfaces:** Interaction with SQL databases, authentication systems (OAuth, JWT), and AI engines.  
- **e) Communications interfaces:** Encrypted HTTPS communication, email notifications, and real-time messaging.  
- **f) Memory:** Cloud storage required for user history, CVs, and AI results.  
- **g) Operations:** 24/7 availability from any web browser with internet connection.  
- **h) Site adaptation requirements:** Admin can customize logo, company name, and language.

### 1.2 Product Functions

TalentMatch will offer the following core functionalities:

- User registration and authentication (Recruiters and Candidates)  
- Job posting and management by companies  
- CV upload and automatic analysis by candidates  
- Smart evaluation of profiles using AI algorithms  
- Bias-free filtering based on experience, education, and job-fit  
- Dashboard to view statistics and track recruitment processes

### 1.3 User Characteristics

TalentMatch users are divided into two main profiles:

- **Recruiters:** HR professionals, admins, or managers with basic technical knowledge to use a web-based system.  
- **Candidates:** Individuals with various education levels and job experience. They are expected to have basic digital skills to upload documents and use a simple interface.  

The platform prioritizes accessibility and usability, with clear visual elements and intuitive navigation.

### 1.4 Limitations

- **a) Regulatory policies:** The system must comply with data protection laws (e.g., GDPR, Habeas Data).  
- **b) Hardware limitations:** Not recommended for outdated mobile devices or browsers.  
- **c) Interfaces with other applications:** Initial version does not include automatic integration with external platforms (but it is scalable).  
- **d) Parallel operation:** No expected direct integration with parallel tools.  
- **e) Audit functions:** Activity logs will be stored (login, edits, profile analysis).  
- **f) Control functions:** Role-based access control.  
- **g) Signal handshake protocols:** Not applicable.  
- **h) Quality requirements:** The system should demonstrate stable performance during testing, with response times below 2 seconds and no critical errors under normal academic use.  
- **i) Application criticality:** Not a mission-critical system, but failures may affect recruitment processes.  
- **j) Safety and security considerations:** Data encryption, access control, protection against injections and common attacks.  
- **k) Physical/mental considerations:** Accessible design for users with mild visual or cognitive impairments (large fonts, clear buttons, etc.).

---

## 2. References

This section provides supporting information for understanding the requirements of TalentMatch, including example inputs/outputs, problem context, and expected packaging and delivery details.

### 2.1 Input/Output Formats

- **Input (Candidate):** A form to enter personal information (name, email, phone), upload a CV file (PDF or DOCX), and select job preferences such as industry or location.  
- **Output (Recruiter):** A list of candidates ranked by an AI-based matching score, with summarized CV details and alerts about possible bias detected by the system.  
- **Output (Candidate):** Application confirmation messages, automated feedback on job fit, and updates about the status of the recruitment process.

### 2.2 Supporting or Background Information

- TalentMatch is designed to optimize recruitment by using artificial intelligence to analyze candidate profiles in a fair and efficient way.  
- The system aims to reduce unconscious bias during hiring, supported by AI algorithms.

### 2.3 Description of the Problems to Be Solved

- Time-consuming CV review processes with inconsistent criteria.  
- Lack of clear feedback for candidates after applying.  
- Difficulty managing applications and tracking progress across multiple open jobs.

### 2.4 Special Packaging Instructions

- The system is expected to be built using Python and the Django framework.  
- SQLite will be used during early stages for easier testing. The system may later be adapted for MySQL if needed.  
- The platform will integrate the OpenAI API to enable smart CV analysis, profile matching, and automated feedback. The exact ChatGPT model is under discussion.  
- Only demo or test data will be used—no real user data will be included in the academic version.  
- We are going to use HTML, CSS, and Bootstrap for the frontend.  

Here are the framework links:

- Django: https://www.djangoproject.com/  
- HTML: https://developer.mozilla.org/en-US/docs/Web/HTML  
- CSS: https://developer.mozilla.org/en-US/docs/Web/CSS  
- Bootstrap: https://getbootstrap.com/  

---

## 3.1 Functional Requirements (FR)

| ID  | Short Description | Main Actor | Priority |
|-----|-------------------|------------|----------|
| **FR-1** | User account registration for Recruiters and Candidates | Both | High |
| **FR-2** | Job creation and posting with detailed fields (title, description, salary, location) | Recruiter | High |
| **FR-3** | Advanced search and filtering of job postings by keywords, location, category, and salary range | Candidate | High |
| **FR-4** | Apply to a job and upload CV in PDF/DOCX | Candidate | High |
| **FR-5** | Automatic CV parsing and *match score* calculation using AI algorithms | System | High |
| **FR-6** | Recruiter dashboard displaying ranked list of candidates with key metrics | Recruiter | High |
| **FR-7** | Real-time notifications (email / in-app) to candidates about application status updates | Both | Medium |
| **FR-8** | Application status management (shortlist, interview, rejected, hired) | Recruiter | Medium |
| **FR-9** | Candidate tracking of all submitted applications with status history | Candidate | Medium |
| **FR-10** | Role and permissions management (Admin) | Admin | Medium |
| **FR-11** | Export recruitment reports in CSV/PDF format including statistics and KPIs | Recruiter | Medium |
| **FR-12** | AI-based bias detection in candidate evaluation results | System | Medium |
| **FR-13** | Multi-language support for the web application (English/Spanish) | System | Low |
| **FR-14** | Secure password recovery and account reset via email verification | Both | Low |
| **FR-15** | CV storage and retrieval from cloud database | System | Medium |
| **FR-16** | Recruiter ability to bookmark or flag candidates for future consideration | Recruiter | Medium |
| **FR-17** | Candidate ability to update personal profile and replace CV | Candidate | Medium |
| **FR-18** | Job expiration and automatic removal after deadline | System | Low |
| **FR-19** | Pagination and infinite scrolling for job listings | Candidate | Low |
| **FR-20** | Downloadable job description in PDF format | Candidate | Low |

---

## 4. View–Controller Description

### 4.1 Overview  
TalentMatch follows the **Model–View–Controller (MVC)** pattern.  
- **Model** → Manages CVs, job postings, and metrics.  
- **View** → HTML pages (Django templates) that display forms and tables.  
- **Controller** → Django views that receive requests, validate data, and return responses.

### 4.2 Principal Views  
| View | URL | Purpose | Actors |  
|------|-----|---------|--------|  
| HomeView | `/` | Homepage, navigation | Any user |  
| JobListView | `/jobs/` | List of job postings | Candidate |  
| JobDetailView | `/jobs/<id>/` | Job posting details | Candidate |  
| CandidateCreateView | `/candidates/new/` | Candidate registration | Candidate |  
| RecruiterDashboardView | `/dashboard/` | KPIs and AI filters | Recruiter |

### 4.3 Navigation Flow  
1. The visitor enters **Home** → top menu.  
2. Selects **Jobs** → `JobListView` shows filterable job cards.  
3. Clicks on a job posting → `JobDetailView`.  
4. If they decide to apply, they are redirected to the **CandidateCreateView** form.  
5. The recruiter checks the **Dashboard**; controllers query the model and return JSON with statistics.

### 4.4 Controller–Model Interactions

```mermaid
sequenceDiagram
    participant View
    participant Controller
    participant Model
    View->>Controller: HTTP request
    Controller->>Model: Query/update data
    Model-->>Controller: Serialized data
    Controller-->>View: Render template

```


### 4.5 Rationale
This MVC architecture separates responsibilities:
* **Model** contains business logic and data.
* **Views** display forms/tables without complex logic.
* **Controllers** validate requests and orchestrate responses.

*This allows adding new views or adjusting logic without affecting other layers and facilitates unit testing.*

### 4.6 Video
[Project Demonstration Video](https://drive.google.com/file/d/1GaYtQB3eanSvLV5oj7P2kmOOGBhSgCpO/view?usp=drivesdk)

## Elevator Pitch – TalentMatch

**¿Y si pudieras encontrar al candidato perfecto en días, no en semanas?**

Hoy, el **80 % de las empresas** admite haber contratado a la persona equivocada en el último año, con pérdidas de hasta **200 % del salario anual** por cada error. Cubrir una vacante crítica tarda en promedio **44 días**, y revisar los **250 currículums** que recibe cada oferta es lento e ineficiente.

**TalentMatch** resuelve este problema con una plataforma impulsada por **inteligencia artificial** que analiza y filtra hojas de vida en minutos, detecta inconsistencias y prioriza a los candidatos mejor alineados con el perfil, la cultura y los objetivos del negocio.

TalentMatch no solo ahorra tiempo y dinero: convierte cada contratación en una inversión segura.


