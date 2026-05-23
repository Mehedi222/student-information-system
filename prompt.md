# 🎓 Student Information System (SIS) — Project Plan & Prompts

## Project Overview

A PHP-based Student Information System using **XAMPP (Apache + MySQL)**, **AdminLTE 3**, **Bootstrap 4**, **jQuery**, and **DataTables**. The system manages students, departments, courses, academic history, and users with role-based access (Admin vs Employee).

---

## Current Project Audit

### ✅ What Already Exists

| Module | Files | Status |
|---|---|---|
| **Database** | `sis_db.sql` — 6 tables: `users`, `student_list`, `department_list`, `course_list`, `academic_history`, `system_info` | ✅ Working |
| **Auth (Admin)** | `admin/login.php`, `classes/Login.php` — username/password with MD5 | ✅ Working |
| **Auth (Employee)** | `classes/Login.php` → `employee_login()` — email/password | ✅ Working |
| **Departments CRUD** | `admin/departments/` — list, add, edit, soft-delete | ✅ Working |
| **Courses CRUD** | `admin/courses/` — list, add, edit, soft-delete (linked to department) | ✅ Working |
| **Students CRUD** | `admin/students/` — list, add, edit, delete, view details, print | ✅ Working |
| **Academic History** | `admin/students/manage_academic.php` — add/edit/delete per student | ✅ Working |
| **Student Status** | `admin/students/update_status.php` — active/inactive toggle | ✅ Working |
| **User Management** | `admin/user/` — list, add, edit, delete admin users | ✅ Working |
| **System Settings** | `admin/system_info/` — name, logo, cover image | ✅ Working |
| **Prices** | `admin/prices/` — list, add, edit, delete (references missing `price_list`/`category_list` tables) | ⚠️ Incomplete DB |
| **Employee Profile** | `user/index.php` — self-edit profile (references missing `employee_list` table) | ⚠️ Incomplete DB |
| **Dashboard (Admin)** | `admin/home.php` — counts for departments, courses, students, academics | ✅ Working |
| **Dashboard (Employee)** | `home.php` — counts for projects/reports (references missing `project_list`/`report_list` tables) | ⚠️ Incomplete DB |

### ⚠️ Missing Database Tables

The code references tables that don't exist in `sis_db.sql`:
- `employee_list` — needed by employee login & profile
- `project_list` — needed by employee dashboard
- `report_list` — needed by employee dashboard
- `price_list` — needed by prices module
- `category_list` — needed by prices module

### 🔒 Security Issues (Current State)

- MD5 password hashing (weak)
- Raw SQL queries with `extract($_POST)` (SQL injection risk)
- No CSRF token protection
- No input sanitization on many endpoints

---

## 📋 Step-by-Step Build Plan with Prompts

> **How to use**: Copy each prompt below into your AI coding assistant one at a time. Complete and verify each step before moving to the next.

---

### PHASE 1: Fix Foundation & Missing Database Tables

---

#### Prompt 1 — Fix the Database Schema (Missing Tables)

```
I have a PHP Student Information System (SIS) project at `c:\projects\sis\sis\`.

The database file is at `database/sis_db.sql` and currently has these tables:
- users, student_list, department_list, course_list, academic_history, system_info

But the code references tables that DON'T exist yet. Please add these missing
tables to `sis_db.sql`:

1. `employee_list` — Referenced in `classes/Login.php` (employee_login) and
   `user/index.php`. Fields needed: id, code, firstname, middlename, lastname,
   gender, department, position, email, password, avatar, status, date_created,
   date_updated.

2. `project_list` — Referenced in `home.php` dashboard. Fields needed: id,
   name, description, status (0=New, 1=In-Progress, 2=Closed), delete_flag,
   date_created, date_updated.

3. `report_list` — Referenced in `home.php` dashboard. Fields needed: id,
   employee_id (FK to employee_list), project_id (FK to project_list),
   description, duration (in seconds), date_created, date_updated.

4. `price_list` — Referenced in `admin/prices/`. Fields needed: id,
   category_id (FK to category_list), size, price, status, delete_flag,
   date_created, date_updated.

5. `category_list` — Referenced in `admin/prices/`. Fields needed: id,
   name, description, status, delete_flag, date_created, date_updated.

Add proper PRIMARY KEYs, AUTO_INCREMENT, foreign key constraints, and sample
INSERT data for each table. Follow the same style as the existing tables.
```

