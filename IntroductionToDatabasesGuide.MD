## **Introduction to Databases, SQL, Data Analytics, and Data Engineering.**



**Class Case Study.**

Imagine a medical centre that serves hundreds of patients every day. What types of data would you expect it to collect and store?

For some of our class demonstrations and assignments, we will use Green Valley Medical Centre as a practical case study. The medical centre provides outpatient, emergency, diagnostic, pharmacy, laboratory, and short-stay inpatient services. Its goal is to use data to improve patient care, increase bed capacity, reduce waiting times, and make better operational decisions.

Green Valley Medical Centre provides:

* Outpatient services
* Diagnostic services
* Emergency services
* Short-stay inpatient services
* Pharmacy services
* Laboratory services

The medical centre is experiencing several operational challenges:

* Long patient waiting times
* Congestion during registration
* Delayed consultations
* Limited inpatient beds
* Slow diagnostic results
* Delayed patient discharge
* High staff workload
* Incomplete and fragmented data

The organisation wants to use data, databases, SQL, dashboards, and digital systems to improve its services.

---

### 1. Learning Objectives

By the end of the class, students should be able to:

1. Explain what data is.
2. Explain what a database is.
3. Differentiate between a database and a database management system.
4. Identify different types of databases.
5. Create a simple relational database.
6. Create tables using SQL.
7. insert, retrieve, update, and delete data.
8. Understand common SQL commands.
9. Identify common database data types.
10. Connect a database to Power BI.
11. Explain the difference between data analytics, data science, and data engineering.
12. Understand how organisations use data to make operational decisions.

---

### 2. Suggested Class Flow

#### Part One: Foundations

* What is data?
* What is a database?
* What is a database management system?
* Why do organisations need databases?

#### Part Two: Database Design

* Tables, rows, and columns
* Primary keys and foreign keys
* Relationships between tables
* Data types
* Database constraints

#### Part Three: SQL

* Creating a database
* Creating tables
* Inserting data
* Retrieving data
* Filtering and sorting
* Updating and deleting data
* Joining related tables
* Grouping and aggregating data

#### Part Four: Power BI

* Connecting Power BI to PostgreSQL
* Import mode versus DirectQuery
* Loading tables
* Creating relationships
* Creating basic visuals

#### Part Five: Career Pathways

* Data analytics
* Data science
* Data engineering
* What students will learn at LuxDevHQ
* What to expect during the August Bootcamp

---

### 3. What Is Data?

Data refers to raw facts, observations, measurements, or records collected about people, objects, activities, or events.

Examples of data include:

* Patient name
* Patient age
* Arrival time
* Registration time
* Diagnosis
* Consultation date
* Bed number
* Payment amount
* Doctor assigned
* Laboratory result
* Discharge date

A single value may not provide much meaning on its own.

For example:

```text
45
```

The value becomes more useful when we add context:

```text
Patient waiting time: 45 minutes
```

### Types of Data

#### Quantitative Data

Quantitative data can be measured numerically.

Examples:

* Patient age
* Waiting time
* Number of available beds
* Treatment cost
* Number of admissions
* Number of cancelled appointments

#### Qualitative Data

Qualitative data describes characteristics, labels, or categories.

Examples:

* Patient gender
* Diagnosis
* Department name
* Patient feedback
* Payment method
* Complaint category

#### Structured Data

Structured data follows a clearly defined format and is normally stored in rows and columns.

Example:

| patient_id | patient_name | age | arrival_time |
| ---------- | ------------ | --: | ------------ |
| 1          | John Kamau   |  35 | 08:15        |
| 2          | Mary Wanjiku |  42 | 08:35        |

### Semi-Structured Data

Semi-structured data does not always appear in tables, but it contains labels or identifiable elements.

Examples:

* JSON
* XML
* System logs
* API responses
* Email metadata

Example JSON:

```json
{
  "patient_id": 1,
  "patient_name": "John Kamau",
  "waiting_time_minutes": 45
}
```

#### Unstructured Data

Unstructured data does not follow a predefined tabular structure.

Examples:

* Medical images
* Scanned documents
* Doctor’s written notes
* Audio recordings
* Videos
* Patient feedback paragraphs

---

# 4. Data Versus Information

Data consists of raw facts.

Information is produced when data is processed, organised, analysed, and given meaning.

Example of data:

```text
Patient 1 waited 20 minutes.
Patient 2 waited 45 minutes.
Patient 3 waited 70 minutes.
```

Example of information:

```text
The average waiting time for the three patients was 45 minutes.
```

Example of an insight:

```text
Patients arriving between 8:00 AM and 10:00 AM experience the longest waiting times.
```

Example of a decision:

```text
Green Valley Medical Centre should assign an additional clinician during the morning peak period.
```

The progression is:

```text
Data → Information → Insight → Decision → Action
```

---

# 5. What Is a Database?

A database is an organised collection of related data stored in a way that makes it easier to access, manage, update, and analyse.

A hospital database may store information about:

* Patients
* Doctors
* Departments
* Appointments
* Admissions
* Beds
* Diagnoses
* Prescriptions
* Payments
* Laboratory tests
* Discharges

Without a database, the medical centre may depend on separate Excel files, paper records, notebooks, or disconnected systems.

This can create problems such as:

* Duplicate patient records
* Missing information
* Conflicting values
* Slow reporting
* Poor security
* Difficult collaboration
* Limited historical analysis

---

# 6. What Is a Database Management System?

A Database Management System, commonly called a DBMS, is software used to create, store, organise, secure, retrieve, and manage data in a database.

Examples include:

* PostgreSQL
* MySQL
* Microsoft SQL Server
* Oracle Database
* SQLite
* MariaDB
* MongoDB

A database is the organised data.

A DBMS is the software used to manage that data.

For example:

* **Database:** Green Valley Medical Centre database
* **DBMS:** PostgreSQL

---

# 7. Why Organisations Use Databases

Databases help organisations:

* Store large amounts of data
* Retrieve information quickly
* Reduce unnecessary duplication
* Apply security controls
* Maintain data consistency
* Support multiple users
* Produce reports
* Integrate different systems
* Track historical changes
* Support dashboards and analytics

At Green Valley Medical Centre, a database could help management answer questions such as:

* How many patients visited today?
* What is the average patient waiting time?
* Which department has the longest waiting time?
* Which doctors handled the most patients?
* How many beds are currently occupied?
* What percentage of beds are available?
* Which patients are waiting for admission?
* What is the average length of stay?
* Which appointments were cancelled?
* What are the most common patient complaints?

---

# 8. Database Terminology

## Table

A table stores information about one subject or entity.

Examples:

* patients
* doctors
* appointments
* departments
* admissions
* beds

## Row

A row represents one complete record.

For example, one row in the patients table represents one patient.

## Column

A column represents one attribute or characteristic.

Examples:

* patient_id
* first_name
* date_of_birth
* phone_number

## Primary Key

A primary key uniquely identifies each record in a table.

Example:

```sql
patient_id
```

No two patients should have the same patient ID.

## Foreign Key

A foreign key connects one table to another.

For example, the `patient_id` column in the appointments table can reference the `patient_id` column in the patients table.

## Schema

A schema is a logical container used to organise database objects such as tables and views.

Example:

```sql
CREATE SCHEMA green_valley;
```

---

# 9. Database Relationships

## One-to-One Relationship

One record in Table A relates to one record in Table B.

Example:

* One patient may have one active medical insurance profile.

## One-to-Many Relationship

One record in Table A relates to several records in Table B.

Example:

* One patient can have many appointments.
* One doctor can attend to many patients.
* One department can have many doctors.

## Many-to-Many Relationship

Many records in Table A relate to many records in Table B.

Example:

* Many doctors can treat many patients.

A junction table can be used to manage this relationship.

---

# 10. Different Types of Databases

## Relational Databases

Relational databases store data in tables consisting of rows and columns.

Examples:

* PostgreSQL
* MySQL
* SQL Server
* Oracle
* MariaDB

Relational databases are appropriate when:

* Data has clear relationships
* Accuracy and consistency are important
* Transactions must be reliable
* SQL queries are required

Green Valley Medical Centre could use a relational database to store patients, appointments, admissions, beds, and payments.

## Document Databases

Document databases store data in document formats such as JSON.

Examples:

* MongoDB
* CouchDB
* Amazon DocumentDB

They may be useful for:

* Flexible patient forms
* Clinical notes
* Application content
* Rapidly changing data structures

## Key-Value Databases

Key-value databases store data as a unique key and its associated value.

Examples:

* Redis
* Amazon DynamoDB

They may be used for:

* User sessions
* Temporary application data
* Caching
* Real-time queue status

## Column-Family Databases

Column-family databases store information by columns rather than traditional rows.

Examples:

* Apache Cassandra
* HBase

They are useful for:

* Large-scale distributed systems
* High-volume event data
* Systems that require fast writes

## Graph Databases

Graph databases store data as nodes and relationships.

Examples:

* Neo4j
* Amazon Neptune

They may be useful for:

* Disease relationship analysis
* Referral networks
* Fraud detection
* Social networks
* Supply-chain relationships

## Time-Series Databases

Time-series databases are designed for data collected over time.

Examples:

* InfluxDB
* TimescaleDB
* Prometheus

