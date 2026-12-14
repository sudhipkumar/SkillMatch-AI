# SkillMatch-AI

A centralized, role-based college placement management platform built on the **MERN stack** to streamline campus hiring workflows across students, Training & Placement Officers (TPOs), institution management, and system administrators.

<!-- Add badges & links before publishing -->
<!-- [![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](YOUR_LIVE_DEMO_URL) -->
<!-- [![Presentation](https://img.shields.io/badge/slides-PPTX-blue)](YOUR_PPT_LINK) -->

## Overview

College placement operations often suffer from fragmented communication, manual eligibility checks, and rigid third-party tools or legacy ERPs. **SkillMatch-AI** provides a unified digital workspace where students discover opportunities and track applications while placement teams and leadership manage postings, approvals, and reporting.

### Why SkillMatch-AI vs. Traditional Alternatives

- **Compared to third-party SaaS platforms (e.g., Superset):** Offers greater customization, functional ownership, and control over data without recurring licensing lock-in.
- **Compared to legacy custom ERPs:** Delivers a modern, responsive UI/UX and modular MERN architecture that is easier to maintain, scale, and iterate on.

---

## Key Features & Role-Based Workflows

The platform supports distinct workflows and dashboards tailored to each user role:

- **Students:**
  - Register and authenticate into the placement portal[cite: 1].
  - Browse job listings, apply to roles, and check eligibility before submission[cite: 1].
  - Track application status and receive placement updates in a personal dashboard[cite: 1].
- **TPO / Placement Cell:**
  - Review and approve or reject student registration requests[cite: 1].
  - Manage registered companies (such as company details, locations, difficulty levels, and job counts)[cite: 1].
  - Publish job openings with eligibility criteria, review applicants, shortlist candidates, and coordinate interviews[cite: 1].
- **Management:**
  - Monitor live placement updates, official notices, placement reports, and departmental statistics[cite: 1].
  - Export placement data for institutional review[cite: 1].
- **Super Admin:**
  - Manage user accounts, configure global system settings, and audit system logs[cite: 1].

---

## Tech Stack

| Layer            | Technologies                                                                           | Responsibilities                                                                                    |
| :--------------- | :------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Frontend**     | [React 18](https://reactjs.org/), [Tailwind CSS](https://tailwindcss.com/docs)         | Responsive UI, role-based dashboards, client-side validation, and interactive workflows[cite: 1]    |
| **Backend**      | [Node.js](https://nodejs.org/), [Express.js](https://expressjs.com/), RESTful APIs     | Modular API routing, CRUD operations, middleware, file uploads, and business logic[cite: 1]         |
| **Database**     | [MongoDB](https://www.mongodb.com/docs), Mongoose ODM                                  | Flexible NoSQL document schemas for users, companies, job posts, resumes, and applications[cite: 1] |
| **Auth & Media** | [JWT](https://jwt.io/introduction), [Cloudinary](https://cloudinary.com/documentation) | Stateless token-based authentication, protected routes, and cloud image/file storage[cite: 1]       |

---

## System Architecture & Flows

- **Data Flow:** Models interactions between **SkillMatch-AI** and **Students**, **TPO Admins**, **Management**, and **Super Admins**—covering job updates, applications, notifications, analytics/reports, logs, and system administration[cite: 1].
- **End-to-End Application Lifecycle:** Students log in, select a job, and trigger an eligibility check (`Eligible` vs. `Not Eligible`) before submitting an application and notifying the TPO, followed by job publishing, shortlisting, interview scheduling, reporting, and system governance[cite: 1].

---

## Engineering Highlights & Challenges Solved

- **Role-Based Access Control (RBAC) & Route Security:** Designed distinct permissions and JWT-protected API routes so students, TPOs, management, and admins only access authorized views and actions[cite: 1].
- **Data Integrity & Validation:** Combined client-side and server-side input validation (including strong password rules and eligibility checks) to keep placement records accurate[cite: 1].
- **Scalability & Modularity:** Structured RESTful endpoints, Mongoose models, and reusable React components to support growing user loads and future feature expansion[cite: 1].

---

## Project Screenshots

> _Tip: Replace or link your UI captures here (Landing Page, Student Registration/Login, Management Dashboard, Companies Directory, and Student Approval Requests) so recruiters can see your UI polish immediately._[cite: 1]

- `Landing & Portal Entry` — `[Add screenshot path]`[cite: 1]
- `Student Registration & Login` — `[Add screenshot path]`[cite: 1]
- `Management & TPO Dashboards` — `[Add screenshot path]`[cite: 1]

---

## Getting Started (Local Setup)

> _Update folder names, scripts, and `.env` keys below to match your exact repository structure._

1. **Clone the repository**
   ```bash
   git clone <YOUR_REPO_URL>
   cd SkillMatch-AI
   ```
