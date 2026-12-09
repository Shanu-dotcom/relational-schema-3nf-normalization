# Relational Schema Modeling & 3NF Normalization

A PostgreSQL sample project prepared from the visible RabTech Academy Task 03 screenshot.

## Task requirements visible in the screenshot
- ER diagram with at least 6 related tables.
- Include 1:1, 1:N and N:M relationships.
- DDL using `CREATE TABLE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK` and `NOT NULL`.
- Multi-row seed data in all tables.
- Verify referential integrity with cascading deletes/updates.
- Expected proof: ER diagram image, `schema.sql`, and `seed_data.sql`.

## Model selected
The screenshot's detailed description is truncated, so this package uses a clearly stated sample domain: a college course-registration database. It contains seven tables:
`departments`, `students`, `student_profiles`, `instructors`, `courses`, `course_sections`, and `enrollments`.

Relationships:
- Student to Student Profile: 1:1
- Department to Courses: 1:N
- Course to Course Sections: 1:N
- Instructor to Course Sections: 1:N
- Students to Course Sections: N:M through Enrollments

## Files
- `diagrams/ER_Diagram.png` — ER diagram image
- `diagrams/ER_Diagram.mmd` — editable Mermaid diagram source
- `sql/schema.sql` — table definitions, keys, checks and cascading actions
- `sql/seed_data.sql` — realistic multi-row sample data in every table
- `sql/verification.sql` — queries and rollback-safe cascade verification
- `docs/normalization.md` — 1NF, 2NF and 3NF explanation

## Run with PostgreSQL
From this project directory:

```bash
psql -d your_database -f sql/schema.sql
psql -d your_database -f sql/seed_data.sql
psql -d your_database -f sql/verification.sql
```

The verification script runs its destructive cascade demonstration inside a transaction and rolls it back.

## Scope note
Only the Task 03 screenshot was supplied; the task's full paragraph is truncated and no separate PDF was visible. This is a complete sample implementation matching the requirements visible in the screenshot, not a claim that the unseen brief specified a college-registration domain.