They can store:

* Patient arrivals by minute
* Bed occupancy over time
* Medical equipment readings
* Application performance metrics
* Temperature and sensor readings

---

# 11. SQL Versus NoSQL Databases

## SQL Databases

SQL databases normally:

* Store data in tables
* Use predefined schemas
* Support relationships
* Use SQL
* Support strong transactional consistency

Examples:

* PostgreSQL
* MySQL
* SQL Server

## NoSQL Databases

NoSQL databases may:

* Store documents, graphs, key-value pairs, or column families
* Support flexible schemas
* Scale across many machines
* Handle rapidly changing data structures

Examples:

* MongoDB
* Redis
* Cassandra
* Neo4j

SQL and NoSQL are not necessarily competitors. Modern systems frequently use different databases for different workloads.

---

# 12. Common Database Data Types

A data type defines the kind of value that can be stored in a column.

## Integer Types

Used for whole numbers.

```sql
INTEGER
SMALLINT
BIGINT
```

Examples:

* Patient age
* Number of beds
* Quantity of medicine
* Waiting time in minutes

## Decimal Types

Used for values that may contain decimal places.

```sql
NUMERIC
DECIMAL
REAL
DOUBLE PRECISION
```

Examples:

* Treatment cost
* Insurance payment
* Patient weight
* Medication dosage

For financial values, `NUMERIC` or `DECIMAL` is normally preferred.

```sql
treatment_cost NUMERIC(10, 2)
```

## Character Types

Used for text.

```sql
CHAR
VARCHAR
TEXT
```

Examples:

* Patient name
* Phone number
* Diagnosis
* Department name

```sql
patient_name VARCHAR(100)
```

## Date and Time Types

Used for dates and timestamps.

```sql
DATE
TIME
TIMESTAMP
TIMESTAMPTZ
INTERVAL
```

Examples:

* Date of birth
* Appointment date
* Arrival time
* Consultation start time
* Discharge time

## Boolean Type

Used for true-or-false values.

```sql
BOOLEAN
```

Examples:

* Was the appointment cancelled?
* Is the bed occupied?
* Has the patient been discharged?
* Does the patient have insurance?

## JSON Types

PostgreSQL supports:

```sql
JSON
JSONB
```

These can store flexible document-like information.

Example:

```json
{
  "blood_pressure": "120/80",
  "temperature": 36.8,
  "symptoms": ["headache", "fatigue"]
}
```

## Binary Types

Binary types store files or binary data.

In PostgreSQL:

```sql
BYTEA
```

However, large medical files are often stored in dedicated object storage, while the database stores the file location and metadata.

---

# 13. Database Constraints

Constraints are rules applied to database columns.

## NOT NULL

Prevents a column from having an empty value.

```sql
patient_name VARCHAR(100) NOT NULL
```

## UNIQUE

Prevents duplicate values.

```sql
email VARCHAR(150) UNIQUE
```

## PRIMARY KEY

Uniquely identifies each record.

```sql
patient_id SERIAL PRIMARY KEY
```

## FOREIGN KEY

Creates a relationship with another table.

```sql
patient_id INTEGER REFERENCES patients(patient_id)
```

## CHECK

Ensures that data follows a defined rule.

```sql
age INTEGER CHECK (age >= 0 AND age <= 120)
```

## DEFAULT

Provides a default value.

```sql
is_active BOOLEAN DEFAULT TRUE
```

---

# 14. Creating the Green Valley Database

The following examples use PostgreSQL.

## Create the Database

```sql
CREATE DATABASE green_valley_medical_centre;
```

After creating the database, connect to it using PostgreSQL or DBeaver.

## Create a Schema

```sql
CREATE SCHEMA green_valley;
```

## Set the Search Path

```sql
SET search_path TO green_valley;
```

---

# 15. Creating the First Tables

## Departments Table

```sql
CREATE TABLE departments (
    department_id SERIAL PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    location VARCHAR(100)
);
```

## Patients Table

