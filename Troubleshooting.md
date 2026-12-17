# Troubleshooting

## Overview

This page describes common problems that may occur when building or running the Student Information System.

## Docker Is Not Running

If Docker commands fail, check whether the Docker service is running:

```bash
sudo systemctl status docker
```

## Build Errors

If the project cannot be built, check that the required dependencies are installed. Then configure and build again:

```bash
cmake -S . -B build
cmake --build build
```

## Database Connection Errors

If the application cannot connect to PostgreSQL, check the database host, port, name, username, and password in your environment configuration.

Also make sure the PostgreSQL container or service is running.

## Tests Fail

Run the tests with:

```bash
ctest --test-dir build --output-on-failure
```

Read the error output to identify which test failed.

## Additional Help

Check the README.md and INSTALL.md files for setup instructions and project documentation.