---

#### Prompt 2 — Fix the Employee Dashboard (home.php)

```
In my SIS project at `c:\projects\sis\sis\`, the file `home.php` (root level,
NOT admin/home.php) shows dashboard cards for "New Projects", "In-Progress
Projects", "Closed Projects", "Total Reports", and "Total Time Alloted".

Now that the `project_list`, `report_list`, and `employee_list` tables exist
in the database, verify that:

1. The SQL queries in `home.php` correctly reference the table/column names.
2. The employee_id filter uses the correct session data field.
3. The `duration()` function properly converts seconds to HH:MM format.

Fix any mismatches between the code and the actual database schema. Don't
change the UI layout — only fix the data queries.
```

---

### PHASE 2: Add Missing Backend Logic (Master.php)

---

#### Prompt 3 — Add Price & Category CRUD to Master.php

```
In my SIS project at `c:\projects\sis\sis\classes\Master.php`, I need to add
CRUD functions for the Prices and Categories modules.

The `admin/prices/` pages already exist and reference these ajax endpoints:
- `classes/Master.php?f=save_price`
- `classes/Master.php?f=delete_price`
- `classes/Master.php?f=save_category`
- `classes/Master.php?f=delete_category`

Please add these functions to the Master class:
1. `save_price()` — Insert or update `price_list` table
2. `delete_price()` — Soft-delete (set delete_flag = 1) in `price_list`
3. `save_category()` — Insert or update `category_list` table
4. `delete_category()` — Soft-delete in `category_list`

Follow the exact same pattern used by `save_department()` and
`delete_department()`. Also add the corresponding switch cases at the bottom
of the file.
```

---

#### Prompt 4 — Add Project & Report CRUD to Master.php

```
In my SIS project at `c:\projects\sis\sis\classes\Master.php`, I need to add
CRUD functions for Projects and Reports modules (used by the employee panel).

Add these functions to Master.php:
1. `save_project()` — Insert or update `project_list` table
2. `delete_project()` — Soft-delete (set delete_flag = 1)
3. `save_report()` — Insert or update `report_list` table
4. `delete_report()` — Hard delete from `report_list`

Follow the same coding pattern as `save_department()` / `delete_department()`.
Add corresponding switch cases at the bottom. Include duplicate-name checking
for projects (like departments do).
```

---

### PHASE 3: Build the Employee/User Portal

---

#### Prompt 5 — Create the Employee Login Page

```
In my SIS project at `c:\projects\sis\sis\`, there's already an admin login at
`admin/login.php`. I need a separate employee login page.

Create `login.php` in the ROOT `sis/` directory (not inside admin/). It should:

1. Match the visual style of `admin/login.php` (AdminLTE card-based login form)
2. Use Email + Password fields (not username)
3. Submit via AJAX to `classes/Login.php?f=elogin`
4. On success, redirect to `./` (root index which will show employee dashboard)
5. Show error messages for invalid credentials or inactive accounts
6. Include the system logo and name from `$_settings->info()`
7. Use the same CSS/JS libraries as admin login (jQuery, Bootstrap, AdminLTE)

Reference `admin/login.php` for the exact structure and adapt it for employees.
```

---

#### Prompt 6 — Create the Employee Dashboard Layout

