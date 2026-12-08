# ForensiX
### Crime Investigation & Case Intelligence System

ForensiX is a database-driven web application built for a DBMS project. It brings case records, people, locations, evidence, forensic examinations and investigation activity into one structured workspace, with SQL-based tools for finding potentially related cases.

The project was developed by a three-member team using **Python Flask, Jinja2 and MySQL 8.0**. The focus was not only to build the screens, but to apply DBMS concepts in a working application: relational modelling, constraints, transactions, stored procedures, triggers, views, indexes and audit history.

> **Project status:** Academic prototype. The screenshots show the working application interface. They do not represent a production police information system or a live multi-station deployment.

---

## What the system covers

| Area | What it does |
|---|---|
| **Case management** | Register cases, update case details, set priority and status, and search existing records. |
| **People & roles** | Link people to cases as suspects, victims, witnesses or investigators. |
| **Evidence** | Record evidence details and track its lifecycle. |
| **Chain of custody** | Keep a history of evidence transfers, handlers, timestamps and notes. |
| **Forensic records** | Link examination requests, results and conclusions to evidence. |
| **Investigation activity** | Maintain a case timeline and track assigned tasks, priorities, due dates and status. |
| **Connection Finder** | Rank potentially related cases using explainable SQL rules. |
| **Reports & analytics** | Summarise the imported Chicago crime dataset by crime type, year and selected source fields. |

## Screenshots

The screenshots below show the main screens from the project.

### Home and sign-in

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/01-home-dashboard.jpg" alt="ForensiX home dashboard" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/02-login-screen.jpg" alt="ForensiX sign-in screen" width="100%">
</p>

### Case search and records

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/03-investigation-desk.jpg" alt="Investigation Desk with case filters" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/04-case-results.jpg" alt="Case records table" width="100%">
</p>

### Case entry and details

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/07-register-case.jpg" alt="Register a new case form" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/08-case-details.jpg" alt="Case details page" width="100%">
</p>

### Analytics and case connections

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/05-analytics-overview.jpg" alt="Crime analytics overview" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/06-analytics-breakdown.jpg" alt="Crime type and yearly breakdown" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Darshpasari09/ForensiX/main/docs/screenshots/09-connection-finder.jpg" alt="Connection Finder results" width="100%">
</p>

---

## How an investigation moves through ForensiX

1. **Record the case.** An investigator creates a case with its number, title, crime type, incident date, priority and status.
2. **Add related information.** The case can be linked to an incident location, people and initial evidence.
3. **Keep the record current.** People, evidence, forensic information, digital-file metadata, timeline events and investigation tasks are stored in their own related tables.
4. **Track evidence handling.** Custody transfers are recorded with the involved users, transfer time and notes.
5. **Review possible links.** The Connection Finder returns candidate cases and a score that can be reviewed by an investigator.
6. **Use the analytics page.** Source-dataset summaries provide a broader view of the imported Chicago records.

The case record is the central point of the workflow. Related details are stored separately and brought together when the case page is displayed.

## Connection Finder

Connection Finder is a **rule-based SQL feature**, not an AI or machine-learning model. It runs a database procedure to find candidate cases and calculate a similarity score.

The current Review 2 interface uses these rules:

| Matching rule | Maximum points |
|---|---:|
| Shared incident location | 25 |
| Same crime type | 15 |
| Incident date within the selected seven-day window | 10 |
| **Maximum score** | **50** |

The score is a way to prioritise records for review. It is **not proof** that two incidents are connected. The current web score does not include suspect or evidence overlap, even though those were considered in the broader project design.

When a candidate is saved, the relationship is stored against the two case records. The application also checks for an existing pair to avoid saving the same link twice.

## Database design

The database is organised around approximately **15 relational tables**, grouped by purpose.

| Group | Tables |
|---|---|
| Cases and people | `USERS`, `CASES`, `PERSONS`, `CASE_PERSON`, `LOCATIONS`, `CASE_LOCATIONS`, `PERSON_RELATIONSHIPS` |
| Evidence and forensics | `EVIDENCE`, `EVIDENCE_CUSTODY`, `FORENSIC_TESTS`, `DIGITAL_FILES` |
| Investigation activity | `CASE_TIMELINE`, `INVESTIGATION_TASKS`, `CASE_RELATIONSHIPS` |
| Auditing | `AUDIT_LOGS` |

