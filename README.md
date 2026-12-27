
# 🏢 HR Management System

A web-based Human Resource Management System designed to simplify employee management and workplace operations.

## 🌟 Overview

The HR Management System provides separate interfaces for HR Administrators and Employees. It helps manage employee information, attendance, leave requests, projects, tasks, documents and notifications.

## ✨ Features

### 👨‍💼 HR Admin
- Employee management (CRUD operations).
- Attendance management.
- Leave request approval and rejection.
- Project and project category management.
- Task assignment and status tracking.
- Document management.
- Notifications.
- Dashboard statistics.

### 👨‍💻 Employee
- Employee authentication.
- Personal profile.
- Attendance records.
- Leave requests.
- Assigned projects and tasks.
- Document access.
- Notifications.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend |
| MySQL | Database |
| HTML5 | Structure |
| CSS3 | Styling |
| Bootstrap 5 | UI |
| JavaScript | Frontend interaction |
| XAMPP | Local development |

## 🗂️ Project Structure

```text
HR_Management_System/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   └── routes/
│
├── frontend/
│   ├── admin/
│   ├── employee/
│   ├── css/
│   └── js/
│
├── database/
│   └── hrms.sql
│
└── uploads/
```

## ⚙️ Installation

1. Install XAMPP.
2. Clone or download this repository.
3. Place the project inside `htdocs`.
4. Start Apache and MySQL.
5. Open phpMyAdmin.
6. Create/import the database using `database/hrms.sql`.
7. Configure database credentials in `backend/config/config.php`.
8. Open the project in your browser.

## 🚧 Development Status

The backend modules and API structure have been developed. Frontend API integration, remaining pages and end-to-end testing are still being worked on.

## 🎯 Project Goal

To build a centralized system that makes HR operations easier, more organized and efficient.

## 👨‍💻 Developer

**Nirav Nimavat**

[GitHub Profile](https://github.com/nirav-tech-4806)