```
In my SIS project at `c:\projects\sis\sis\`, the root `index.php` currently
just redirects to admin. I need to convert it into a proper employee portal.

1. Modify `index.php` to:
   - Check if an employee is logged in (login_type == 2 in session)
   - If logged in, show the employee dashboard layout (like admin/index.php)
   - If NOT logged in, redirect to `login.php`

2. Create `inc/navigation.php` (employee sidebar) with these menu items:
   - Dashboard (home)
   - My Projects (page=projects)
   - My Reports (page=reports)
   - My Profile (page=user)

3. The existing `home.php` already has the dashboard cards — make sure it
   loads correctly inside the layout.

4. Use the same AdminLTE sidebar structure as `admin/inc/navigation.php`.

5. The top bar should show the employee's name and a logout link that calls
   `classes/Login.php?f=elogout`.

Reference `admin/index.php` for the full layout structure with header, sidebar,
content area, footer, and modals.
```

---

#### Prompt 7 — Create the Employee Projects Page

```
In my SIS project at `c:\projects\sis\sis\`, I need to create the Projects
management page for employees.

Create these files:

1. `projects/index.php` — List all projects in a DataTable with columns:
   #, Project Name, Description, Status (badge: New/In-Progress/Closed),
   Date Created, Action (View/Edit/Delete dropdown).
   Include "Add New Project" button.

2. `projects/manage_project.php` — Modal form for add/edit with fields:
   name (text), description (textarea), status (select: New/In-Progress/Closed).
   Submit via AJAX to `classes/Master.php?f=save_project`.

3. `projects/view_project.php` — Modal view showing project details and
   a table of related reports from `report_list`.

Follow the exact same code patterns used in `admin/departments/index.php`,
`admin/departments/manage_department.php`, and
`admin/departments/view_department.php`.
```

---

#### Prompt 8 — Create the Employee Reports Page

```
In my SIS project at `c:\projects\sis\sis\`, I need to create the Reports
management page for employees.

Create these files:

1. `reports/index.php` — List all reports for the logged-in employee in a
   DataTable with columns: #, Project Name, Description, Duration (HH:MM),
   Date Created, Action dropdown.

2. `reports/manage_report.php` — Modal form for add/edit with fields:
   project_id (select dropdown populated from project_list), description
   (textarea), duration (number input in minutes — convert to seconds on save).
   Submit via AJAX to `classes/Master.php?f=save_report`.
   Auto-set employee_id from session.

3. `reports/view_report.php` — Modal view showing report details.

Follow the same code patterns as `admin/courses/` pages. Filter reports
by `employee_id = $_settings->userdata('id')`.
```

---

### PHASE 4: Enhance Admin Panel Features

---

#### Prompt 9 — Create Admin Categories Management Page

```
In my SIS project at `c:\projects\sis\sis\admin\`, I need to create a
Categories management section (used by the Prices module).

Create these files inside `admin/categories/`:

1. `index.php` — List all categories in a DataTable with columns:
   #, Category Name, Description, Status (Active/Inactive badge),
   Date Created, Action dropdown (View/Edit/Delete).

2. `manage_category.php` — Modal form with fields: name (text),
   description (textarea), status (select: Active/Inactive).
   Submit via AJAX to `classes/Master.php?f=save_category`.

3. `view_category.php` — Modal view of category details.

Follow the same patterns as `admin/departments/`. Also add a "Categories"
link in `admin/inc/navigation.php` under the Maintenance section, right
before the Prices link. Use the icon `fas fa-th-list`.
```

---

#### Prompt 10 — Add Employee Management to Admin Panel

```
In my SIS project at `c:\projects\sis\sis\admin\`, I need an Employee
management section so admins can create and manage employee accounts.

Create these files inside `admin/employees/`:

1. `index.php` — List all employees in a DataTable with columns:
   #, Employee Code, Full Name, Email, Department, Position, Status
   (Active/Inactive badge), Action dropdown.

2. `manage_employee.php` — Full page form (like students/manage_student.php)
   with fields: code, firstname, middlename, lastname, gender (select),
   department, position, email, password, confirm password, avatar (file upload).
   Submit via AJAX to `classes/Users.php?f=save_employee`.

3. `view_employee.php` — Full page showing employee details + their reports.

Add navigation link in `admin/inc/navigation.php` under a new "Employees"
header section with icon `fas fa-id-badge`. Also add a "New Employee" link
with icon `fas fa-plus`.

Follow the same patterns as the Students module.
```

