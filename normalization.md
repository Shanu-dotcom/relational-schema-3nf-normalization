# Normalization Notes (1NF, 2NF and 3NF)

## First Normal Form (1NF)
Every table has a primary key. Each column stores a single value; repeating course or student lists are not stored in one field. A student's many course registrations are represented as separate rows in `enrollments`.

## Second Normal Form (2NF)
The `enrollments` table has a composite primary key (`student_id`, `section_id`). Its non-key attributes (`enrolled_on`, `status`, `grade`) describe the complete student-section relationship, not only one part of the key. Other tables use single-column primary keys, so partial-key dependencies do not arise there.

## Third Normal Form (3NF)
Non-key attributes depend on the key, the whole key, and nothing but the key:
- Department details are stored once in `departments`, not repeated in each course.
- Student contact details are separated into the one-to-one `student_profiles` table.
- Instructor details are stored once in `instructors`.
- Course details are stored in `courses`; term/section-specific details are stored in `course_sections`.
- Student-to-section registration attributes are stored in the junction table `enrollments`.

This avoids common update, insertion and deletion anomalies. The schema also uses foreign keys and constraints to protect referential integrity.
