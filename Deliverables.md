# Deliverable 1: Project Definition and Software Requirements Specification

---

## 1. Introduction — Project Definition: TalentMatch

### 1.1 Product Perspective

TalentMatch is a standalone system within the recruitment process, but it can also be integrated with external systems such as job boards, enterprise platforms (ERP/CRM), and human resource management systems (HRM). Its main objective is to optimize recruitment using artificial intelligence to reduce bias in candidate selection.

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

- User registration and authentication (recruiters and candidates)  
- Job posting and management by companies  
- CV upload and automatic analysis by candidates  
- Smart evaluation of profiles using AI algorithms  
- Bias-free filtering based on experience, education, and job-fit  
- Dashboard to view statistics and track recruitment processes

### 1.3 User Characteristics

TalentMatch users are divided into two main profiles:

- **Recruiters:** HR professionals, admins, or managers with basic technical knowledge to use a web-based system  
- **Candidates:** Individuals with various education levels and job experience. They are expected to have basic digital skills to upload documents and use a simple interface  

The platform prioritizes accessibility and usability, with clear visual elements and intuitive navigation.

### 1.4 Limitations

- **a) Regulatory policies:** The system must comply with data protection laws (e.g., GDPR, Habeas Data)  
- **b) Hardware limitations:** Not recommended for outdated mobile devices or browsers  
- **c) Interfaces with other applications:** Initial version does not include automatic integration with external platforms (but it is scalable)  
- **d) Parallel operation:** No expected direct integration with parallel tools  
- **e) Audit functions:** Activity logs will be stored (login, edits, profile analysis)  
- **f) Control functions:** Secure login and role-based access control  
- **g) Signal handshake protocols:** Not applicable  
- **h) Quality requirements:** The system should demonstrate stable performance during testing, with response times below 2 seconds and no critical errors under normal academic use  
- **i) Application criticality:** Not a mission-critical system, but failures may affect recruitment processes  
- **j) Safety and security considerations:** Data encryption, access control, protection against injections and common attacks  
- **k) Physical/mental considerations:** Accessible design for users with mild visual or cognitive impairments (large fonts, clear buttons, etc.)

## 2. References

This section provides supporting information for understanding the requirements of TalentMatch, including example inputs/outputs, problem context, and expected packaging and delivery details.

### 2.1 Input/output formats

- Input (Candidate): A form to enter personal information (name, email, phone), upload a CV file (PDF or DOCX), and select job preferences such as     industry or location

- Output (Recruiter): A list of candidates ranked by an AI-based matching score, with summarized CV details and alerts about possible bias detected by the system

- Output (Candidate): Application confirmation messages, automated feedback on job fit, and updates about the status of the recruitment process

### 2.2 Supporting or background information

- TalentMatch is designed to optimize recruitment by using artificial intelligence to analyze candidate profiles in a fair, efficient way

- The system will aim to reduce unconscious bias during hiring, supported by AI algorithms

### 2.3 Description of the problems to be solved

- Time-consuming CV review processes with inconsistent criteria

- Lack of clear feedback for candidates after applying

- Difficulty managing applications and tracking progress across multiple open jobs

### 2.4 Special packaging instructions

- The system is expected to be built using Python and the Django framework

- SQLite will be used during early stages for easier testing. The system may later be adapted for MySQL if needed

- The platform will integrate the OpenAI API to enable smart CV analysis, profile matching, and automated feedback, the exact model of ChatGPT is on discusion

- Only demo or test data will be used—no real user data will be included in the academic version

-We going  to use HTML, CSS and Boostrap for the fronted

Here the links of the frameworks:

- Django: https://www.djangoproject.com/

- HTML: https://developer.mozilla.org/en-US/docs/Web/HTML

- CSS: https://developer.mozilla.org/en-US/docs/Web/CSS

- Boostrap: https://getbootstrap.com/

### 3.1 Functional Requirements (RF)

A continuación se listan los doce requerimientos funcionales priorizados para la primera iteración del proyecto *TalentMatch*.

| ID  | Descripción resumida | Actor principal | Prioridad |
|-----|----------------------|-----------------|-----------|
| **RF‑1** | Registro de cuentas (Recruiter y Candidate) | Ambos | Alta |
| **RF‑2** | Inicio de sesión seguro con validación de credenciales | Ambos | Alta |
| **RF‑3** | Creación y publicación de ofertas de trabajo | Recruiter | Alta |
| **RF‑4** | Búsqueda y filtrado de ofertas por palabras clave, ubicación y tipo | Candidate | Alta |
| **RF‑5** | Aplicar a una oferta y subir CV en PDF/DOCX | Candidate | Alta |
| **RF‑6** | Análisis automático del CV y cálculo de *match score* mediante IA | Sistema | Media |
| **RF‑7** | Panel de control del reclutador con lista rankeada de candidatos y métricas | Recruiter | Media |
| **RF‑8** | Notificaciones (e‑mail / in‑app) a candidatos sobre estado de su aplicación | Ambos | Media |
| **RF‑9** | Cambio de estado de la aplicación (shortlist, entrevista, descartado, etc.) | Recruiter | Media |
| **RF‑10** | Seguimiento por el candidato del estado de sus aplicaciones | Candidate | Media |
| **RF‑11** | Gestión de roles y permisos (Admin) | Admin | Baja |
| **RF‑12** | Exportación de reportes (CSV/PDF) con métricas de reclutamiento | Recruiter | Baja |



## 4. View‑Controller Description

### 4.1 Overview  
TalentMatch sigue el patrón **Modelo‑Vista‑Controlador (MVC)**.  
- **Model** → gestiona CVs, ofertas y métricas.  
- **View** → páginas HTML (Django templates) que muestran formularios y tablas.  
- **Controller** → vistas Django que reciben peticiones, validan datos y devuelven respuestas.

### 4.2 Principal Views  
| Vista | URL | Propósito | Actores |  
|-------|-----|-----------|---------|  
| HomeView | `/` | Página de inicio, navegación | Cualquier usuario |  
| JobListView | `/jobs/` | Lista de ofertas | Candidato |  
| JobDetailView | `/jobs/<id>/` | Detalle de oferta | Candidato |  
| CandidateCreateView | `/candidates/new/` | Registro de candidato | Candidato |  
| RecruiterDashboardView | `/dashboard/` | KPIs y filtros IA | Reclutador |

### 4.3 Navigation Flow  
1. El visitante entra en **Home** → menú superior.  
2. Selecciona **Jobs** → `JobListView` muestra tarjetas filtrables.  
3. Hace clic en una oferta → `JobDetailView`.  
4. Si decide aplicar, pasa al formulario **CandidateCreateView**.  
5. El reclutador inspecciona el **Dashboard**; los controladores consultan el modelo y devuelven JSON con estadísticas.

### 4.4 Controller–Model Interactions  
```mermaid
sequenceDiagram
    participant View
    participant Controller
    participant Model
    View->>Controller: Petición HTTP
    Controller->>Model: Consulta/actualiza datos
    Model-->>Controller: Datos serializados
Controller-->>View: Renderiza template
```
   


### 4.5 Rationale  
Esta arquitectura MVC separa responsabilidades:  
* **Modelo** contiene la lógica y los datos.  
* **Vistas** muestran formularios/tablas sin lógica compleja.  
* **Controladores** validan peticiones y orquestan la respuesta.  

*Esto permite añadir nuevas vistas o ajustar la lógica sin afectar otras capas y facilita las pruebas unitarias.*


### 4.6 video 
https://drive.google.com/file/d/1GaYtQB3eanSvLV5oj7P2kmOOGBhSgCpO/view?usp=drivesdk