---

#### Prompt 11 — Enhance Admin Dashboard with Charts

```
In my SIS project at `c:\projects\sis\sis\admin\home.php`, the dashboard
currently shows 4 info-box cards. Enhance it with visual charts.

Add below the existing cards:

1. A **bar chart** showing "Students per Department" — query student count
   grouped by department (via academic_history → course_list → department_list).
   Use Chart.js (already available in `plugins/chart.js/`).

2. A **doughnut chart** showing "Students by Status" — count active vs
   inactive students from student_list.

3. A **line chart** showing "Enrollments per School Year" — count academic
   history records grouped by school_year.

4. A **recent students table** showing the 5 most recently added students
   with columns: Roll, Name, Date Added.

Wrap each chart in a Bootstrap card. Use a 2-column grid layout (col-md-6).
Use the existing Chart.js plugin — include it via:
`<script src="../plugins/chart.js/Chart.min.js"></script>`
```

---

### PHASE 5: Security & UX Improvements

---

#### Prompt 12 — Add Session Authentication Guards

```
In my SIS project at `c:\projects\sis\sis\`, I need proper session
authentication checks.

1. Review `admin/inc/sess_auth.php` — it should verify that:
   - A user is logged in (session userdata exists)
   - The user's login_type is 1 (admin) or 2 (staff)
   - If not authenticated, redirect to `admin/login.php`

2. Review `inc/sess_auth.php` — it should verify that:
   - An employee is logged in (login_type == 2)
   - If not authenticated, redirect to `login.php`

3. Make sure `admin/index.php` includes the admin sess_auth check.
4. Make sure the employee `index.php` includes the employee sess_auth check.
5. Add session checks to all AJAX class files (Master.php, Users.php) to
   prevent unauthenticated API calls.

Don't change the existing login/logout flow — only add guards.
```

---

#### Prompt 13 — Improve Password Security

```
In my SIS project at `c:\projects\sis\sis\`, passwords are currently hashed
with MD5 which is insecure. Upgrade to PHP's `password_hash()` and
`password_verify()`.

Update these files:

1. `classes/Login.php`:
   - `login()` — Use `password_verify()` instead of comparing MD5 hashes
   - `employee_login()` — Same change
   - Keep backward compatibility: if password_verify fails, try MD5 match
     and if it succeeds, rehash with password_hash and update the DB row

2. `classes/Users.php`:
   - `save_users()` — Use `password_hash($password, PASSWORD_DEFAULT)`
     instead of `md5($password)`
   - `save_employee()` — Same change

3. Update the default admin password in `sis_db.sql` to use a
   `password_hash()` generated hash for 'admin123'.

Make sure existing MD5 passwords still work (auto-upgrade on login).
```

---

#### Prompt 14 — Add Search and Export to Student List

```
In my SIS project at `c:\projects\sis\sis\admin\students\index.php`, the
student list uses DataTables which already has search. But I want to add:

1. **Advanced filter panel** above the table with:
   - Status filter (All / Active / Inactive) — dropdown
   - Department filter — dropdown populated from department_list
   - Course filter — dropdown populated from course_list (changes based
     on selected department)
   - Date range filter (From / To date pickers using daterangepicker plugin)

2. **Export buttons** — Add DataTables Buttons extension for:
   - Export to Excel
   - Export to PDF
   - Print button

3. When filters change, reload the table data via AJAX or filter the
   existing DataTable.

The DataTables Buttons plugin is already in `plugins/datatables-buttons/`.
The daterangepicker plugin is in `plugins/daterangepicker/`.
```

---

### PHASE 6: Additional Feature Modules

---

#### Prompt 15 — Add Enrollment Management Module

