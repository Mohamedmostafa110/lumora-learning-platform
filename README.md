# Lumora — Learn Beyond Limits

> **Digital Egypt Pioneers Initiative (DEPI) — Round 5**  
> **Track:** Full-Stack .NET Web Development  
> **Training Partner:** AST (`CAI5_SWD5_S6`)  
> **Team Name:** Code Raiders (6 Members)  
> **Active Development Repo:** https://github.com/Mohamedmostafa110/Lumora-Learn-Beyond-Limits  
> **Live Application:** http://lumora-lbl.runasp.net/

---

## Project Roadmap Infogram

![Lumora Project Roadmap Infogram](Lumora_Infogram/Lumora_Project_Roadmap_Infogram.png)

---

## Repository Deliverables Index

This repository serves as the **official DEPI graduation project submission archive**, organizing every phase deliverable from planning through final QA, source code, and infographic summary:

| Phase / Deliverable | Path in Repository | Description |
| :--- | :--- | :--- |
| **1. Project Planning** | [Lumora_Project_Planning.pdf](Lumora_Project_Planning/Lumora_Project_Planning.pdf) | Scope, schedule, milestones, and team governance |
| **2. Literature Review** | [Lumora_Literature_Review.md](Lumora_Literature_Review/Lumora_Literature_Review.md) | Initial project proposal & literature review notes |
| **3. Requirements Gathering** | [Lumora_Requirements_Gathering.pdf](Lumora_Requirements_Gathering/Lumora_Requirements_Gathering.pdf) | Functional/non-functional requirements & user scenarios |
| **4. System Analysis & Design** | [System analysis and Design/](System%20analysis%20and%20Design/) | System Overview, ERD, Logical/Physical Schema, DFD, Class, State, Sequence, Activity & Deployment Docs |
| **5. Implementation (Source Code)** | [Lumora_Source_Code/](Lumora_Source_Code/) | Sanitized `.NET 10` N-Tier solution (`Core`, `Data`, `Services`, `Web`) + [SOURCE_CODE_REPO.md](Lumora_Source_Code/SOURCE_CODE_REPO.md) |
| **6. Testing & QA** | [Lumora_Testing_QA_Documentation.pdf](Lumora_Testing_QA/Lumora_Testing_QA_Documentation.pdf) | Master Test Plan, 36 E2E cases, 47 xUnit tests, and 8 resolved defects (IEEE 829 / ISO 29119) |
| **7. Project Infogram** | [Lumora_Infogram/](Lumora_Infogram/) | Single-slide `16:9` (`2560×1440`) roadmap infographic in both PNG and PDF formats |

---

## Team Members & Domain Ownership (Code Raiders)

| # | Member Name | DEPI ID | Domain & Architectural Ownership |
| :---: | :--- | :---: | :--- |
| **1** | **Mohamed Mostafa Sileem Ibrahim** | `21161803` | **Team Leader** — Public Website, ASP.NET Core Identity & RBAC, Checkout OTP, Architecture & Integration |
| **2** | **Ahmed Mohammed Abdelfattah Mohammed** | `21147537` | Database & Data Access Layer — ERD, EF Core 10 `AppDbContext`, Migrations, Seeding, Repositories & Unit of Work |
| **3** | **Ahmed Hany Mohamed Allam** | `21060002` | Admin Governance — Course Approval Workflow, Audit Logs, User Suspension, Taxonomy & Coupons |
| **4** | **Habiba Khaled Fathallah Ebrahim** | `21132559` | Instructor Studio — Course Builder, Sections/Lessons, Cloudinary Video Uploads, Quizzes & Q&A |
| **5** | **Mariem Badwey Abdelsatar Ali** | `21171234` | Student Layer — Video.js Course Player, Progress Tracking, Notes, Bookmarks, Quizzes, Reviews & Certificates |
| **6** | **Osama Mamdouh Saber Abdelnaeem** | `21039424` | Analytics & UI — Student, Instructor & Admin Dashboards (`Chart.js`) and Responsive Frontend UX |

