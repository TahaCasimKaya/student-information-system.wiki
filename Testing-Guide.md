# Testing Guide

## Overview

The Student Information System includes automated tests to check input validation and database operations.

## Testing Framework

Google Test is used as the testing framework.

## Test Categories

### Input Validation Tests

These tests check whether student information is entered correctly. They cover valid and invalid input values.

### Database Tests

Database integration tests check the main database operations:

- Adding a student.
- Retrieving student records.
- Updating student information.
- Deleting student records.

## Running the Tests

Build the project and run the tests with:

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Continuous Integration

GitHub Actions automatically builds the project and runs the tests when changes are pushed to the repository or submitted through pull requests.