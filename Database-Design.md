Database Design
Overview
The Student Information System uses PostgreSQL to store manage student records.
Student Table
The main database table is called students.
Students Table
The main database table is called students.
Column           Data Type          Description
id                Serial            Unique student Id
name              Varchar(50)       Students first name
surname           Varchar(50)       Students last name
departmen         Varchar(100)      Students departmen
email             Varchar(100)      Student email

*id is primary key.
*student fields cannot be empty.
*Email addresses must be unique.
*The database automatically generates student ids.