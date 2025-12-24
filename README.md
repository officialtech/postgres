
# PostgreSQL Guide

This guide covers basic PostgreSQL commands for managing databases, users, and server interactions.

## Install System Dependencies

To get started with PostgreSQL on Ubuntu, you need to install the required system dependencies:

```bash
sudo apt update
sudo apt install python3-pip python3-dev libpq-dev postgresql postgresql-contrib
```

## Create Database and User

You can create a new database and user with the following commands:

1. **Log into PostgreSQL as the postgres user**:

   ```bash
   sudo -u postgres psql
   ```

2. **Create a new user**:

   Replace `new_user` with the desired username and `password` with the user's password.

   ```sql
   CREATE USER new_user WITH PASSWORD 'password';
   ```

3. **Create a new database**:

   Replace `new_db` with the desired database name.

   ```sql
   CREATE DATABASE new_db;
   ```

4. **Grant all privileges on the database to the user**:

   ```sql
   GRANT ALL PRIVILEGES ON DATABASE new_db TO new_user;
   ```

## User Management

### List All Users

To list all users in PostgreSQL:

```sql
\du
```

### Alter User

To change a user's password:

```sql
ALTER USER new_user WITH PASSWORD 'new_password';
```

To add superuser privileges to a user:

```sql
ALTER USER new_user WITH SUPERUSER;
```

### Delete User

To delete a user:

```sql
DROP USER new_user;
```

## Database Management

### List All Databases

To list all databases:

```sql
\l
```

### Connect to a Database

To connect to a specific database:

```bash
\c new_db
```

### Create Database

To create a new database:

```sql
CREATE DATABASE new_db;
```

### Drop Database

To delete a database:

```sql
DROP DATABASE new_db;
```

### Alter Database

To rename a database:

```sql
ALTER DATABASE old_db RENAME TO new_db;
```

To change the owner of a database:

```sql
ALTER DATABASE db_name OWNER TO new_user;
```

## Table Management

### Show All Tables

To show all tables in the connected database:

```sql
\dt
```

### Create Table

To create a new table:

```sql
CREATE TABLE table_name (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    age INT
);
```

### List Columns in a Table

To list columns in a table:

```sql
\d table_name
```

### Insert Data into Table

To insert data into a table:

```sql
INSERT INTO table_name (name, age) VALUES ('Alice', 25);
```

### Select Data from Table

To retrieve data from a table:

```sql
SELECT * FROM table_name;
```

### Update Data in Table

To update data in a table:

```sql
UPDATE table_name SET age = 26 WHERE name = 'Alice';
```

### Delete Data from Table

To delete data from a table:

```sql
DELETE FROM table_name WHERE name = 'Alice';
```

### Drop Table

To delete a table:

```sql
DROP TABLE table_name;
```

### Alter Table

To add a column to a table:

```sql
ALTER TABLE table_name ADD COLUMN email VARCHAR(255);
```

To rename a column:

```sql
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
```

To drop a column:

```sql
ALTER TABLE table_name DROP COLUMN email;
```

### Truncate Table

To delete all data from a table but keep the structure:

```sql
TRUNCATE TABLE table_name;
```

## Server and Connection Management

### List Active Connections

To view active connections to the database:

```sql
SELECT * FROM pg_stat_activity;
```

### Kill a Connection

To terminate a specific connection:

```sql
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE pid = <pid>;
```

Replace `<pid>` with the process ID of the connection you want to terminate.

### Backup a Database

To back up a PostgreSQL database:

```bash
pg_dump db_name > backup.sql
```

### Restore a Database

To restore a PostgreSQL database from a backup:

```bash
psql db_name < backup.sql
```

## Other Useful Commands

### List All Schemas

To list all schemas in the current database:

```sql
\dn
```

### View Current Database

To view the name of the current database:

```sql
\conninfo
```

### Show Table Description

To show detailed information about a table:

```sql
\d+ table_name
```

---
# NOTE: Why Add Quotes
---

In PostgreSQL, using quotes around passwords (or any string values) is important for ensuring proper handling of special characters, case sensitivity, and preventing errors. Here's a detailed explanation of why we use quotes for passwords and similar values in SQL:

### Why Add Quotes Around Passwords (and Other String Values)?

