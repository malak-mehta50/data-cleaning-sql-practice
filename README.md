
<h1>🧹 Customer Data Cleaning with PostgreSQL</h1>

<h1><a name=" introduction"> Introduction</a></h1>
Real-world data is rarely clean — and that’s exactly what makes data analytics interesting 🙂

In this case study, I worked with a synthetic customer dataset that intentionally contains common real-world data issues such as missing values, inconsistent formatting, invalid dates, malformed emails, and non-standard U.S. state names.

The goal of this project is to simulate a realistic data-cleaning workflow using SQL (PostgreSQL) and transform raw customer data into a clean, analysis-ready dataset.

To make this exercise as realistic as possible, the dataset was generated using AI, with deliberate imperfections introduced to mirror what analysts often encounter in production data.
<h1><a name=" 🧾 Dataset Overview"> 🧾 Dataset Overview</a></h1>
The dataset represents customer-level information with the following columns:

- customer_id
- first_name
- last_name
- email
- state
- signup_date

📌 Key characteristics of the data:

Missing and blank values

Extra whitespace and inconsistent casing

Invalid and inconsistent date formats

Malformed and missing emails

Full state names, abbreviations, misspellings, and placeholders
<h1><a name = "Data Cleaning Steps"> 🧼 Data Cleaning Steps </a></h1>
I cleaned the dataset step-by-step using SQL, validating each transformation before moving forward.


### 1️⃣ Name Cleaning (First & Last Name)

Issues addressed:

-Extra spaces
- Inconsistent casing
- Blank values

Actions taken:
- Trimmed whitespace using TRIM()
- Preserved original structure while creating cleaned columns
- Converted first and last names into a single full_name field for easier readability

<h6>1. Trim extra spaces:</h6>

```sql
SELECT
  TRIM(first_name) AS first_name_cleaned,
  TRIM(last_name)  AS last_name_cleaned
FROM customers_raw
LIMIT 25;
``` 
<img width="238" height="346" alt="image" src="https://github.com/user-attachments/assets/2f12cffd-ef88-414d-9f7b-b91decf36d87" />

<h6>2. Combine first and last name to ready easily:</h6> 

```sql
WITH cleaned_names as (
SELECT
TRIM (first_name) as first_name_cleaned,
TRIM (last_name) as last_name_cleaned
FROM customers_raw
),
names_combined as (
SELECT first_name_cleaned,
last_name_cleaned,
CONCAT (first_name_cleaned, ' ', last_name_cleaned) as full_name
FROM cleaned_names
)
SELECT
*
FROM names_combined
LIMIT 20;
```
<img width="468" height="338" alt="image" src="https://github.com/user-attachments/assets/91c3e7fb-d9b1-40d4-92e3-12687a3334fe" />


### 2️⃣ Signup Date Cleaning 📅

Issues addressed:

