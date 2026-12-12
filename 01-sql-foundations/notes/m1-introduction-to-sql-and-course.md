# Course 1, Module 1: Introduction to SQL and Course Overview

**Dates:**  | **Time spent:**  hrs | **Confidence (1-5):** 

## Module in one sentence

Write this last, from memory.

---

## 1.1 Welcome and course structure

- **Video:** Welcome to SQL Foundations
- **Readings:** Course Structure and Learning Outcomes; Course Accessibility Information

**Key points**
-

**Syntax**
```sql

```

**Gotchas**
-

---

## 1.2 Why data and SQL matter

- **Videos:** The Power of Data; The Power of SQL
- **Readings:** Introduction to Databases; What is SQL?
- **Quiz:** Understanding SQL Basics for Interacting with Data

**Key points**
- **Columns:** also known as fields, represent the attributes of the data stored in the table. Each column has a specific data type that defines the kind of data it can hold, such as integers, strings, dates, or binary data. 
    - **Ex:** A "Customer" table includes columns for CustomerID, FirstName, LastName, Email, and DateOfBirth.

- **Rows:** Rows, also called records, represent individual data entries in the table. Each row contains a unique combination of values for the columns.
    - **Ex:**  A row in the "Customer" table might contain the values: 1, John, Doe, john.doe@example.com, 1980-05-15.

- **Primary Key:** A primary key is a column or a set of columns uniquely identifying each row in the table. It ensures that no two rows have the same primary key value.
    - **Ex:** In the "Customer" table, the CustomerID column could be the primary key.

- **Data Types:** Data types define the kind of data that can be stored in each column. Common data types include INT, VARCHAR (NVARCHAR), DATE  (DATETIME), DECIMAL (NUMERIC), and BOOLEAN.
    - **Ex:** The Email column in the "Customer" table might store variable-length string data using the VARCHAR data type.

- **Contsraints:** Constraints are rules applied to columns to enforce data integrity and consistency. Common constraints include NOT NULL, UNIQUE, CHECK, and FOREIGN KEY.
    - **Ex:** The Email column might have a UNIQUE constraint to ensure that no two customers have the same email address.

- **Foreign Key:** A foreign key is a column or a set of columns in one table that refers to the primary key in another table. It establishes a link between the two tables.
    - **Ex:** In an "Invoice" table, the CustomerID column might be a foreign key referencing the CustomerID column in the "Customer" table.

- **One-to-Many Relationship:** A row in one table can be associated with multiple rows in another in a one-to-many relationship.
    - **Ex:** A customer can place multiple orders, creating a one-to-many relationship between the "Customer" table and the "Invoice" table.

- **Many-to-Many Relationship:** In a many-to-many relationship, multiple rows in one table can be associated with multiple rows in another. These relationships are typically implemented using a junction table.
    - **Ex:** Students and courses in a school database can have a many-to-many relationship, where students can enroll in multiple classes, and each course can have multiple students.

- **ERDs:** illustrate the tables, their columns, primary keys, foreign keys, and relationships within a database schema.

**Syntax**
```sql

```

**Gotchas**
-

---

## 1.3 How the Chinook database is organized

- **Video:** How Data is Organized in the Chinook Database
- **Lab:** Examine Tables in a Sample Database
- **Quiz:** Exploring Table Structures

**Query file:** `queries/c1m1_how_the_chinook_database_is.sql`

**Key points**
-

**Syntax**
```sql

```

**Gotchas**
-

---

## 1.4 Writing queries with pseudocode

- **Video:** Working with SQL Queries Using Pseudocode
- **Lab:** Query a Database using Pseudocode

**Query file:** `queries/c1m1_writing_queries_with_pseudocode.sql`

**Key points**
-

**Syntax**
```sql

```

**Gotchas**
-

---

## Wrap-up

**Quiz misses** (what I got wrong and why)
-

**FP&A angle** (where I'd use this at work)
-

**Open questions**
-

- [ ] Added 3-5 flashcards to `review/flashcards.md`