```
In my SIS project at `c:\projects\sis\sis\`, I need an Enrollment module
that streamlines adding academic records for students.

1. Add a new table `enrollment_list` to `database/sis_db.sql`:
   - id, student_id (FK), course_id (FK), semester, year, school_year,
   - enrollment_date, tuition_fee, payment_status (0=Unpaid, 1=Partial,
     2=Paid), remarks, status (1=Active, 0=Cancelled), date_created,
     date_updated

2. Create `admin/enrollment/` with:
   - `index.php` — DataTable listing all enrollments with student name,
     course, semester, school year, payment status badge, action dropdown
   - `manage_enrollment.php` — Full page form with: student search/select
     (Select2), course select, semester select, year select, school_year
     input, tuition_fee, remarks
   - `view_enrollment.php` — Detailed view

3. Add CRUD functions in `classes/Master.php`:
   - `save_enrollment()`, `delete_enrollment()`

4. Add "Enrollment" section in admin navigation with icon `fas fa-clipboard-list`

Follow existing code patterns. Use Select2 plugin (in `plugins/select2/`)
for the student dropdown with AJAX search.
```

---

#### Prompt 16 — Add Grades Management Module

```
In my SIS project at `c:\projects\sis\sis\`, I need a Grades module to
record and view student grades per academic period.

1. Add a new table `grade_list` to `database/sis_db.sql`:
   - id, academic_id (FK to academic_history), subject_name, subject_code,
   - units, grade, remarks (Passed/Failed/INC/DRP), date_created, date_updated

2. Create `admin/grades/` with:
   - `index.php` — Search by student (Select2) then show their academic
     periods. Click a period to see/manage grades for that period.
   - `manage_grade.php` — Modal form to add/edit a grade entry:
     subject_code, subject_name, units, grade, remarks
   - `view_grades.php` — Table of all grades for a specific academic_id
     showing GPA calculation

3. Add to student's `view_student.php` — a "View Grades" button per
   academic history row that opens grades for that period.

4. Add CRUD functions in `classes/Master.php`:
   - `save_grade()`, `delete_grade()`

5. Add "Grades" in admin navigation under Students header with icon
   `fas fa-chart-bar`.
```

---

#### Prompt 17 — Add Announcement/Notice Board Module

```
In my SIS project at `c:\projects\sis\sis\`, I need an Announcements module
visible on both admin and employee dashboards.

1. Add a new table `announcement_list` to `database/sis_db.sql`:
   - id, title, content (TEXT), author_id (FK to users), visibility
     (1=All, 2=Admin Only, 3=Employees Only), status (1=Published,
     0=Draft), date_created, date_updated

2. Create `admin/announcements/` with:
   - `index.php` — Card-based list of announcements (not table). Each card
     shows title, excerpt, author, date, visibility badge, edit/delete buttons.
   - `manage_announcement.php` — Full page form with: title, content
     (Summernote rich text editor — plugin in `plugins/summernote/`),
     visibility select, status select.

3. Add CRUD in `classes/Master.php`: `save_announcement()`, `delete_announcement()`

4. Show latest 3 announcements on `admin/home.php` and employee `home.php`
   dashboards in a card widget.

5. Add navigation link with icon `fas fa-bullhorn`.
```

---

### PHASE 7: UI/UX Polish

---

#### Prompt 18 — Modernize the Login Pages

```
In my SIS project at `c:\projects\sis\sis\`, modernize both login pages
(`admin/login.php` and the employee `login.php`).

Apply these design improvements WITHOUT changing the functionality:

1. Add a gradient background (dark blue to purple) instead of the cover image
2. Add a glassmorphism effect to the login card (backdrop-filter: blur,
   semi-transparent background, subtle border)
3. Add smooth fade-in animation when the page loads
4. Add input focus animations (glowing border effect)
5. Add a loading spinner on the submit button while AJAX request is pending
6. Make it fully responsive (looks good on mobile)
7. Add a subtle floating animation to the logo
8. Use Google Font 'Inter' for typography

Keep all existing form fields, validation, and AJAX submission logic intact.
Only enhance the CSS and add micro-animations.
```

---

#### Prompt 19 — Add Dark Mode Toggle