- Extra characters (', ")
- Invalid or inconsistent date formats

Actions taken:

- Removed unwanted characters using REPLACE()
- Safely converted valid values into DATE format
- Set invalid or unparseable dates to NULL

```sql
WITH cleaned_names as (
SELECT
customer_id,
TRIM (first_name) as first_name_cleaned,
TRIM (last_name) as last_name_cleaned
FROM customers_raw
),
names_combined as (
SELECT customer_id, 
first_name_cleaned,
last_name_cleaned,
CONCAT (first_name_cleaned, ' ', last_name_cleaned) as full_name
FROM cleaned_names
),
date_cleaning as (
SELECT 
customer_id,
REPLACE (REPLACE (signup_date,'''', ''), '"', '')::date as date_clean
FROM customers_raw
)
SELECT
n.customer_id, n.first_name_cleaned, n.last_name_cleaned, n.full_name, d.date_clean
FROM names_combined as n JOIN date_cleaning as d using(customer_id)
LIMIT 20;
```

<img width="468" height="287" alt="image" src="https://github.com/user-attachments/assets/e4de2731-d8d1-49f4-8383-d5ea921ee61e" />


### 3️⃣ Email Cleaning 📧

Issues addressed:

- NULL and blank emails
- Inconsistent casing

Actions taken:

- Trimmed and standardized email values
- Used COALESCE() to label missing emails as 'unknown'
- Prepared emails for further validation or deduplication

```sql
email_cleaning AS (
SELECT
customer_id,
COALESCE(email, 'unknown') as email_cleaned
FROM customers_raw
)
SELECT
n.customer_id, n.first_name_cleaned, n.last_name_cleaned, n.full_name, d.date_clean, e.email_cleaned
FROM names_combined as n JOIN date_cleaning as d using(customer_id) JOIN email_cleaning as e USING (customer_id)
LIMIT 20;
```
<img width="468" height="223" alt="image" src="https://github.com/user-attachments/assets/8cd0ee20-6e94-4909-973e-551cbfd0a447" />


### 4️⃣ State Standardization 🗺️

Issues addressed:

- Full state names vs abbreviations
- Inconsistent casing
- Common misspellings
- Placeholder values like N/A, Unknown, and blanks

Actions taken:

- Normalized values using LOWER(TRIM())
- Standardized states to 2-letter USPS codes using a CASE statement
- Converted unknown or invalid values to NULL

```sql
state_cleaning as (
SELECT
customer_id,
CASE
    WHEN lower(TRIM(state)) IN ('ca', 'california', 'calif.') THEN 'CA'
    WHEN lower(TRIM(state)) IN ('ny', 'new york', 'newyork') THEN 'NY'
    WHEN lower(TRIM(state)) IN ('tx', 'texas') THEN 'TX'
    WHEN lower(TRIM(state)) IN ('fl', 'florida') THEN 'FL'
    WHEN lower(TRIM(state)) IN ('il', 'illinois') THEN 'IL'
    WHEN lower(TRIM(state)) IN ('mi', 'michigan') THEN 'MI'
    WHEN lower(TRIM(state)) IN ('ga', 'georgia') THEN 'GA'
    WHEN lower(TRIM(state)) IN ('md', 'maryland') THEN 'MD'
    WHEN lower(TRIM(state)) IN ('nj', 'new jersey') THEN 'NJ'
    WHEN lower(TRIM(state)) IN ('ma', 'massachusetts') THEN 'MA'
    WHEN lower(TRIM(state)) IN ('pa', 'pennsylvania', 'pensylvania') THEN 'PA'
    WHEN lower(TRIM(state)) IN ('nv', 'nevada', 'nevda') THEN 'NV'
    WHEN lower(TRIM(state)) IN ('wa', 'washington', 'washinton') THEN 'WA'
    WHEN lower(TRIM(state)) IN ('dc', 'd.c.', 'district of columbia') THEN 'DC'
    WHEN lower(TRIM(state)) IN ('n/a', 'na', 'unknown', 'm1', '') THEN NULL
    ELSE NULL
  END AS state_cleaned
  FROM customers_raw
)
SELECT
n.customer_id, n.first_name_cleaned, n.last_name_cleaned, n.full_name, 
d.date_clean, 
e.email_cleaned, 
s.state_cleaned
FROM names_combined as n 
JOIN date_cleaning as d using(customer_id) 
JOIN email_cleaning as e USING (customer_id) 
JOIN state_cleaning as s USING (customer_id)
LIMIT 20;

  ```

<img width="468" height="274" alt="image" src="https://github.com/user-attachments/assets/a5f67f8c-99ad-4189-9e13-d80b76db424d" />

<h1><a name = "Approach"> 🧠 Approach</a></h1>
To keep the logic clear, readable, and easy to follow, I used Common Table Expressions (CTEs) to break the cleaning process into logical steps.

This approach:

Improves readability

Makes debugging easier

Allows non-technical stakeholders to understand each transformation step

Reflects how SQL pipelines are structured in real-world analytics teams

Once each component was validated, I consolidated all transformations into a single final query.

```sql
WITH cleaned_names as (
SELECT
customer_id,
TRIM (first_name) as first_name_cleaned,
TRIM (last_name) as last_name_cleaned
FROM customers_raw
),
names_combined as (
SELECT customer_id, 
first_name_cleaned,
last_name_cleaned,
CONCAT (first_name_cleaned, ' ', last_name_cleaned) as full_name
FROM cleaned_names
),
date_cleaning as (
SELECT 
customer_id,
REPLACE (REPLACE (signup_date,'''', ''), '"', '')::date as date_clean
FROM customers_raw
),
email_cleaning AS (
SELECT
customer_id,
COALESCE(email, 'unknown') as email_cleaned
FROM customers_raw
),
state_cleaning as (
SELECT
customer_id,
CASE
    WHEN lower(TRIM(state)) IN ('ca', 'california', 'calif.') THEN 'CA'
    WHEN lower(TRIM(state)) IN ('ny', 'new york', 'newyork') THEN 'NY'
    WHEN lower(TRIM(state)) IN ('tx', 'texas') THEN 'TX'
    WHEN lower(TRIM(state)) IN ('fl', 'florida') THEN 'FL'
    WHEN lower(TRIM(state)) IN ('il', 'illinois') THEN 'IL'
    WHEN lower(TRIM(state)) IN ('mi', 'michigan') THEN 'MI'
    WHEN lower(TRIM(state)) IN ('ga', 'georgia') THEN 'GA'
    WHEN lower(TRIM(state)) IN ('md', 'maryland') THEN 'MD'
    WHEN lower(TRIM(state)) IN ('nj', 'new jersey') THEN 'NJ'
    WHEN lower(TRIM(state)) IN ('ma', 'massachusetts') THEN 'MA'
    WHEN lower(TRIM(state)) IN ('pa', 'pennsylvania', 'pensylvania') THEN 'PA'
    WHEN lower(TRIM(state)) IN ('nv', 'nevada', 'nevda') THEN 'NV'
    WHEN lower(TRIM(state)) IN ('wa', 'washington', 'washinton') THEN 'WA'
    WHEN lower(TRIM(state)) IN ('dc', 'd.c.', 'district of columbia') THEN 'DC'
    WHEN lower(TRIM(state)) IN ('n/a', 'na', 'unknown', 'm1', '') THEN NULL
  ELSE NULL
END AS state_cleaned
FROM customers_raw
)
SELECT
n.customer_id, n.first_name_cleaned, n.last_name_cleaned, n.full_name, 
d.date_clean, 
e.email_cleaned, 
s.state_cleaned
FROM names_combined as n 
JOIN date_cleaning as d using(customer_id) 
JOIN email_cleaning as e USING (customer_id) 
JOIN state_cleaning as s USING (customer_id)
LIMIT 20;
```

<h1><a name = "Final Clean Query"> 🧩 Final Clean Query (Single SELECT)</a></h1>
The final output combines all transformations into one SQL query, producing a fully cleaned customer dataset ready for analysis.

```sql
SELECT
  customer_id,
  TRIM(first_name) AS first_name_cleaned,
  TRIM(last_name)  AS last_name_cleaned,
  CONCAT(TRIM(first_name), ' ', TRIM(last_name)) AS full_name,
  REPLACE(REPLACE(signup_date, '''', ''), '"', '')::date AS date_clean,
  COALESCE(email, 'unknown') AS email_cleaned,
  CASE
    WHEN lower(TRIM(state)) IN ('ca', 'california', 'calif.') THEN 'CA'
    WHEN lower(TRIM(state)) IN ('ny', 'new york', 'newyork') THEN 'NY'
    WHEN lower(TRIM(state)) IN ('tx', 'texas') THEN 'TX'
    WHEN lower(TRIM(state)) IN ('fl', 'florida') THEN 'FL'
    WHEN lower(TRIM(state)) IN ('il', 'illinois') THEN 'IL'
    WHEN lower(TRIM(state)) IN ('mi', 'michigan') THEN 'MI'
    WHEN lower(TRIM(state)) IN ('ga', 'georgia') THEN 'GA'
    WHEN lower(TRIM(state)) IN ('md', 'maryland') THEN 'MD'
    WHEN lower(TRIM(state)) IN ('nj', 'new jersey') THEN 'NJ'
    WHEN lower(TRIM(state)) IN ('ma', 'massachusetts') THEN 'MA'
    WHEN lower(TRIM(state)) IN ('pa', 'pennsylvania', 'pensylvania') THEN 'PA'
    WHEN lower(TRIM(state)) IN ('nv', 'nevada', 'nevda') THEN 'NV'
    WHEN lower(TRIM(state)) IN ('wa', 'washington', 'washinton') THEN 'WA'
    WHEN lower(TRIM(state)) IN ('dc', 'd.c.', 'district of columbia') THEN 'DC'
    WHEN lower(TRIM(state)) IN ('n/a', 'na', 'unknown', 'm1', '') THEN NULL
    ELSE NULL
  END AS state_cleaned
FROM customers_raw
LIMIT 30;
```
<h1><a name = "Tools & Skills Used"> 🛠️ Tools & Skills Used</a></h1>

- PostgreSQL
- SQL data cleaning
- CTEs
- CASE statements
- NULL handling
- String manipulation
- Real-world data quality reasoning


<h1><a name = "Conclusion"> 📌 Key takeaway</a></h1>
Overall, this project highlights the importance of clean data and demonstrates how SQL can be used to tackle common real-world data challenges. By breaking the problem into manageable steps and validating each transformation, the final dataset is both reliable and easy to work with for future analysis.










