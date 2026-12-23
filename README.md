# UniversityDB

A MySQL script that builds a small university database and practises CRUD operations, joins, subqueries, aggregate functions and window functions.

## Requirements

- MySQL 8.0 or later (the running total uses a window function)
- MySQL Workbench or the `mysql` command-line client

## How to run

Save the script as `university_db.sql`, then run:

```bash
mysql -u root -p < university_db.sql
```

In MySQL Workbench, open the file and execute the whole script.

To run it again, first remove the old database. This deletes all of its data.

```sql
DROP DATABASE IF EXISTS UniversityDB;
```

## Tables

| Table | Primary key | Other columns | Foreign keys |
|---|---|---|---|
| `Departments` | `DepartmentID` | `DepartmentName` | none |
| `Students` | `StudentID` | `FirstName`, `LastName`, `Email`, `BirthDate`, `EnrollmentDate` | none |
| `Courses` | `CourseID` | `CourseName`, `Credits` | `DepartmentID` → `Departments` |
| `Instructors` | `InstructorID` | `FirstName`, `LastName`, `Email`, `Salary` | `DepartmentID` → `Departments` |
| `Enrollments` | `EnrollmentID` | `EnrollmentDate` | `StudentID` → `Students`, `CourseID` → `Courses` |

`Enrollments` links students to courses, giving a many-to-many relationship.

## Sample data

Each table starts with two rows. The script then inserts, reads, updates and deletes a third row in every table, so two rows per table remain.

## Queries and expected results

| # | Query | Result with the sample data |
|---|---|---|
| 1 | Students enrolled after 31 Dec 2022 | No rows |
| 2 | Mathematics courses (limit 5) | Data Structures |
| 3 | Courses with more than 5 students | No rows |
| 4 | Students taking both Introduction to SQL and Data Structures | No rows |
| 5 | Students taking either course | John Doe, Jane Smith |
| 6 | Average course credits | 3.5 |
| 7 | Highest Computer Science instructor salary | 75000.00 |
| 8 | Student count per department | Computer Science 1, Mathematics 1 |
| 9 | `INNER JOIN` of students and courses | 2 rows |
| 10 | `LEFT JOIN` of students and courses | 2 rows |
| 11 | Students in courses with more than 10 students | No rows |
| 12 | Enrollment year of each student | John 2022, Jane 2021 |
| 13 | Instructor full names | Alice Johnson, Bob Lee |
| 14 | Running total of enrollments by date | 1, then 2 |
| 15 | Senior or Junior status | Depends on the run date |

Queries that return no rows are expected, because the sample data is too small to meet their conditions.

For query 15, a student is `Senior` after at least 5 full years since enrollment. As of December 2026, Jane is `Senior` and John is `Junior`.

The column `RunningTotalStudents` in query 14 counts enrollments, so a student taking two courses is counted twice.

## Concepts covered

- DDL: `CREATE DATABASE`, `CREATE TABLE`, constraints
- DML: `INSERT`, `UPDATE`, `DELETE`
- `SELECT` with `WHERE`, `DISTINCT`, `LIMIT`, `GROUP BY`, `HAVING`
- `INNER JOIN`, `LEFT JOIN` and subqueries
- `COUNT`, `AVG`, `MAX`, `SUM() OVER`
- `YEAR`, `CONCAT`, `TIMESTAMPDIFF`, `CASE`

## Author

Shreeji Patel, B.Tech (AI and ML), GLS University