1. **String Literals in SQL**: In SQL, string values must be enclosed in single quotes (`'`). Without the quotes, PostgreSQL would interpret the value as a column name or another SQL keyword, which would lead to errors or unexpected behavior.

   Example:

   * Correct: `'password'`
   * Incorrect: `password` (this would cause an error)

2. **Special Characters**: If the password contains special characters such as spaces, punctuation, or symbols, quotes are necessary to make sure the entire string is treated as a single value. Without quotes, PostgreSQL might misinterpret the input.

   Example:

   * Password with special characters: `P@ssw0rd!123`
   * Correct: `'P@ssw0rd!123'`
   * Incorrect: `P@ssw0rd!123` (this would cause an error)

3. **Case Sensitivity**: SQL keywords (like `SELECT`, `FROM`, `UPDATE`, etc.) are case-insensitive, but strings enclosed in quotes are **case-sensitive**. So if your password includes uppercase or lowercase letters and you want it to be exactly as entered, quotes are needed to preserve that case sensitivity.

   Example:

   * Password `Admin123` is treated exactly as entered when surrounded by quotes: `'Admin123'`
   * Without quotes, it could be misinterpreted.

4. **Reserved Words and Keywords**: If your password or any identifier (like usernames or column names) happens to match a PostgreSQL reserved word or SQL keyword, using quotes allows PostgreSQL to treat it as a literal string, not a keyword.

   Example:

   * The word `user` is a reserved keyword in PostgreSQL. If you try to use `user` as a password without quotes, PostgreSQL would throw an error.
   * Correct: `'user'`
   * Incorrect: `user` (this would result in an error)

5. **Consistency with SQL Standards**: Using quotes around string literals is part of SQL syntax and helps ensure compatibility with various database systems. Adhering to SQL standards makes your code cleaner and less error-prone.

### Summary

* **Always use single quotes around passwords** to ensure they are treated as string literals.
* Without quotes, PostgreSQL may interpret the password as an object name, keyword, or cause other syntax errors.
* Quotes help preserve **case sensitivity** and ensure **special characters** are correctly handled.

### Example Command

When creating a user with a password, you must enclose the password in quotes like this:

```sql
CREATE USER new_user WITH PASSWORD 'securePassword123!';
```

Without the quotes, it would cause an error because PostgreSQL would not recognize the password as a string.


---
# Why Single quotes not double quotes
---

In PostgreSQL, **you must use single quotes (`'`)** for string literals, including passwords, rather than double quotes (`"`).

### Key Points:

* **Single quotes (`'`)**: These are used to enclose string literals (like passwords, text, etc.).

  * Example: `'password123'`

* **Double quotes (`"`)**: These are used to enclose identifiers such as table names, column names, or usernames, but **only if they are case-sensitive or contain special characters**.

  * Example: `"MyTable"` (for a case-sensitive or special character table name)

### Why You Need Single Quotes for Strings:

* **Single quotes** are the standard for defining string values in SQL syntax.

  * Example: `CREATE USER new_user WITH PASSWORD 'password123';`
* **Double quotes** are meant for identifiers, like table names, columns, and even user names, but are generally **case-sensitive**. They are used when you need to preserve a specific case or include special characters in the name (e.g., `CREATE TABLE "My Table" (id INT);`).

### Example:

* **Correct Password Syntax** (using single quotes):

  ```sql
  CREATE USER new_user WITH PASSWORD 'MyPassword123';
  ```

* **Incorrect Password Syntax** (using double quotes, will result in an error):

  ```sql
  CREATE USER new_user WITH PASSWORD "MyPassword123";  -- This is wrong
  ```

### When to Use Double Quotes (`"`)

* **Double quotes** are necessary when you're dealing with **case-sensitive** identifiers or names that are otherwise treated as keywords.

  * Example:

    ```sql
    CREATE TABLE "My Table" (id SERIAL PRIMARY KEY);
    ```

    Here, `"My Table"` ensures that the table name is treated as a single, case-sensitive string.

### Conclusion:

* **Always use single quotes** (`'`) for passwords and other string values.
* Use double quotes (`"`) for **identifiers** (table names, column names) when necessary, especially if they include special characters or spaces.

---

