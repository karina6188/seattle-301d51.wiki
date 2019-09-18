# SQL Bolt
SQL stands for Structured Query Language, which is a language designed to allow query, manipulate, transform data from databases. SQL is simple to use and provides safe and scalable storage for websites and mobile apps.

Some popular SQL databases including Postgres, SQLite, MySQL, Oracle, and Microsoft SQL Server.

### Lessons 1 - Select Queries
**SELECT** statement: declare what data to get, where to get it, and optionally how to transform the data before it is returned.
The result of the query is a two dimensional set of rows and columns, just like a table. Below shows the data of only the columns we requested.

SELECT column, another_column, …

FROM mytable;

### Lesson 2 & 3 - Queries with Constraints
**WHERE** clause: this is to provide some specifics to check if some values should be included within the search result or not. Use numerous AND and OR logical keywords to refine the search. SQL supports a number of useful operators like case-insensitive string comparison and pattern matching. Just like JS, all strings must be quoted so that the query parser can distinguish words in the string from SQL keywords.

WHERE condition

 AND/OR another_condition

 AND/OR …;


Example:

SELECT id, title FROM movies 

WHERE id = 6;

### Lesson 4 - Filtering and Sorting Query Results
**ORDER BY** clause: sort the results by ascending or descending order. With this clause, each row is sorted alpha-numerically based on the specified column's value.
**DISTINCT** keyword: this will blindly remove duplicate rows.
GROUP BY clause: to group things together.

SELECT column, another_column, …

FROM mytable

WHERE condition(s)

ORDER BY column ASC/DESC

LIMIT num_limit OFFSET num_offset;



**LIMIT** clause and **OFFSET** clause: the LIMIT will reduce the number of rows to return, and the optional OFFSET will specify where to begin counting the number rows from.

SELECT title FROM movies

ORDER BY title ASC

LIMIT 5 OFFSET 5;


### Lesson 13 - Inserting Rows
 In SQL, the database schema is what describes the structure of each table, and the datatypes that each column of the table can contain. This is to define the data types of each columns in the table. The fixed structure is what allows a database to be efficient.

**INSERT** statement: to insert data into a database. In this statement, declare which table to write into, the columns of data to be filled, and rows of data to insert.

INSERT INTO mytable

VALUES (value_or_expr, another_value_or_expr, …),

   (value_or_expr_2, another_value_or_expr_2, …),
    …;

INSERT INTO movies VALUES (4, "Toy Story 4", "El Directore", 2015, 90);

### Lesson 14 - Updating Rows
**UPDATE** statement: to update existing data. This is similar to INSERT statement that you will specify exactly which table, columns, and rows to update.

UPDATE mytable

SET column = value_or_expr, 

other_column = another_value_or_expr, 

…
WHERE condition;

The statement works by taking multiple column/value pairs, and applying those changes to each and every row that satisfies the constraint in the WHERE clause. The better practice to write the UPDATE statement is to write the constraint first and test it in a SELECT query to make sure you are updating the right rows.

### Lesson 15 - Deleting Rows
**DELETE** statement: to delete data from a table in the database.
DELETE FROM mytable
WHERE condition;
To remove all rows, just remove WHERE constraint clause.

### Lesson 16 - Creating Tables
**CREATE TABLE** statement: to create a new database table. The structure of the new table is defined by its table schema, which defines a series of columns.
Each column has a name, the type of data allowed in that column, an optional table constraint on values being inserted, and an optional default value.
Some of the common data types are numeric, string, dates, booleans, and binary data.
Each column can have additional table constraints on it which limit what values can be inserted into that column.

Use IF NOT EXIST clause to check if a database table you are creating exists already.

Movies table schema

CREATE TABLE movies (

    id INTEGER PRIMARY KEY,

    title TEXT,

    director TEXT,

    year INTEGER, 

    length_minutes INTEGER

);

### Lesson 17 - Altering Tables
**ALTER TABLE** statement: allows you to update your tables and database schemas. 
You need to specify the data type of the column along with any potential table constraints and default values to be applied to both existing and new rows. 
ALTER TABLE mytable
ADD column DataTName TableConstraint   // Between column name and table constraint put a space
    DEFAULT default_value;

ALTER TABLE Movies
  ADD COLUMN Language TEXT
  DEFAULT English;

To remove columns, use DROP.
ALTER TABLE mytable
DROP column_to_be_deleted;

To rename the table, use RENAME TO clause.
ALTER TABLE mytable
RENAME TO new_table_name;

### Lesson 18 - Dropping Tables
**DROP TABLE** statement: to remove an entire table.
DROP TABLE IF EXISTS mytable;
You can use IF EXISTS clause to see if the table you are dropping exists.