```sql
CREATE TABLE patients (
    patient_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    gender VARCHAR(20),
    date_of_birth DATE,
    phone_number VARCHAR(20),
    email VARCHAR(150) UNIQUE,
    insurance_provider VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Doctors Table

```sql
CREATE TABLE doctors (
    doctor_id SERIAL PRIMARY KEY,
    doctor_name VARCHAR(100) NOT NULL,
    specialization VARCHAR(100),
    department_id INTEGER REFERENCES departments(department_id),
    employment_status VARCHAR(30) DEFAULT 'Active'
);
```

## Appointments Table

```sql
CREATE TABLE appointments (
    appointment_id SERIAL PRIMARY KEY,
    patient_id INTEGER NOT NULL REFERENCES patients(patient_id),
    doctor_id INTEGER REFERENCES doctors(doctor_id),
    department_id INTEGER REFERENCES departments(department_id),
    appointment_date DATE NOT NULL,
    arrival_time TIMESTAMP,
    registration_time TIMESTAMP,
    consultation_start_time TIMESTAMP,
    consultation_end_time TIMESTAMP,
    appointment_status VARCHAR(30) DEFAULT 'Scheduled',
    complaint TEXT
);
```

## Beds Table

```sql
CREATE TABLE beds (
    bed_id SERIAL PRIMARY KEY,
    bed_number VARCHAR(20) NOT NULL UNIQUE,
    ward_name VARCHAR(100) NOT NULL,
    bed_status VARCHAR(30) DEFAULT 'Available',
    is_staffed BOOLEAN DEFAULT TRUE
);
```

## Admissions Table

```sql
CREATE TABLE admissions (
    admission_id SERIAL PRIMARY KEY,
    patient_id INTEGER NOT NULL REFERENCES patients(patient_id),
    bed_id INTEGER REFERENCES beds(bed_id),
    admission_time TIMESTAMP NOT NULL,
    discharge_time TIMESTAMP,
    admission_reason TEXT,
    admission_status VARCHAR(30) DEFAULT 'Admitted'
);
```

---

# 16. SQL Categories

## Data Definition Language

DDL is used to create and modify database structures.

Common commands:

```sql
CREATE
ALTER
DROP
TRUNCATE
```

Example:

```sql
ALTER TABLE patients
ADD COLUMN county VARCHAR(100);
```

## Data Manipulation Language

DML is used to insert, update, and delete records.

Common commands:

```sql
INSERT
UPDATE
DELETE
```

## Data Query Language

DQL is primarily used to retrieve data.

```sql
SELECT
```

## Data Control Language

DCL controls database access.

```sql
GRANT
REVOKE
```

## Transaction Control Language

TCL manages database transactions.

```sql
COMMIT
ROLLBACK
SAVEPOINT
```

---

# 17. Inserting Data

## Insert Departments

```sql
INSERT INTO departments (department_name, location)
VALUES
    ('Outpatient', 'Ground Floor'),
    ('Emergency', 'Ground Floor'),
    ('Laboratory', 'First Floor'),
    ('Inpatient', 'Second Floor');
```

## Insert Patients

```sql
INSERT INTO patients (
    first_name,
    last_name,
    gender,
    date_of_birth,
    phone_number,
    insurance_provider
)
VALUES
    ('John', 'Kamau', 'Male', '1990-05-12', '0711111111', 'NHIF'),
    ('Mary', 'Wanjiku', 'Female', '1988-09-20', '0722222222', 'Jubilee'),
    ('Peter', 'Otieno', 'Male', '1975-03-08', '0733333333', NULL),
    ('Amina', 'Hassan', 'Female', '1997-11-15', '0744444444', 'Britam');
```

## Insert Doctors

```sql
INSERT INTO doctors (
    doctor_name,
    specialization,
    department_id
)
VALUES
    ('Dr. Jane Mwangi', 'General Medicine', 1),
    ('Dr. David Ochieng', 'Emergency Medicine', 2),
    ('Dr. Lucy Njeri', 'Internal Medicine', 4);
```

## Insert Beds

```sql
INSERT INTO beds (
    bed_number,
    ward_name,
    bed_status,
    is_staffed
)
VALUES
    ('B001', 'General Ward', 'Occupied', TRUE),
    ('B002', 'General Ward', 'Available', TRUE),
    ('B003', 'General Ward', 'Available', FALSE),
    ('B004', 'Observation Ward', 'Occupied', TRUE);
```

---

# 18. Retrieving Data Using SELECT

## Select All Columns

```sql
SELECT *
FROM patients;
```

## Select Specific Columns

```sql
SELECT
    patient_id,
    first_name,
    last_name,
    phone_number
FROM patients;
```

## Rename Columns Using Aliases

```sql
SELECT
    patient_id AS id,
    first_name || ' ' || last_name AS patient_name
FROM patients;
```

---

# 19. Filtering Data

## WHERE

```sql
SELECT *
FROM patients
WHERE gender = 'Female';
```

## AND

```sql
SELECT *
FROM beds
WHERE bed_status = 'Available'
  AND is_staffed = TRUE;
```

This is important because a physical bed should not be considered operational when it does not have the required staff.

## OR

```sql
SELECT *
FROM departments
WHERE department_name = 'Emergency'
   OR department_name = 'Outpatient';
