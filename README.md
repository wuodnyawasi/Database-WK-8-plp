# 🎓 Student Records System – MySQL Database

This project is a relational database design for a **Student Records System**, built using MySQL. It models real-world relationships between students, courses, instructors, and enrollments in an academic setting.

---

## 📁 Project Contents

- `student_records.sql` – Main SQL file containing:
  - `CREATE DATABASE` statement
  - All `CREATE TABLE` statements
  - Primary and foreign key constraints
  - Relationship definitions (1:1, 1:M, M:M)

---

## 🧠 Database Schema Overview

### ✅ Tables & Relationships

- **Students**
- **StudentProfiles** – One-to-One with Students
- **Courses**
- **Instructors**
- **Enrollments** – Many-to-Many (Students ↔ Courses)
- **Course_Instructors** – Many-to-Many (Courses ↔ Instructors)

### 🔗 Relationships

- One Student ↔ One StudentProfile
- One Student ↔ Many Enrollments
- One Course ↔ Many Enrollments
- Many Courses ↔ Many Instructors

---

## 🛠️ How to Use

1. **Import into MySQL:**
   - Open your MySQL client (e.g., MySQL Workbench or command line).
   - Run the contents of `student_records.sql` to create the database and tables.

2. **View the schema:**
   - Use `SHOW TABLES;` to see created tables.
   - Use `DESCRIBE table_name;` to view table structures.

---

## 🔒 Constraints Used

| Constraint      | Purpose                            |
|----------------|------------------------------------|
| `PRIMARY KEY`   | Uniquely identifies records        |
| `FOREIGN KEY`   | Enforces relationships             |
| `NOT NULL`      | Ensures required fields are filled |
| `UNIQUE`        | Prevents duplicate values          |

---



