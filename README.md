# Student Information System (SIS)

A web-based **Student Information System** built using PHP, MySQL, and Bootstrap (AdminLTE). This application manages student profiles, academic history, course lists, departments, and user settings.

## 🚀 Features
* **Admin Dashboard:** Overview of total students, courses, and departments.
* **Student Management:** Create, view, update, and manage student profiles.
* **Academic History:** Track and maintain academic records.
* **Department & Course Management:** Admin controls to manage dynamic lists.
* **User Management:** Access control for different user types (Administrator, staff, etc.).

## 🛠️ Technology Stack
* **Backend:** PHP
* **Database:** MySQL
* **Frontend:** HTML5, CSS3, Javascript, Bootstrap 4, AdminLTE Template
* **Server environment:** XAMPP / WAMP / MAMP

## 💻 How to Run Locally
1. Clone the repository to your XAMPP `htdocs` directory (or use a junction link):
   ```bash
   git clone https://github.com/Mehedi222/student-information-system.git
   ```
2. Start **Apache** and **MySQL** from your XAMPP Control Panel.
3. Import the SQL database:
   * Open phpMyAdmin (`http://localhost/phpmyadmin`)
   * Create a database named `sis_db`
   * Import the `sis/database/sis_db.sql` file.
4. Run the project:
   * Open your browser and visit: `http://localhost/sis/`

## 🔑 Admin Credentials
* **Username:** `admin`
* **Password:** `admin123`