```

## IN

```sql
SELECT *
FROM departments
WHERE department_name IN ('Emergency', 'Outpatient', 'Laboratory');
```

## BETWEEN

```sql
SELECT *
FROM appointments
WHERE appointment_date BETWEEN '2026-07-01' AND '2026-07-31';
```

## LIKE

```sql
SELECT *
FROM patients
WHERE first_name LIKE 'M%';
```

## IS NULL

```sql
SELECT *
FROM patients
WHERE insurance_provider IS NULL;
```

---

# 20. Sorting and Limiting Results

## ORDER BY

```sql
SELECT *
FROM patients
ORDER BY created_at DESC;
```

## LIMIT

```sql
SELECT *
FROM patients
ORDER BY created_at DESC
LIMIT 5;
```

---

# 21. Updating Records

```sql
UPDATE beds
SET bed_status = 'Occupied'
WHERE bed_number = 'B002';
```

Always include a `WHERE` condition unless every row should be updated.

Incorrect:

```sql
UPDATE beds
SET bed_status = 'Occupied';
```

This would update all beds.

---

# 22. Deleting Records

```sql
DELETE FROM patients
WHERE patient_id = 4;
```

Without a `WHERE` condition, all records would be deleted.

```sql
DELETE FROM patients;
```

---

# 23. Aggregate Functions

Aggregate functions summarise multiple records.

## COUNT

```sql
SELECT COUNT(*) AS total_patients
FROM patients;
```

## AVG

```sql
SELECT AVG(
    EXTRACT(EPOCH FROM (
        consultation_start_time - registration_time
    )) / 60
) AS average_waiting_time_minutes
FROM appointments
WHERE consultation_start_time IS NOT NULL;
```

## MIN

```sql
SELECT MIN(arrival_time) AS first_arrival
FROM appointments;
```

## MAX

```sql
SELECT MAX(consultation_start_time) AS latest_consultation
FROM appointments;
```

## SUM

```sql
SELECT SUM(treatment_cost) AS total_revenue
FROM billing;
```

---

# 24. GROUP BY

Use `GROUP BY` to calculate results for different categories.

## Patients Per Department

```sql
SELECT
    d.department_name,
    COUNT(a.appointment_id) AS total_appointments
FROM departments d
LEFT JOIN appointments a
    ON d.department_id = a.department_id
GROUP BY d.department_name
ORDER BY total_appointments DESC;
```

## Average Waiting Time Per Department

```sql
SELECT
    d.department_name,
    ROUND(
        AVG(
            EXTRACT(EPOCH FROM (
                a.consultation_start_time - a.registration_time
            )) / 60
        ),
        2
    ) AS average_waiting_time_minutes
FROM appointments a
JOIN departments d
    ON a.department_id = d.department_id
WHERE a.registration_time IS NOT NULL
  AND a.consultation_start_time IS NOT NULL
GROUP BY d.department_name
ORDER BY average_waiting_time_minutes DESC;
```

---

# 25. HAVING

`WHERE` filters individual records before grouping.

`HAVING` filters grouped results.

```sql
SELECT
    department_id,
    COUNT(*) AS appointment_count
FROM appointments
GROUP BY department_id
HAVING COUNT(*) > 10;
```

---

# 26. SQL JOINs

JOINs combine related data from different tables.

## INNER JOIN

Returns records that have matching values in both tables.

```sql
SELECT
    a.appointment_id,
    p.first_name,
    p.last_name,
    a.appointment_date
FROM appointments a
INNER JOIN patients p
    ON a.patient_id = p.patient_id;
```

## LEFT JOIN

Returns all records from the left table and matching records from the right table.

```sql
SELECT
    p.patient_id,
    p.first_name,
    p.last_name,
    a.appointment_date
FROM patients p
LEFT JOIN appointments a
    ON p.patient_id = a.patient_id;
```

This query can help identify patients who have never booked an appointment.

## Multiple-Table JOIN

```sql
SELECT
    a.appointment_id,
    p.first_name || ' ' || p.last_name AS patient_name,
    d.doctor_name,
    dp.department_name,
    a.appointment_date,
    a.appointment_status
FROM appointments a
JOIN patients p
    ON a.patient_id = p.patient_id
LEFT JOIN doctors d
    ON a.doctor_id = d.doctor_id
LEFT JOIN departments dp
    ON a.department_id = dp.department_id;
```

---

# 27. Calculating Waiting Time

Waiting time can be calculated using:

```text
Consultation start time − Registration time
```

PostgreSQL query:

```sql
SELECT
    appointment_id,
    patient_id,
    registration_time,
    consultation_start_time,
    ROUND(
        EXTRACT(EPOCH FROM (
            consultation_start_time - registration_time
        )) / 60,
        2
    ) AS waiting_time_minutes
