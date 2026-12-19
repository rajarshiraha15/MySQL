# Relational Database

## What is a Relational Database?

A relational database stores data in tables. A table contains rows and columns.

We can also connect two or more tables using keys.

MySQL is an example of a relational database management system.

## Basic Terms

### 1. Table

A table is used to store related information in rows and columns.

### 2. Row

A row contains information about one particular record.

### 3. Column

A column represents one type of information, such as name, age or email.

### 4. Primary Key

A Primary Key is used to identify each record in a table.

It must contain unique values and cannot be NULL.

### 5. Foreign Key

A Foreign Key is used to connect one table with another table.

It refers to a key in another table, usually its Primary Key.

## Example

Let's take a simple students table.

| ID | Name | Age |
|---|---|---|
| 1 | Rahul | 20 |
| 2 | Amit | 21 |
| 3 | Priya | 19 |

In this table:

- ID, Name and Age are columns.
- Each student's information is a row.
- ID can be used as the Primary Key.

## Advantages of Relational Databases

- Data is stored in an organized way.
- We can easily search for information.
- Different tables can be connected.
- We can maintain data using keys and constraints.
