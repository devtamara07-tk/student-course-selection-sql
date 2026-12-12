# Student Course Selection System (SQL)

A small command-line system for managing students, courses and course enrollment, built with Python and SQLite as a class project (簡易學生選課系統). Developed in Google Colab.

## Presentation

[Project presentation (PowerPoint)](SQL_Student%20Course%20Selection.pptx)

## Features

- Add students and courses, with IDs generated automatically (student IDs like 202603001, course codes like 001)
- Enroll a student in a course, change an enrollment, or drop a course
- Look up enrollments by student ID or by course code
- Soft delete: records are marked inactive (is_active = 0) instead of being erased, so history is kept
- Input checks: enrolling in a course that does not exist or is inactive is blocked with a clear error
- Reports that stay aligned in the terminal even with Chinese names
- One key to reset the database, and one to load random test data (10 students, 5 courses, 2 courses per student)

## Database

Three tables: students, courses and course_select. The last one links students to courses with primary and foreign keys. The sample data is made up for testing.

## Run it

```
python code_01.py
```

The menu is in Traditional Chinese.

## What I learned

- Use MAX() for IDs, not COUNT(). Soft-deleted rows were hidden, so COUNT() produced duplicate IDs and crashed the system.
- Soft delete beats DELETE. Marking a row inactive keeps the history and keeps the foreign keys intact.
- Primary and foreign keys matter. Good key design makes the whole system sturdy.
- Chinese text needs custom alignment. Chinese characters take two columns in the terminal, so I wrote a _pad() function to keep the report straight.