```
In my SIS project at `c:\projects\sis\sis\`, add a dark mode toggle to the
admin panel.

1. Add a dark mode toggle button in `admin/inc/topBarNav.php` (moon/sun icon)
2. Create `dist/css/dark-mode.css` with dark theme overrides for:
   - Sidebar (already dark), content area, cards, tables, modals, forms
   - Info boxes, badges, dropdowns
   - DataTables styling
3. Save preference in localStorage so it persists across page loads
4. Toggle the CSS class `dark-mode` on the `<body>` element
5. AdminLTE 3 has built-in dark-mode support — leverage the class
   `dark-mode` on body which AdminLTE recognizes

Add the toggle button next to the fullscreen button in the top navbar.
Use Font Awesome icons: `fas fa-moon` / `fas fa-sun`.
```

---

#### Prompt 20 — Add Breadcrumb Navigation & Page Titles

```
In my SIS project at `c:\projects\sis\sis\admin\index.php`, add proper
breadcrumb navigation and page titles.

1. Create a `page_titles.php` helper that maps page slugs to titles:
   - 'home' => 'Dashboard'
   - 'students' => 'Student List'
   - 'students/manage_student' => 'Manage Student'
   - 'students/view_student' => 'Student Details'
   - 'departments' => 'Department List'
   - 'courses' => 'Course List'
   - 'user/list' => 'User Management'
   - 'system_info' => 'System Settings'
   - etc.

2. Add a content-header section (AdminLTE style) above the main content
   in `admin/index.php` showing:
   - Page title (h1)
   - Breadcrumb trail (Home > Section > Page)

3. Update the browser `<title>` tag dynamically to show current page name.

Use AdminLTE's built-in `.content-header` component with `.breadcrumb`.
```

---

## 🔧 Quick Reference — File Structure

```
sis/
├── config.php              # Core config, helpers, DB connection
├── initialize.php          # Constants: base_url, DB credentials
├── index.php               # Employee portal entry point
├── home.php                # Employee dashboard
├── login.php               # Employee login (TO CREATE)
├── classes/
│   ├── DBConnection.php    # MySQLi connection class
│   ├── Login.php           # Auth logic (admin + employee)
│   ├── Master.php          # All CRUD operations
│   ├── SystemSettings.php  # Session, system info, flash messages
│   └── Users.php           # User & employee account CRUD
├── admin/
│   ├── index.php           # Admin layout shell
│   ├── login.php           # Admin login page
│   ├── home.php            # Admin dashboard
│   ├── inc/                # Header, footer, nav, topbar, session
│   ├── departments/        # CRUD pages
│   ├── courses/            # CRUD pages
│   ├── students/           # CRUD + view + academic history
│   ├── prices/             # CRUD pages
│   ├── user/               # Admin user management
│   └── system_info/        # System settings
├── inc/                    # Employee portal includes
├── database/
│   └── sis_db.sql          # Full database schema
├── plugins/                # AdminLTE plugins (59 packages)
├── dist/                   # AdminLTE assets (css, js, img)
└── uploads/                # User avatars, logos
```

---

## 📌 Execution Order Summary

| Phase | Prompts | Focus |
|---|---|---|
| **Phase 1** | Prompts 1–2 | Fix missing DB tables & broken queries |
| **Phase 2** | Prompts 3–4 | Add missing CRUD backend logic |
| **Phase 3** | Prompts 5–8 | Build employee portal (login, dashboard, projects, reports) |
| **Phase 4** | Prompts 9–11 | Enhance admin panel (categories, employees, charts) |
| **Phase 5** | Prompts 12–14 | Security & UX (auth guards, passwords, search/export) |
| **Phase 6** | Prompts 15–17 | New feature modules (enrollment, grades, announcements) |
| **Phase 7** | Prompts 18–20 | UI/UX polish (modern login, dark mode, breadcrumbs) |

> **Tip**: After completing each prompt, test the feature in your browser at
> `http://localhost/sis/` before moving to the next one. Import the updated
> `sis_db.sql` after Prompt 1.