The schema uses primary keys, foreign keys, composite keys on junction tables, uniqueness and check constraints, and referential-integrity rules. Junction tables handle many-to-many links such as cases-to-people and cases-to-locations. Evidence has its own related custody, forensic-test and digital-file records.

### DBMS concepts applied

- **ER modelling and normalization:** entities are separated by responsibility and linked through keys.
- **Constraints and referential integrity:** the database validates relationships rather than relying only on form logic.
- **JOINs, subqueries and aggregation:** used to build case details, summaries and cross-case results.
- **Transactions and rollback:** multi-record operations are grouped so a failed step does not leave partial data behind.
- **Stored procedures:** used for transactional case creation and Connection Finder queries.
- **Triggers and audit records:** database-level history is used for important record changes.
- **Views and indexes:** used to simplify repeated reads and improve frequently used searches.

A transactional case-creation test was also used during review: a deliberately duplicated evidence code caused the operation to fail, and the related case/location/person changes were rolled back.

## Data used in analytics

The analytics module reads from a separate `CHICAGO_CRIME_DATA` source table. The project includes a downloader for the City of Chicago crime dataset:

- **Source:** [City of Chicago Data Portal — Crimes](https://data.cityofchicago.org/resource/ijzp-q8t2.json)
- **Dataset API identifier:** `ijzp-q8t2`
- **Downloader:** `data/download_crime_data.py`
- **CSV output:** `data/raw/chicago_crimes.csv`

The downloader requests records in batches and writes the source fields to CSV before they are loaded into the source table. The dashboard groups those source records by crime type and year and counts selected flags and coordinate fields.

**Important data distinction:** source-dataset rows are not the same thing as normalized application cases. A source row represents a public reported-incident record; `CASES` is the application's case-management layer. Dashboard totals describe the source data, not verified investigative outcomes. The clearly labelled `DEMO` records used in interactive demonstrations are synthetic.

---

## Application architecture

```text
Browser
HTML · CSS · JavaScript · Jinja2 templates
        |
        v
Python Flask application
Routes · validation · session handling · SQL calls
        |
        v
MySQL 8.0
Relational tables · constraints · procedures · triggers · views · indexes
```

**Main technologies**

- **Frontend:** HTML, CSS, JavaScript, Jinja2
- **Backend:** Python, Flask
- **Database:** MySQL 8.0
- **Database driver:** `mysql-connector-python`
- **Mapping:** Leaflet.js was included in the project design for location pins

---

## Team and work division

The work was divided by database domain, with each member also contributing to application development and integration.

| Team member | Main responsibility | Work areas |
|---|---|---|
| **Darsh Pasari** | Cases & People Database | `USERS`, `CASES`, `PERSONS`, `CASE_PERSON`, `LOCATIONS`, `CASE_LOCATIONS`, `PERSON_RELATIONSHIPS`; case, people and location workflows; schema design and relational queries. |
| **Advait Kumar** | Evidence & Forensics Database | `EVIDENCE`, `EVIDENCE_CUSTODY`, `FORENSIC_TESTS`, `DIGITAL_FILES`; evidence management, custody history, forensic records, triggers and transactional operations. |
| **Alvin Anil** | Query Engine & Analytics | `CASE_TIMELINE`, `INVESTIGATION_TASKS`, `CASE_RELATIONSHIPS`, `AUDIT_LOGS`; Connection Finder queries, reporting, analytics, complex joins and query optimisation. |

All three members contributed to DBMS design, SQL work, testing and application integration. The division gave each person a primary module while keeping the overall system connected.

## Development steps

The team followed a staged build so that the database and the application could be integrated incrementally.

| Stage | Work completed/planned |
|---|---|
| **1. Requirements and design** | Define the investigation workflow, identify entities and relationships, draw the ER model, plan the schema and constraints. |
| **2. Core database** | Create tables, keys, junction tables, constraints and initial sample data. |
| **3. Main modules** | Build case and people management, evidence and forensic records, and investigation activity pages. |
| **4. Integration** | Connect the Flask routes and Jinja2 screens to MySQL; bring the modules into one workflow. |
| **5. Intelligence and reporting** | Add Connection Finder, source-data analytics, queries and location-related views. |
| **6. DBMS refinement** | Add and test procedures, transactions, triggers, views and indexes. |
| **7. Testing and review** | Check relationships, test rollback behaviour, verify query results and prepare the demonstration. |

---

## Running locally

### Requirements

- Python 3.10 or later
- MySQL 8.0
- A MySQL database named `forensix`

### 1. Clone the repository

```bash
git clone https://github.com/Darshpasari09/ForensiX.git
cd ForensiX
```

### 2. Install Python dependencies

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS / Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Create the database and tables

Create the database in MySQL:

```sql
CREATE DATABASE forensix;
```

Then run the schema files in order:

```text
sql/01_schema.sql
sql/02_source_data.sql
```

`01_schema.sql` creates the application tables. `02_source_data.sql` creates the `CHICAGO_CRIME_DATA` source table.

### 4. Set environment variables

The app reads its database configuration and Flask secret from environment variables. Do not commit real passwords or secret keys.

Windows PowerShell:

```powershell
$env:MYSQL_HOST = "localhost"
$env:MYSQL_PORT = "3306"
$env:MYSQL_USER = "root"
$env:MYSQL_PASSWORD = "your_mysql_password"
$env:MYSQL_DATABASE = "forensix"
$env:FLASK_SECRET_KEY = "replace_with_a_long_random_secret"
```

macOS / Linux:

```bash
export MYSQL_HOST="localhost"
export MYSQL_PORT="3306"
export MYSQL_USER="root"
export MYSQL_PASSWORD="your_mysql_password"
export MYSQL_DATABASE="forensix"
export FLASK_SECRET_KEY="replace_with_a_long_random_secret"
```

For a hosted MySQL connection, `MYSQL_SSL_CA` can be set to a CA certificate path to enable certificate verification.

### 5. Create an application account

Create an administrator account:

```bash
python create_admin.py
```

Additional role-based users can be created with:

```bash
python create_user.py
```

Available roles are `ADMIN`, `INVESTIGATOR`, `FORENSIC_ANALYST` and `VIEWER`.

### 6. Start ForensiX

```bash
python run.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

### Database setup note

The application calls the MySQL procedures `sp_create_case_transactional` and `sp_find_case_connections`. The review environment also uses supporting triggers, views and indexes. Make sure the matching SQL routines and database objects are installed in your MySQL instance before testing those workflows. The repository's `sql` folder currently contains the table schemas; keep the procedure and trigger definitions versioned with the project when preparing a fresh setup.

### Optional: download the source dataset

```bash
python data/download_crime_data.py
```

The script downloads the Chicago source records in batches and writes `data/raw/chicago_crimes.csv`. Load the CSV into `CHICAGO_CRIME_DATA` before using the analytics page with the full source dataset.

---

## Security and project scope

The prototype includes password hashing, session-based sign-in, role checks on selected actions, CSRF protection, parameterized database queries and environment-based secrets. MySQL TLS certificate verification can be configured with `MYSQL_SSL_CA`.

This is an academic project, not a production system. Before real operational use, it would need a full security review, verified authorization on every route, production deployment configuration, reliable backup and recovery, and testing with concurrent users. Shared access across multiple police stations and a centrally hosted multi-station environment are future deployment work, not a claim about the current local prototype.

Use only synthetic records for demonstrations. Do not upload real personal, victim, suspect or investigative information to this public repository.

---

## Repository structure

```text
ForensiX/
├── app/
│   ├── routes/
│   │   ├── analytics.py
│   │   ├── auth.py
│   │   ├── investigation.py
│   │   └── new_case.py
│   ├── static/
│   │   ├── css/
│   │   └── images/
│   ├── templates/
│   ├── config.py
│   ├── database.py
│   └── permissions.py
├── data/
│   ├── download_crime_data.py
│   ├── check_csv.py
│   ├── count_rows.py
│   └── make_test_csv.py
├── sql/
│   ├── 01_schema.sql
│   ├── 02_source_data.sql
│   ├── ER_Diagram.pdf
│   └── ER_Diagram.png
├── create_admin.py
├── create_user.py
├── requirements.txt
└── run.py
```

---

## Team

**ForensiX — Crime Investigation & Case Intelligence System**  
DBMS Project · Python Flask · MySQL 8.0

- Darsh Pasari
- Advait Kumar
- Alvin Anil