---

## Project Overview

**Lumora — Learn Beyond Limits** is an enterprise e-learning marketplace built with **N-Tier ASP.NET Core MVC (.NET 10)** that solves three core challenges in online education: cluttered traditional LMS workflows, restrictive commercial marketplaces, and video piracy paired with easily forged static certificates.

### Key Capabilities
- **Guest & Public Verification:** Browse & search published courses, preview syllabi/sample lectures, and publicly verify certificate authenticity via unique verification codes (`LUM-YYYY-XXXXXXXX`) at `/Verification`.
- **Students:** Enroll via cart + Strategy-Pattern coupons + SHA-256 Email OTP checkout, stream protected signed Cloudinary videos in a responsive 16:9 `Video.js` player, take notes and timestamp bookmarks, ask the transcript-grounded **Lesson AI Assistant**, complete multi-type quizzes, submit reviews, and earn automated PDF certificates (`iTextSharp`).
- **Instructors:** Author courses (`Draft` → `PendingApproval`), organize sections/lessons, upload MP4 lectures (up to 100 MB chunked upload), build question banks, answer student Q&A, post announcements, and monitor analytics.
- **Admins:** Review pending courses with video preview (`Approve` / `Reject` with immutable `APPROVAL_EVENT` audit trail), manage/suspend users, govern categories/tags/coupons, and track KPIs via `Chart.js`.

---

## Tech Stack & Architecture

- **Backend:** C#, ASP.NET Core MVC (Razor Views), `.NET 10`, Entity Framework Core 10, Microsoft SQL Server (`32` domain entities)
- **Frontend:** HTML5, CSS3, Bootstrap 5.3, Vanilla JavaScript (ES6+), Video.js, Chart.js
- **Security & Auth:** ASP.NET Core Identity (RBAC across `Admin`, `Instructor`, `Student`), `HttpOnly` cookies, 5-attempt account lockout, server-side IDOR claim resolution, CSRF anti-forgery tokens, SHA-256 Email OTP + cart signature validation, HTTP 429 rate limiting
- **Architecture:** 4-Project N-Tier Solution (`Lumora.Core` → `Lumora.Data` → `Lumora.Services` → `Lumora.Web`)
- **Design Patterns:** Repository Pattern, Unit of Work, Dependency Injection, Strategy Pattern (`DiscountStrategies`), Observer Pattern (`CourseCompletionObservers`)
- **Integrations & Delivery:** Cloudinary (signed media URLs & chunked video uploads), OpenRouter AI (`LessonAiChatService` & `PlatformSupportAiService`), Brevo v3 API (OTP, password reset & notifications), Stripe API (Test Mode), iTextSharp (`257 ms` PDF generation), xUnit + Moq, WebDeploy (`http://lumora-lbl.runasp.net/`)

---

## QA & Verification Summary

- **Functional E2E Test Cases:** `36 / 36` Passed (`100%`)
- **Automated xUnit + Moq Suite:** `47 / 47` Passed (`1.96s`)
- **Tracked Defects:** `8 / 8` Resolved (`0` open bugs)
- **PDF Certificate SLA:** `257 ms` average (SLA `< 3,000 ms`)

---

## Roadmap & Milestones

1. **Phase 1: Project Planning & Management** *(Completed)*
2. **Phase 2: Requirements Gathering & User Scenarios** *(Completed)*
3. **Phase 3: System Analysis & Design (ERD, UML, DFD, Architecture)** *(Completed)*
4. **Phase 4: Implementation (N-Tier Core MVP, Auth, Commerce, Media, Dashboards)** *(Completed)*
5. **Phase 5: Feature Expansion (AI Assistants, Email OTP, Brevo Notifications)** *(Completed)*
6. **Phase 6: Testing, QA, Infogram & Deployment (Release v1.0)** *(Completed)*

---

## License & Delivery

Submitted as the official graduation project for the **Digital Egypt Pioneers Initiative (DEPI) — Round 5** under the supervision of **AST**.
