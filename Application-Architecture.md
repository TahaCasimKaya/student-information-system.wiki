# Application Architecture

## Overview

The Student Information System is developed using C++ and follows a simple structure that separates the application logic, database operations, and input validation.

## Main Components

- **main.cpp:** Provides the command-line interface and handles user interaction.
- **database.cpp:** Handles communication with the PostgreSQL database.
- **database.hpp:** Defines the database functions.
- **student.hpp:** Defines the student data structure.
- **validation.hpp:** Contains input validation functions.

## Application Workflow

1. The user selects an operation from the command-line menu.
2. The application receives the required information.
3. Input validation checks the entered data.
4. The database component executes the requested operation.
5. The application displays the result to the user.

## Database Communication

The application uses the libpqxx library to connect to PostgreSQL and perform database operations.

## Error Handling

The system uses validation and exception handling to manage invalid input and database errors.