# University Course Management System | SQL Final Project

## 📌 Project Overview

The **University Course Management System** is a relational database management project developed using **MySQL**. The project is designed to organize, manage, and retrieve academic information within a university environment.

It provides a structured database solution for managing student records, course information, instructor details, student enrollments, and academic departments.

The primary objective of this project is to demonstrate practical knowledge of SQL by designing a relational database, establishing relationships between multiple tables, managing records, and executing complex SQL queries to retrieve meaningful information.

This project covers fundamental as well as advanced SQL concepts, including CRUD operations, aggregate functions, joins, subqueries, date and string manipulation, window functions, and conditional expressions.

## 🎯 Project Objectives

- Design and implement a structured relational database for a university management system.
- Create and manage multiple related tables using SQL.
- Establish relationships between tables using primary keys and foreign keys.
- Perform CRUD operations to manage database records.
- Retrieve meaningful information using filtering, sorting, and grouping.
- Apply different types of SQL joins to combine information from multiple tables.
- Implement subqueries and aggregate functions for advanced data retrieval.
- Use date, string, and conditional functions to manipulate and analyze data.
- Apply window functions to calculate running totals and perform analytical operations.

## 🗄️ Database Design

**Database Name:** `university_course_management`

The database consists of five interconnected tables, each responsible for managing a specific category of university information.

### 1. Students Table

Stores personal and academic information about students.

| Column | Description |
|---|---|
| StudentID | Unique identifier for each student |
| FirstName | Student's first name |
| LastName | Student's last name |
| Email | Student's email address |
| BirthDate | Student's date of birth |
| EnrollmentDate | Date of university enrollment |

### 2. Courses Table

Stores information about courses offered by the university.

| Column | Description |
|---|---|
| CourseID | Unique identifier for each course |
| CourseName | Name of the course |
| DepartmentID | Associated department ID |
| Credits | Credit value of the course |

### 3. Instructors Table

Maintains information about university instructors.

| Column | Description |
|---|---|
| InstructorID | Unique instructor identifier |
| FirstName | Instructor's first name |
| LastName | Instructor's last name |
| Email | Instructor's email address |
| DepartmentID | Associated department ID |
| Salary | Instructor's salary |

### 4. Enrollments Table

Maintains enrollment records and establishes relationships between students and courses.

| Column | Description |
|---|---|
| EnrollmentID | Unique enrollment identifier |
| StudentID | Reference to the Students table |
| CourseID | Reference to the Courses table |
| EnrollmentDate | Date of course enrollment |

### 5. Departments Table

Stores information about the academic departments within the university.

| Column | Description |
|---|---|
| DepartmentID | Unique department identifier |
| DepartmentName | Name of the academic department |

## 🔗 Database Relationships

The database uses primary keys and foreign keys to maintain relationships and referential integrity.

- **Departments → Courses:** Each course belongs to a department.
- **Departments → Instructors:** Instructors are associated with departments.
- **Students → Enrollments:** A student can have multiple enrollment records.
- **Courses → Enrollments:** A course can have multiple student enrollments.

The Enrollments table connects Students and Courses, representing a many-to-many relationship between them.

## ⚙️ Key Features

- **Database Management:** Creation and management of a relational database.
- **Student Management:** Store and retrieve student information.
- **Course Management:** Manage course details and credit information.
- **Instructor Management:** Maintain instructor records and salary information.
- **Enrollment Management:** Track student enrollment in different courses.
- **Department Management:** Organize academic departments.
- **Data Retrieval:** Retrieve records using filtering and sorting operations.
- **Data Analysis:** Generate useful information through aggregate functions and analytical queries.

## 💻 SQL Concepts Implemented

This project demonstrates the following SQL concepts:

### Basic SQL Operations
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE

### Data Filtering and Sorting
- WHERE
- ORDER BY
- LIMIT
- DISTINCT

### Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### Grouping Operations
- GROUP BY
- HAVING

### SQL Joins
- INNER JOIN
- LEFT JOIN

