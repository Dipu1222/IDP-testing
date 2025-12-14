# 🎓 Thesis Coordination System

A **Thesis Coordination System** designed to streamline thesis management for **students, supervisors, and administrators**.  
The system supports **team formation, supervisor assignment, document submission, real-time communication, defense scheduling, and evaluation tracking**.

---

## 🧪 Test Cases

### 🔐 Login Feature – Test Cases

| TC ID | Test Scenario | Input Data | Expected Result | Status |
|-----|---------------|------------|-----------------|--------|
| TC-L-01 | Empty username & password | — / — | use email | Pass |
| TC-L-02 | Valid username, empty password | User / — | Incorrect Password | Pass |
| TC-L-03 | Invalid credentials | Wrong / Wrong | Login fails | Pass |
| TC-L-04 | Valid student login | Student ID / Password | Student dashboard opens | Pass |
| TC-L-05 | Valid supervisor login | Supervisor ID / Password | Supervisor dashboard opens | Pass |
| TC-L-06 | Valid admin login | Admin / Password | Admin dashboard opens | Pass |

---
