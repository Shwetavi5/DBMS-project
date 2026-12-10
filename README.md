# COVID-19 Contact Tracing Database

![SQL](https://img.shields.io/badge/SQL-4479A1?logo=databricks&logoColor=white) ![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white) ![Database Design](https://img.shields.io/badge/Database%20Design-ER%20Modeling-6E40C9)

A relational database designed and built for **COVID-19 contact tracing**: it stores users, GPS location pings, lab tests and travel history, then uses SQL views, a stored procedure and analytical queries to find people who were near infected users and alert them by risk level.

Built as a team project for DATA 225 (Database Systems for Analytics) at San José State University.

## Objectives

- Trace users who shared a GPS location with an infected person
- Keep records of tests and results from multiple labs
- Notify users and health administrators about infection risk
- Track infection status, immunity status and travel history

## Database design

Designed **top-down**: conceptual model (entities and relationships) → logical model (attributes, primary/foreign keys, cardinalities) → relational schema, implemented in **Google BigQuery** for its scalability and analytical performance.

| Table | Purpose |
|---|---|
| `APP_USER` | App account: name, phone |
| `USER` | Health profile: gender, DOB, infection status, zip code, immunity-compromised flag |
| `ADDRESS` | Zip code → city, state |
| `GPS_LOCATION` | Location pings: latitude, longitude, timestamp |
| `TRACKER` | Links users to GPS locations (who was where) |
| `TRAVEL_HISTORY` | Countries a user travelled to |
| `LAB` | Testing labs and their zip codes |
| `TEST` | Test date, type, result, user and lab |
| `NOTIFICATION` | Infection-risk alerts sent to users |
| `HEALTH_TRACK_ADMIN` | Health officials and their registered region |

## SQL highlights

- **`TRACING_VIEW`**: finds non-infected users whose GPS location matches an infected user's, using joins and a subquery, so admins know whom to notify
- **`USERDATA`** view: each user's tests, lab, state and a readable Positive/Negative result
- **`TRAVELLED_INFECTED_USER_VIEW`**: travel history of infected users
- **`GetCovidCases`** stored procedure: number of infected users in a given state
- **Risk alerts** with `CASE WHEN`: classify users as high, moderate or low risk from infection status and immunity
- Aggregations with `GROUP BY` / `HAVING` (e.g. labs running more than one test)
- Full **CRUD testing** (create, read, update, delete) to validate the schema

## Data integrity and access

- **Integrity:** required fields such as IDs, date of birth, infection status, zip code, test date and test result are declared `NOT NULL`, and strict types (`INT64`, `BOOL`, `DATE`) reject bad values. Relationships between tables (`USER_ID`, `LAB_ID`, `GPS_LOC`, `ZIPCODE`) are defined in the ER model and used in every join. BigQuery does not enforce primary or foreign keys, so one-to-many rules are checked with queries instead.
- **Controlled access:** views expose only the fields each task needs. `USERDATA` shows a user's tests, lab, state and result, and hides phone, date of birth, password and GPS data. `TRACING_VIEW` returns only the name, phone and living status that admins need to notify exposed users. The `GetCovidCases` procedure returns a count per state, not individual records.
- **Testing:** `testing_query_statements.sql` runs create, read, update and delete operations, confirms that wrong data types, wrong column counts and badly formatted dates are rejected, and checks one-to-many business rules (one user can take many tests and have many tracker records, and one zip code can cover many users).

## Repository contents

| File | Description |
|---|---|
| [`create_statements.sql`](create_statements.sql) | DDL: table definitions |
| [`insert_statements.sql`](insert_statements.sql) | Sample data |
| [`Query_statements.sql`](Query_statements.sql) | Views, stored procedure and analytical queries |
| [`testing_query_statements.sql`](testing_query_statements.sql) | CRUD test queries |
| [`CT_DBMS.pdf`](CT_DBMS.pdf) | Project report with ER diagrams and schema |
| [`CT_Final_Presentation.pdf`](CT_Final_Presentation.pdf) | Final presentation |

## How to run

1. Create a dataset named `CONTACT_TRACER` in a BigQuery project.
2. Run `create_statements.sql`, then `insert_statements.sql`.
3. Run the queries in `Query_statements.sql` and `testing_query_statements.sql`.

## Future work

- Generalize the schema for tracing other infectious diseases
- Add user symptom surveys to improve risk scoring
- Hash stored passwords and mask phone numbers and GPS coordinates
- Add role-based permissions (BigQuery IAM) so app users and health administrators see different data

## Team

Shwetarani · Samhitha Upadhyaya · Mohini Patil

## Skills demonstrated

Relational database design · ER and logical modeling · SQL (DDL, DML, joins, subqueries, views, stored procedures) · BigQuery