### Advanced SQL Concepts
- Subqueries
- Multiple table joins
- Date manipulation using YEAR() and DATE_SUB()
- String manipulation using CONCAT()
- Window functions using COUNT() OVER()
- Conditional statements using CASE

## 📊 Project Queries and Analysis

The project implements 16 SQL tasks covering different database operations and analytical requirements.

| No. | Query / Operation |
|---|---|
| 1 | Perform CRUD operations on all five tables. |
| 2 | Retrieve students who enrolled after 2022. |
| 3 | Retrieve Mathematics department courses with a maximum limit of five. |
| 4 | Count students enrolled in each course and filter courses having more than five students. |
| 5 | Find students enrolled in both specified courses. |
| 6 | Find students enrolled in either of the specified courses. |
| 7 | Calculate the average credits of all courses. |
| 8 | Find the maximum instructor salary in Computer Science. |
| 9 | Count students enrolled in each department. |
| 10 | Retrieve students and corresponding courses using INNER JOIN. |
| 11 | Retrieve all students and their corresponding courses using LEFT JOIN. |
| 12 | Find students enrolled in courses having more than ten students using a subquery. |
| 13 | Extract the enrollment year using a date function. |
| 14 | Combine instructor first and last names using CONCAT(). |
| 15 | Calculate the running total of enrollments using a window function. |
| 16 | Classify students as Senior or Junior using the CASE expression. |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| MySQL | Relational database management |
| SQL | Database creation, manipulation, and querying |
| MySQL Workbench | SQL query execution and database management |

## 📂 Project Structure

```text
SQL_Final_project/
│
├── README.md
│
└── University_Course_Management_System.sql
```

## 🚀 Installation and Execution

Follow these steps to execute the project on your local system.

**Step 1: Install MySQL**

Install MySQL Server and MySQL Workbench on your computer.

**Step 2: Open the SQL File**

Open `University_Course_Management_System.sql` in MySQL Workbench.

**Step 3: Execute the Script**

Execute the SQL script to:

- Create the database.
- Create all five tables.
- Establish primary key and foreign key relationships.
- Insert sample records.
- Prepare CRUD operation examples.
- Execute the assignment queries.

**Step 4: Verify the Database**

Use the following commands to verify the database:

```sql
SHOW DATABASES;

USE university_course_management;

SHOW TABLES;
```

**Step 5: Execute Individual Queries**

Run the required SQL queries individually to view and verify their results.

## 📌 Important Notes

- This project is developed using MySQL 8.0 or later.
- The Instructors table includes an additional Salary column because the assignment requires calculating the maximum instructor salary.
- The database contains the sample records provided in the project assignment.
- Queries requiring more than five or ten student enrollments may return empty results because the supplied sample data contains only two enrollment records.
- CRUD modification examples are commented out in the SQL file to prevent unintended changes during initial execution.

## 📚 Learning Outcomes

Through this project, the following practical skills are demonstrated:

- Understanding relational database design.
- Creating normalized database structures and table relationships.
- Writing and executing SQL queries.
- Managing records using CRUD operations.
- Retrieving information from multiple related tables.
- Applying advanced SQL functions for data analysis.
- Solving practical database problems using SQL.

## 👩‍💻 Author

**Vaidika Ghoghari**

BCA Graduate | IT Professional

- **GitHub:** [vaidika-ghoghari](https://github.com/vaidika-ghoghari)
- **LinkedIn:**[Vaidika Ghoghari](www.linkedin.com/in/vaidika-ghoghari-2196a534a)
- **Explanation video :** [Click Here]()


## ⭐ Conclusion

The University Course Management System demonstrates the practical application of SQL in designing and managing a relational database.

By implementing five interconnected tables and 16 SQL tasks, this project provides hands-on experience with database management, data manipulation, complex queries, and advanced SQL operations.

It represents an important step in developing practical database management and SQL problem-solving skills.

---

**If you find this project useful, consider giving it a ⭐ on GitHub!**
