# C4 Level 4: Code, HR sample schema (core data model)

This diagram shows the tables of the HR sample schema from `DATA BASE/HR.sql`, their main
columns and the relations between them. It is for developers and learners. No row values are shown.

```mermaid
classDiagram
    class regions {
        +int region_id
        +string region_name
    }
    class countries {
        +char2 country_id
        +string country_name
        +int region_id
    }
    class locations {
        +int location_id
        +string street_address
        +string postal_code
        +string city
        +string state_province
        +char2 country_id
    }
    class departments {
        +int department_id
        +string department_name
        +int manager_id
        +int location_id
    }
    class jobs {
        +int job_id
        +string job_title
        +decimal min_salary
        +decimal max_salary
    }
    class employees {
        +int employee_id
        +string first_name
        +string last_name
        +string email
        +string phone_number
        +date hire_date
        +int job_id
        +decimal salary
        +decimal commission_pct
        +int manager_id
        +int department_id
    }
    class job_history {
        +int employee_id
        +date start_date
        +date end_date
        +int job_id
        +int department_id
    }
    regions "1" --> "*" countries : groups
    countries "1" --> "*" locations : located in
    locations "1" --> "*" departments : hosts
    departments "1" --> "*" employees : employs
    jobs "1" --> "*" employees : titles
    employees "0..1" --> "*" employees : manages
    employees "0..1" --> "*" departments : manages
    employees "1" --> "*" job_history : has history
    jobs "1" --> "*" job_history : used in
    departments "1" --> "*" job_history : used in
```

## Keys and constraints

| Table | Primary key | Foreign keys | Other constraints |
|-------|-------------|--------------|-------------------|
| `regions` | `region_id` | none | `region_name` not null |
| `countries` | `country_id` | `region_id` to `regions` | `country_name` not null |
| `locations` | `location_id` | `country_id` to `countries` | `city` not null |
| `departments` | `department_id` | `location_id` to `locations`; `manager_id` to `employees` (added by `ALTER TABLE`, constraint `fk_manager`) | `department_name` not null |
| `jobs` | `job_id` | none | `job_title` not null |
| `employees` | `employee_id` | `job_id` to `jobs`; `manager_id` to `employees`; `department_id` to `departments` | `email` unique and not null; `last_name` and `hire_date` not null |
| `job_history` | `employee_id` + `start_date` (composite) | `employee_id` to `employees`; `job_id` to `jobs`; `department_id` to `departments` | `start_date` not null |

## Notes on the model

- `departments.manager_id` is added after `employees` exists, so the two tables refer to each other.
- Foreign keys carry no `ON DELETE` rule, so the database default applies (inferred).
- The script loads 50 employees with ids 1 to 50, and rows for regions, countries, locations, jobs,
  departments and job history (see [C4 Level 2](02-container.md)).

**Evidence:** `DATA BASE/HR.sql`