FROM appointments
WHERE registration_time IS NOT NULL
  AND consultation_start_time IS NOT NULL;
```

Management can use this information to:

* Identify peak hours
* Compare departments
* Monitor service targets
* Identify unusually long delays
* Determine whether waiting time has reduced by 40%

---

# 28. Calculating Bed Occupancy

Bed occupancy can be calculated as:

```text
Occupied staffed beds ÷ Total staffed beds × 100
```

SQL example:

```sql
SELECT
    COUNT(*) FILTER (
        WHERE bed_status = 'Occupied'
          AND is_staffed = TRUE
    ) AS occupied_staffed_beds,

    COUNT(*) FILTER (
        WHERE is_staffed = TRUE
    ) AS total_staffed_beds,

    ROUND(
        100.0 *
        COUNT(*) FILTER (
            WHERE bed_status = 'Occupied'
              AND is_staffed = TRUE
        )
        /
        NULLIF(
            COUNT(*) FILTER (
                WHERE is_staffed = TRUE
            ),
            0
        ),
        2
    ) AS occupancy_percentage
FROM beds;
```

This distinction is important because an unstaffed bed may physically exist but cannot safely receive a patient.

---

# 29. Views

A view is a saved SQL query that behaves like a virtual table.

Example:

```sql
CREATE VIEW appointment_waiting_times AS
SELECT
    a.appointment_id,
    a.patient_id,
    a.department_id,
    a.appointment_date,
    ROUND(
        EXTRACT(EPOCH FROM (
            a.consultation_start_time - a.registration_time
        )) / 60,
        2
    ) AS waiting_time_minutes
FROM appointments a
WHERE a.registration_time IS NOT NULL
  AND a.consultation_start_time IS NOT NULL;
```

The view can then be queried:

```sql
SELECT *
FROM appointment_waiting_times;
```

Views are useful when connecting databases to Power BI because they can provide clean, business-ready datasets.

---

# 30. Connecting PostgreSQL to Power BI

## Requirements

Students need:

* PostgreSQL installed or access to a cloud PostgreSQL database
* A database containing tables and data
* Power BI Desktop
* Database hostname
* Port number
* Database name
* Username
* Password

The default PostgreSQL port is:

```text
5432
```

## Connection Steps

1. Open Power BI Desktop.
2. Select **Get Data**.
3. Search for **PostgreSQL database**.
4. Select **Connect**.
5. Enter the server information.

Example:

```text
Server: localhost:5432
Database: green_valley_medical_centre
```

6. Select either **Import** or **DirectQuery**.
7. Enter the PostgreSQL username and password.
8. Select the required tables or views.
9. Choose **Load** or **Transform Data**.
10. Review the relationships in Model View.
11. Create reports and dashboards.

---

# 31. Import Mode Versus DirectQuery

## Import Mode

Power BI copies data from the database into the Power BI model.

Advantages:

* Faster visual performance
* Supports extensive data modelling
* Works well for small and medium datasets

Limitations:

* Data must be refreshed
* The report may not display the latest database changes immediately

## DirectQuery

Power BI sends queries directly to the database when users interact with a report.

Advantages:

* Data remains in the source system
* Reports can display more recent information
* Suitable for some large datasets

Limitations:

* Performance depends on the database
* Some Power BI features may be limited
* Poorly written queries can slow down reports

For a beginner demonstration, Import mode is usually easier.

---

# 32. Suggested Power BI Dashboard

## Page One: Executive Overview

Create cards showing:

* Total patients
* Total appointments
* Average waiting time
* Available staffed beds
* Bed occupancy percentage
* Patient satisfaction score

## Page Two: Patient Waiting Time

Visuals:

* Average waiting time by department
* Waiting time by day
* Waiting time by hour
* Number of patients by waiting-time category
* Longest waiting-time cases

Waiting-time categories could include:

* 0–15 minutes
* 16–30 minutes
* 31–60 minutes
* More than 60 minutes

## Page Three: Bed Capacity

Visuals:

* Total physical beds
* Total staffed beds
* Occupied beds
* Available beds
* Occupancy rate by ward
* Admissions and discharges over time

## Page Four: Patient Experience

Visuals:

* Satisfaction score
* Complaint categories
* Complaints by department
* Complaint resolution rate
* Cancelled appointments

## Page Five: Workforce

Visuals:

* Staff per department
* Overtime hours
* Staff absence
* Staff turnover
* Training completion
* Patient-to-staff ratio

---

# 33. Introduction to Data Analytics

Data analytics is the process of inspecting, cleaning, transforming, and analysing data to answer questions and support decision-making.

A data analyst may answer:

* What happened?
* Where did it happen?
* When did it happen?
* How frequently did it happen?
* Which department performed best?
* Which patients experienced the longest delays?

Common tools include:

* Microsoft Excel
* SQL
* Power BI
* Tableau
* Python
* PostgreSQL

## Types of Analytics

### Descriptive Analytics

Answers:

```text
What happened?
```

Example:

```text
The average patient waiting time last month was 52 minutes.
```

### Diagnostic Analytics

Answers:

```text
Why did it happen?
```

Example:

```text
Waiting time increased because the laboratory experienced delays and the morning shift had fewer clinicians.
```

### Predictive Analytics

Answers:

```text
What is likely to happen?
```

Example:

```text
Patient arrivals are expected to increase between 8:00 AM and 11:00 AM on Mondays.
```

### Prescriptive Analytics

Answers:

```text
What should the organisation do?
```

Example:

```text
Assign an additional clinician and registration officer during the Monday morning peak period.
```

---

# 34. Introduction to Data Science

Data science combines statistics, programming, machine learning, and domain knowledge to develop advanced analytical solutions.

A data scientist at Green Valley Medical Centre might:

* Predict daily patient arrivals
* Predict appointment cancellations
* Predict which patients may require admission
* Forecast bed occupancy
* Identify factors associated with long waiting times
* Analyse patient feedback using natural language processing
* Build models to predict readmissions

Common tools include:

* Python
* SQL
* Jupyter Notebook
* Pandas
* Scikit-learn
* TensorFlow
* PyTorch
* Power BI

---

# 35. Introduction to Data Engineering

Data engineering focuses on designing and maintaining systems that collect, move, clean, store, and provide reliable data for analytics.

A data engineer at Green Valley Medical Centre might:

* Extract data from the registration system
* Collect laboratory data
* Integrate billing and appointment systems
* Build data pipelines
* Clean inconsistent records
* Create a data warehouse
* Schedule automated workflows
* Monitor pipeline failures
* Enforce data quality rules
* Provide trusted tables to analysts
* Secure sensitive healthcare information

Common tools include:

* Python
* SQL
* PostgreSQL
* Apache Airflow
* Apache Kafka
* dbt
* Docker
* Cloud platforms
* Data warehouses
* Power BI

---

# 36. How the Roles Work Together

## Data Engineer

Builds the infrastructure and pipelines that make data available.

## Data Analyst

Uses the prepared data to create reports, dashboards, and business insights.

## Data Scientist

Uses the data to build predictive models and advanced analytical solutions.

Example workflow:

```text
Hospital Systems
       ↓
