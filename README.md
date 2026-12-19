# HMSCI — Hospital Management System (CodeIgniter)

A web-based Hospital Management System built with **CodeIgniter (PHP)** and **MySQL**. It centralises hospital operations: staff and patient records, appointments, prescriptions, bed allotment, notices, reports and database backups.

<p>
  <img alt="PHP" src="https://img.shields.io/badge/PHP-5.6-777BB4?logo=php&logoColor=white">
  <img alt="CodeIgniter" src="https://img.shields.io/badge/CodeIgniter-3-EF4223?logo=codeigniter&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-5.7%2B-4479A1?logo=mysql&logoColor=white">
</p>

> **Demo credentials:** the login shown below is a sample account created by the bundled SQL file. Change the password (or delete the sample account) before putting an instance on the public internet.

---

## Features

- **Role-based access control** (admin, doctor, staff roles) with a dedicated admin dashboard.
- **Manage people** — doctors, patients, nurses, pharmacists and laboratorists.
- **Appointments** — scheduling and calendar view.
- **Prescriptions & reports** — medicine management, operation, birth and death reports.
- **Bed allotment** — ward/bed availability and status.
- **Noticeboard** — publish updates for staff.
- **Attendance tracking** — doctor/staff attendance logs.
- **System settings** — backup and restore the database from the admin panel.

---

## Tech stack

| Component | Technology |
| --- | --- |
| Language | PHP 5.6 (older CodeIgniter 3 codebase) |
| Framework | CodeIgniter |
| Database | MySQL (`hmsci`) |
| Frontend | HTML/CSS/JavaScript (CodeIgniter views + templates) |
| Server | Apache (XAMPP / WAMP / LAMP) |

---

## Project structure

```text
HMSCI/
├── admin/                     # admin-side controllers/views
├── application/               # CodeIgniter app (controllers, models, config, views)
├── assets/                    # CSS, JS, images
├── css/
├── DATABASE FILE/
│   ├── hmsci.sql              # full database dump (import this)
│   ├── db.sql
│   └── 01 LOGIN DETAILS & PROJECT INFO.txt
├── includes/
├── Screenshorts/              # README screenshots
├── system/                    # CodeIgniter core
├── template/                  # layout templates
├── uploads/                   # uploaded files / profile images
├── views/
├── query/
├── .htaccess
└── index.php
```

---

## Installation

**Requirements:** XAMPP/WAMP/LAMP with PHP 5.6 (or a compatible PHP 7.x setup), MySQL, Apache.

1. Place the project folder inside your web root (e.g. `htdocs/HMSCI` for XAMPP).
2. Create the database and import the dump:
   ```sql
   CREATE DATABASE hmsci;
   ```
   Then import `DATABASE FILE/hmsci.sql` (via phpMyAdmin or CLI:
   `mysql -u root -p hmsci < "DATABASE FILE/hmsci.sql"`).
3. Update the database credentials in `application/config/database.php` if your MySQL user/password differ from the defaults.
4. Start Apache and MySQL, then open:
   ```text
   http://localhost/HMSCI
   ```
5. Log in with the sample admin account from `DATABASE FILE/01 LOGIN DETAILS & PROJECT INFO.txt`:
   - **Email:** `admin@tamilnadu.com`
   - **Password:** `Admin@123`

---

## Screenshots

| Preview | Description |
| --- | --- |
| ![RBAC](Screenshorts/1_RBAC.png) | Role-Based Access Control (RBAC) |
| ![Login](Screenshorts/2_Login.png) | Login page |
| ![Admin Dashboard](Screenshorts/3_Admin_DashBoard.png) | Admin dashboard |
| ![Attendance](Screenshorts/4_Attendance.png) | Attendance tracker |
| ![Doctor Attendance Log](Screenshorts/5_Doctor_attendance_log.png) | Doctor attendance log |
| ![Patient Prescription](Screenshorts/6_Patient_Presc.png) | Patient prescription |

---

## Problem statement

> "How might we develop a centralized digital platform to connect all PHCs, Upgraded PHCs, and Sub-Centers with the Deputy Director of Health Services (DDHS), enabling real-time monitoring of doctor attendance, healthcare services, and automated absenteeism alerts to improve healthcare delivery across divisions?"

This mini-project was built as an academic exploration around that healthcare problem statement.

---

## Notes & security

- This is a legacy PHP 5.6 / CodeIgniter 3 project. For any real deployment, upgrade PHP and the framework, use prepared statements consistently, and lock down `uploads/` and admin routes.
- Change the default admin credentials immediately, and update the database user/password in `application/config/database.php`.
- Keep backups of the database private — they contain patient data.
- If you expose the app publicly, put it behind HTTPS and remove the installer/backup endpoints from anonymous access.

---

## License

No license has been declared. Add one before distributing or reusing the code.
