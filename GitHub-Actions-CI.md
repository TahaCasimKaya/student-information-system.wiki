# GitHub Actions CI

## Overview

The project uses GitHub Actions for continuous integration (CI).

## Workflow

The CI workflow automatically runs when code is pushed to the repository or when a pull request is created or updated.

## Main Steps

1. Install the required dependencies.
2. Set up the PostgreSQL test database.
3. Configure the project with CMake.
4. Build the C++ application and test programs.
5. Run automated tests using CTest.

## Benefits

- Detects build errors early.
- Runs automated tests consistently.
- Helps maintain code quality.
- Makes it easier to check changes before merging pull requests.

## Workflow File

The CI configuration is stored in:

`.github/workflows/ci.yml`