Data Engineer collects and cleans the data
       ↓
Data Analyst creates reports and dashboards
       ↓
Data Scientist develops prediction models
       ↓
Management makes informed decisions
```

---

# 37. Introduction to Data Pipelines

A data pipeline is a sequence of steps used to move and transform data from a source to a destination.

Example:

```text
Patient Registration System
            ↓
Extract patient records
            ↓
Clean missing and duplicate data
            ↓
Transform dates and waiting-time calculations
            ↓
Load the data into PostgreSQL
            ↓
Connect Power BI
            ↓
Create reports and dashboards
```

This is commonly known as ETL:

```text
Extract → Transform → Load
```

A variation is ELT:

```text
Extract → Load → Transform
```

---

# 38. Data Quality

A dashboard is only as trustworthy as the underlying data.

Important data-quality dimensions include:

## Completeness

Are required values available?

Example:

* Every appointment should have a patient ID.
* Completed appointments should have a consultation start time.

## Accuracy

Does the data reflect what actually happened?

Example:

* A waiting time of negative 30 minutes is inaccurate.

## Consistency

Is the same value represented in the same way?

Inconsistent examples:

```text
Emergency
emergency
ER
E.R.
```

## Uniqueness

Are duplicate records prevented?

Example:

* One patient should not be entered three times because their name was spelled differently.

## Timeliness

Is the data available when it is needed?

Example:

* A bed-status dashboard is not useful when it is updated only once per week.

## Validity

Does the value follow the expected format or rule?

Example:

* Patient age should not be negative.
* Discharge time should not be earlier than admission time.

---

# 39. Data Security and Governance

Healthcare data is sensitive and must be protected.

Important controls include:

* Role-based access
* Strong passwords
* Multi-factor authentication
* Data encryption
* Backups
* Audit logs
* Secure database connections
* Data-retention policies
* Data-quality ownership
* Cybersecurity training
* Downtime procedures
* Restricted access to personal health information

Students should understand that accessing a database does not automatically give them permission to view every table or record.

---

# 40. Class Discussion Questions

1. Why might adding more beds fail to reduce waiting time?
2. What data would Green Valley need to calculate patient waiting time?
3. What is the difference between a physical bed and a staffed bed?
4. Which tables should be connected to the appointments table?
5. What would happen if patient records did not have unique IDs?
6. Which fields should never be left empty?
7. Which operational indicators should appear on the management dashboard?
8. What data-quality problems might occur during manual registration?
9. When would Power BI Import mode be more suitable than DirectQuery?
10. How would a data engineer, data analyst, and data scientist contribute to the project?

---

# 41. Live Demonstration

During the class, demonstrate the following:

1. Open PostgreSQL or DBeaver.
2. Create the Green Valley database.
3. Create the schema.
4. Create the departments table.
5. Create the patients table.
6. Insert at least four patients.
7. Run a `SELECT` query.
8. Filter patients using `WHERE`.
9. Sort results using `ORDER BY`.
10. Create the appointments table.
11. Explain primary and foreign keys.
12. Insert appointment data.
13. Join patients and appointments.
14. Calculate waiting time.
15. Connect the database to Power BI.
16. Load the tables.
17. Create table relationships.
18. Build one card visual.
19. Build one bar chart.
20. Explain how the dashboard can support management decisions.

---

# 42. Student Assignment

## Green Valley Medical Centre Database Project

Create a PostgreSQL database named:

```text
green_valley_medical_centre
```

Create the following tables:

1. departments
2. patients
3. doctors
4. appointments
5. beds
6. admissions

## Minimum Data Requirements

Insert at least:

* 4 departments
* 10 patients
* 5 doctors
* 15 appointments
* 10 beds
* 6 admissions

The data should include:

* At least two patients without insurance
* At least two cancelled appointments
* At least three different departments
* At least two available staffed beds
* At least one unstaffed bed
* At least one discharged patient
* At least one currently admitted patient
* Patients with different waiting times

## SQL Tasks

Write SQL queries to:

1. Display all patients.
2. Display patients without insurance.
3. Display all available staffed beds.
4. Display appointments scheduled within a specific date range.
5. Display appointments ordered from newest to oldest.
6. Count the total number of patients.
7. Count appointments by department.
8. Calculate average waiting time.
9. Calculate average waiting time by department.
10. Display patients together with their doctors.
11. Display patients who have never had an appointment.
12. Display occupied and available beds.
13. Calculate the staffed-bed occupancy percentage.
14. Display admitted patients and their assigned beds.
15. Display patients whose waiting time exceeded 60 minutes.

## Power BI Task

Connect the PostgreSQL database to Power BI and create a one-page dashboard containing:

* Total patients
* Total appointments
* Average waiting time
* Available staffed beds
* Bed occupancy percentage
* Appointments by department
* Waiting time by department
* Appointment status breakdown

Submit:

* The SQL file
* Screenshots of the completed tables
* Screenshots of query results
* The Power BI file
* A screenshot of the dashboard

---

# 43. Technical Article Assignment

Write a technical article with the title:

## Building a Patient Flow Database and Power BI Dashboard Using PostgreSQL

The article should include:

1. An introduction to the business problem
2. What a database is
3. Why PostgreSQL was selected
4. The database tables created
5. Primary-key and foreign-key relationships
6. Sample SQL commands
7. How waiting time was calculated
8. How bed occupancy was calculated
9. How PostgreSQL was connected to Power BI
10. Screenshots of the dashboard
11. Key insights from the data
12. Challenges experienced
13. Lessons learned
14. Conclusion

Students can publish the article on:

* Medium
* Dev.to
* LinkedIn
* GitHub README

---

# 44. Key Takeaways

By the end of the session, students should remember the following:

1. Data consists of raw facts and observations.
2. A database stores related data in an organised form.
3. A DBMS is the software used to manage databases.
4. Relational databases store data in tables.
5. Primary keys uniquely identify records.
6. Foreign keys connect related tables.
7. Data types determine the values that columns can store.
8. SQL is used to create, retrieve, update, and manage data.
9. Power BI can connect to a database and visualise its data.
10. Data analytics explains what happened and why.
11. Data science can help predict future outcomes.
12. Data engineering makes reliable data available for analytics.
13. More infrastructure does not automatically create better services.
14. People, processes, technology, governance, and data must work together.
15. Reliable decisions require complete, accurate, consistent, and timely data.

---

# 45. Closing Message

Learning data begins with understanding how organisations collect, store, manage, and use information.

During the August Bootcamp at LuxDevHQ, students will not only learn individual tools. They will learn how tools such as PostgreSQL, SQL, Python, Excel, Power BI, cloud platforms, and data-engineering technologies work together to solve practical organisational problems.

The objective is to move from simply creating queries and dashboards to understanding how data can improve operations, customer experience, financial performance, and decision-making.
