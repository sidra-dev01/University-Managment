# University Management System

## Project Overview
The University Management System is a SQL-based database project designed to manage university information, including departments, students, instructors, courses, semesters, course offerings, enrollments, and student results.

This project uses MySQL to store, organize, and manage university data efficiently.

## Project Objectives
- To manage student and instructor records.
- To organize university departments and courses.
- To manage semesters and course offerings.
- To maintain student enrollment records.
- To store student marks and grades.
- To retrieve useful information using SQL queries.

## Database Tables
This database contains 8 tables:

1. **Departments:** Stores department information.
2. **Students:** Stores student personal and academic information.
3. **Instructors:** Stores instructor information.
4. **Courses:** Stores course details and credit hours.
5. **Semesters:** Stores semester names and academic years.
6. **Course_Offerings:** Stores courses offered by instructors in different semesters.
7. **Enrollments:** Stores student course registration records.
8. **Results:** Stores students' marks and grades.

## Database Relationships
- One Department can have many Students.
- One Department can have many Instructors.
- One Department can have many Courses.
- One Course can have many Course Offerings.
- One Instructor can teach many Course Offerings.
- One Semester can have many Course Offerings.
- One Student can have many Enrollments.
- One Course Offering can have many Enrollments.
- One Enrollment has one Result.

## SQL Concepts Practiced
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE Constraint
- INSERT INTO
- SELECT
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN Simulation using UNION
- Multiple JOINs
- GROUP BY
- HAVING
- COUNT()

## Tools and Technologies
- MySQL
- XAMPP
- phpMyAdmin
- Draw.io
## Conclusion
This project provides practical experience in database design, table relationships, data management, and SQL query writing. It demonstrates how a relational database can be used to manage university academic records.
