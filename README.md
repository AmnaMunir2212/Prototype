# AI-Based Recruitment System

A web-based recruitment platform that uses AI to support resume parsing, job matching, skill gap analysis, and candidate ranking — helping job seekers find better-fit opportunities and helping employers screen applicants more efficiently and consistently.

This repository contains the **prototype** for the system. Full requirements, use cases, and non-functional requirements are documented in the Software Requirements Specification.

🔗 **Interactive Prototype (Figma):** [View Prototype](https://www.figma.com/proto/R4zHr8iTeaoj2co7qkVqRp/Untitled?node-id=4-3&t=3QuL9mLbxxMqMFtk-1&starting-point-node-id=4%3A6)

---

## 📖 Overview

Job seekers often struggle to find suitable roles and get little feedback on how well their skills match a position, while employers are stuck manually screening large volumes of applications — a process that's slow and inconsistent. The AI-Based Recruitment System addresses both sides of the problem with an easy-to-use platform that applies AI to resume evaluation, job matching, and candidate screening — always keeping the final hiring decision under human control.

---

## 👥 User Roles

### Job Seeker
- Register and log in
- Search and filter job postings
- Upload a resume for AI-based parsing and storage
- Apply for jobs
- Track application status
- Receive notifications on application updates
- Get AI-assisted job recommendations and skill gap insights

### Employer / HR User
- Create, update, and manage job postings
- Review applications and submitted resumes
- View AI-generated candidate screening and ranking results
- Access applicant data only for their own postings

### System Administrator
- Manage user accounts
- Approve or remove job postings
- Monitor overall system activity
- Generate system usage and recruitment reports

---

## ✨ Core Functions

| Area | Capabilities |
|---|---|
| **User Management** | Registration, secure login, role-based access control, profile management |
| **Job Management** | Job posting creation/moderation, search & filtering, application tracking |
| **Resume Handling** | Resume upload, AI-based parsing, structured data storage |
| **AI-Based Features** | Job-candidate matching, skill gap analysis, candidate ranking |
| **Notifications** | Application status updates, system-generated recommendations |
| **Administrative Oversight** | System monitoring, job approval, reporting |

---
## 📋 Key Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Register and authenticate users |
| FR-02 | Allow users to search jobs with filters |
| FR-03 | Upload and store resumes |
| FR-04 | Allow users to apply for jobs |
| FR-05 | Track application status |
| FR-06 | Send notifications |
| FR-07 | Create job postings |
| FR-08 | Manage job listings |
| FR-09 | Screen resumes |
| FR-10 | Perform AI-based resume parsing |
| FR-11 | Perform AI job matching |
| FR-12 | Perform skill gap analysis |
| FR-13 | Perform AI candidate ranking |
| FR-14 | Manage users |
| FR-15 | Approve or remove jobs |
| FR-16 | Generate reports |

---

## 🔒 Non-Functional Requirements

- **Performance** — timely responses for search, applications, and profile access; AI operations complete within a reasonable time; supports concurrent users
- **Security & Privacy** — mandatory authentication, role-based access control, protection of sensitive data (resumes, personal details)
- **Availability** — 24/7 access with graceful recovery from interruptions
- **Scalability** — supports growth in users, postings, and applications without major structural changes
- **Usability** — simple, consistent interface usable without formal training
- **AI Fairness** — rankings and recommendations use defined, transparent criteria and minimize bias; AI supports, but never replaces, human decision-making

---

## 📏 Business Rules

- Only registered and authenticated users can access system features
- Job postings are visible to Job Seekers only after Admin approval
- Employers can only access applications submitted to their own postings
- A Job Seeker cannot apply to the same job posting more than once
- Administrative decisions take precedence over automated recommendations

---

## 📄 Documentation

The complete **Software Requirements Specification (v1.2)** — following the IEEE SRS template — covers the full product scope, external interface requirements, detailed use cases, system features, non-functional requirements, and a requirements traceability matrix.

---

## 👩‍💻 Author

- Amna Munir 

---

## 📬 Contact

- **Email:** [work22122005@gmail.com](mailto:work22122005@gmail.com)
- **LinkedIn:** [linkedin.com/in/amna-munir](https://www.linkedin.com/in/amna-munir-364195422/)
- **GitHub:** [github.com/AmnaMunir2212](https://github.com/AmnaMunir2212)
