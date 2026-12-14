# SkillMatch-AI

A centralized, role-based college placement management platform built on the **MERN stack** to streamline campus hiring workflows across students, Training & Placement Officers (TPOs), institution management, and system administrators.

<!-- [![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](YOUR_LIVE_DEMO_URL) -->

## Overview

College placement operations often suffer from fragmented communication, manual eligibility checks, and rigid third-party tools or legacy ERPs. **SkillMatch-AI** provides a unified digital workspace where students discover opportunities and track applications while placement teams and leadership manage postings, approvals, and reporting.

### Why SkillMatch-AI vs. Traditional Alternatives

- **Compared to third-party SaaS platforms (e.g., Superset):** Offers greater customization, functional ownership, and control over data without recurring licensing lock-in.
- **Compared to legacy custom ERPs:** Delivers a modern, responsive UI/UX and modular MERN architecture that is easier to maintain, scale, and iterate on.

---

## Key Features & Role-Based Workflows

The platform supports distinct workflows and dashboards tailored to each user role:

- **Students:**
  - Register and authenticate into the placement portal.
  - Browse job listings, apply to roles, and check eligibility before submission.
  - Track application status and receive placement updates in a personal dashboard.
- **TPO / Placement Cell:**
  - Review and approve or reject student registration requests.
  - Manage registered companies (such as company details, locations, difficulty levels, and job counts).
  - Publish job openings with eligibility criteria, review applicants, shortlist candidates, and coordinate interviews.
- **Management:**
  - Monitor live placement updates, official notices, placement reports, and departmental statistics.
  - Export placement data for institutional review.
- **Super Admin:**
  - Manage user accounts, configure global system settings, and audit system logs.

---

## Tech Stack

| Layer            | Technologies                                                                                              | Responsibilities                                                                           |
| :--------------- | :-------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **Frontend**     | [React 18](https://reactjs.org/), [Tailwind CSS](https://tailwindcss.com/docs), [Vite](https://vite.dev/) | Responsive UI, role-based dashboards, client-side validation, and interactive workflows    |
| **Backend**      | [Node.js](https://nodejs.org/), [Express.js](https://expressjs.com/), RESTful APIs                        | Modular API routing, CRUD operations, middleware, file uploads, and business logic         |
| **Database**     | [MongoDB](https://www.mongodb.com/docs), Mongoose ODM                                                     | Flexible NoSQL document schemas for users, companies, job posts, resumes, and applications |
| **Auth & Media** | [JWT](https://jwt.io/introduction), [Cloudinary](https://cloudinary.com/documentation)                    | Stateless token-based authentication, protected routes, and cloud image/file storage       |

---

## System Architecture & Flows

- **Data Flow:** Models interactions between **SkillMatch-AI** and **Students**, **TPO Admins**, **Management**, and **Super Admins**-covering job updates, applications, notifications, analytics/reports, logs, and system administration.
- **End-to-End Application Lifecycle:** Students log in, select a job, and trigger an eligibility check (`Eligible` vs. `Not Eligible`) before submitting an application and notifying the TPO, followed by job publishing, shortlisting, interview scheduling, reporting, and system governance.

---

## Engineering Highlights & Challenges Solved

- **Role-Based Access Control (RBAC) & Route Security:** Designed distinct permissions and JWT-protected API routes so students, TPOs, management, and admins only access authorized views and actions.
- **Data Integrity & Validation:** Combined client-side and server-side input validation (including strong password rules and eligibility checks) to keep placement records accurate.
- **Scalability & Modularity:** Structured RESTful endpoints, Mongoose models, and reusable React components to support growing user loads and future feature expansion.

---

## Project Structure

```text
SkillMatch-AI/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env
│   ├── index.js
│   ├── package.json
│   ├── server.js
│   └── vercel.json
├── frontend/
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── vercel.json
│   └── vite.config.js
└── README.md
```

Getting Started (Local Setup)
Clone the repository

Bash
git clone <YOUR_REPO_URL>
cd SkillMatch-AI
Set up and start the backend (backend/)

Bash
cd backend
npm install

# Create a .env file with your actual environment variables (e.g., PORT, MONGO*URI, JWT_SECRET, CLOUDINARY*\*)

npm start
Set up and start the frontend (frontend/)

Bash
cd frontend
npm install

# Add any frontend environment variables (such as your API base URL) if required

npm run dev
The Vite development server starts on http://localhost:5173/.

Future Scope
AI-Assisted Matching & Resumes: Recommend relevant roles and help tailor student resumes using profile and skill data.

Multi-Institution Support: Expand beyond a single campus/department to serve multiple colleges and universities.

Dedicated Mobile App: Deliver faster on-the-go notifications and application tracking on mobile devices.
