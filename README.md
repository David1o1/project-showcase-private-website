
# Project Showcase

This repository highlights selected contributions I made to a private full-stack website.  
The focus is on explaining features and technical decisions without exposing proprietary source code.

---

# 🌍 Overview

This project is a full-stack web application where I worked on both frontend and backend improvements, with a focus on usability, data handling, and maintainability.

The application is part of a team-based development project and is primarily built using TypeScript.

My main contributions include:
- Adding multilingual support (Norwegian ↔ English)
- Migrating data submission from Google Forms to a database using Prisma
- Website maintenance and updates, including calendar and content improvements

---

# 🧱 Architecture

Simple overview of the system after improvements:

#### 1. International users can now read the important info on the website in english
   
#### 2.Frontend → API → Prisma ORM → Database
  - This change improved control over data flow and removed dependency on external form services.

#### 3. ---LOADING---

---

# 🧩 My Contributions

## 1. 🌐 Language Switching (Norwegian ↔ English)

We implemented a language switching feature that allows users to toggle between Norwegian and English using a button in the navigation menu.

### What I built
- Dynamic UI text switching
- Persistent language selection across sessions
- Centralized translation structure for maintainability

### Impact
- Improved accessibility for multiple user groups
- Improved user experience for international users
- Created a scalable foundation for supporting additional languages

---

## 2. 🗄️ Data Migration: Google Forms → Database (Prisma)

I replaced an external Google Forms-based data collection flow with a backend-driven database solution using Prisma.

### Before
Frontend → Google Forms (external storage)

<img width="303" height="408" alt="Skjermbilde 2026-05-20 kl  01 00 03" src="https://github.com/user-attachments/assets/a899d6ed-fac7-4971-be42-509cd79b3568" />


### After
Frontend → API → Prisma → Database

#### Frontend-layer:
<img width="440" height="441" alt="Skjermbilde 2026-05-20 kl  00 58 52" src="https://github.com/user-attachments/assets/3594508f-ee64-4ffa-8f40-0b8ea00409fe" />

#### API -layer:
<img width="408" height="368" alt="Skjermbilde 2026-05-20 kl  01 10 38" src="https://github.com/user-attachments/assets/2a490949-4b27-41e1-a5da-77c878e46f79" />

#### Prisma-layer:
<img width="355" height="326" alt="Skjermbilde 2026-05-20 kl  01 12 56" src="https://github.com/user-attachments/assets/3bd77884-4d17-4419-a632-8996d4c6658e" />



### What I built
- Backend API endpoint for form submissions
- Input validation and error handling
- Integration between frontend and database layer

### Improvements
- Full ownership of data storage and structure
- Easier querying and future data usage
- More scalable and secure architecture
- Removed dependency on external third-party tools

---

## 3. 🤖 Honeypot
Added bot protection to the registration forms. 

#### Honeypotfield file:
<img width="518" height="273" alt="Skjermbilde 2026-06-05 kl  15 09 59" src="https://github.com/user-attachments/assets/39c20f33-63f4-47e5-a6a1-4200b958e519" />

#### Server helper:
<img width="528" height="63" alt="Skjermbilde 2026-06-05 kl  15 13 26" src="https://github.com/user-attachments/assets/c594d8c1-acbc-448a-9081-2910ad4bdaf3" />


### What I built
- Built and integrated a reusable honeypot component to improve spam protection on registration forms
- Added bot-detection fields to registration forms
- Implemented server-side validation to verify submissions before processing user data
- Created reusable components and helper functions to reduce code duplication
---

---

## 4. 📊 Centralized Logging & Log Dashboard

Vercel's built-in logs gave us an overview, but not enough detail to debug
problems real users hit. I built a separate logging service and a developer
dashboard.

### Architecture

Website → HTTP POST (API key) → Log API → Prisma → PostgreSQL → Protected dashboard

The website sends logs to a separate service, so a logging failure can never
break a registration.

### What I built

- **Ingest API** secured with a shared secret and input validation
- **Fail-safe logging helper** with timeout and error handling
- **Developer dashboard** using the website's design tokens: status colour
  coding, whole-table counts, tabs (All / Errors / Warnings / Success) and
  search through URL parameters
- **Google login with a database allowlist** (NextAuth v5), checked in both
  the proxy and the page
- **Sample-data preview route** to review the design before login was ready


### Impact

Developers get a quick overview of critical events and can trace user errors
faster.

---
---

# 📸 Visuals

## Language toggle in action:

  <img width="717" height="400" alt="Kapture 2026-05-19 at 17 44 58" src="https://github.com/user-attachments/assets/f3a0badf-8631-41db-8c64-16bdcfaafd3a" />

## Form submission flow:

<img width="946" height="528" alt="Kapture 2026-05-19 at 17 48 32" src="https://github.com/user-attachments/assets/3692c6bc-b4ba-40ba-b072-732533704963" />

## DashboardPreview page: 

<img width="752" height="494" alt="Skjermbilde 2026-12-09 kl  17 16 48" src="https://github.com/user-attachments/assets/ca16dc4c-44e2-4031-b238-3ec6006942cd" />

---

# 🧠 What I Learned

- Building multilingual front-end applications
- Managing UI state for dynamic language switching
- Designing database schemas with Prisma
- Migrating from third-party services to backend-controlled systems
- Learned how to implement honeypot spam protection using hidden form fields and server-side validation
- Gained experience building reusable React components and integrating frontend and backend validation logic
- Designing a separate logging pipeline that fails safely
- Securing service-to-service calls with API keys
- Authentication vs authorization with NextAuth v5 and a database allowlist

---

# 🛠️ Tech Stack

- TypeScript
- React / Next.js
- Prisma ORM
- PostgreSQL (or SQL database)
- REST API
- Git & GitHub

---

# 🚧 Notes

This repository is a showcase of selected programming work from a private project.  
Sensitive implementation details are intentionally excluded.

---

