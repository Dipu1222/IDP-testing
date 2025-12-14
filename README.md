# 🎓 Thesis Coordination System

A **Flutter-based Thesis Coordination System** designed to streamline thesis management for **students, supervisors, and administrators**.  
The system supports **team formation, supervisor assignment, document submission, real-time communication, defense scheduling, and evaluation tracking**.

---

## 📌 Project Overview

The Thesis Coordination System automates the entire thesis lifecycle:

- Student registration & team formation
- Supervisor selection & approval
- Proposal (Annex) submission and review
- Document uploads and evaluations
- Real-time chat and notifications
- Defense scheduling and result publication

This project is developed as an **Integrated Design Project (IDP)** using **Flutter**.

---

## 🚀 Features

### 👨‍🎓 Student Features
- Registration & secure login
- Dashboard with progress tracking
- Team formation and management
- Supervisor request and tracking
- Annex form submission
- Project document upload (proposal, mid, final)
- Chat with team members & supervisor
- Real-time notifications
- Defense schedule viewing
- Result and feedback access

---

### 👨‍🏫 Supervisor Features
- Role-based secure login
- Review and approve/reject team requests
- View student/team details
- Annex and document evaluation
- Provide comments and marks
- Progress monitoring
- Chat with assigned teams
- Defense participation and evaluation

---

### 🛠️ Admin Features
- Secure admin login
- User and role management
- Team and supervisor assignment
- Supervisor workload monitoring
- Defense scheduling
- Document and plagiarism management
- System-wide announcements
- Reports and analytics
- System configuration and audit logs

---

## 🧱 System Architecture

- **Frontend:** Flutter (Android / iOS / Web)
- **Backend:** REST API (Future integration)
- **Database:** Firebase / MySQL / PostgreSQL (Pluggable)
- **Authentication:** Role-based access control
- **Communication:** Real-time chat & notifications

---

## 📱 UI Design

- Designed using **Figma**
- Responsive layouts for mobile and web
- Clean and role-specific dashboards
- Flutter Material UI components

---

## 🧪 Test Cases

### 🔐 Login Feature – Test Cases

| TC ID | Test Scenario | Input Data | Expected Result | Status |
|-----|---------------|------------|-----------------|--------|
| TC-L-01 | Empty username & password | — / — | Validation error | Pass |
| TC-L-02 | Valid username, empty password | User / — | Login fails | Pass |
| TC-L-03 | Invalid credentials | Wrong / Wrong | Login fails | Pass |
| TC-L-04 | Valid student login | Student ID / Password | Student dashboard opens | Pass |
| TC-L-05 | Valid supervisor login | Supervisor ID / Password | Supervisor dashboard opens | Pass |
| TC-L-06 | Valid admin login | Admin / Password | Admin dashboard opens | Pass |

---

## 📂 Project Modules

- Authentication Module
- Team Formation Module
- Supervisor Management Module
- Document Submission Module
- Evaluation & Feedback Module
- Chat & Notification Module
- Defense Scheduling Module
- Reporting & Analytics Module

---

## 📊 ER Diagram & Use Case Diagram

- ER Diagram included for database design
- Use Case Diagram defines all actor interactions
- Designed following standard UML and ER modeling rules

---

## 🛠️ Installation & Setup

```bash
git clone https://github.com/your-username/thesis-coordination-system.git
cd thesis-coordination-system
flutter pub get
flutter run
