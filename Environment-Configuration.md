# Environment Configuration

## Overview

The application uses environment variables to configure its database connection.

## Configuration Variables

The main configuration variables are:

- `DB_HOST`: PostgreSQL server address.
- `DB_PORT`: PostgreSQL server port.
- `DB_NAME`: Database name.
- `DB_USER`: Database username.
- `DB_PASSWORD`: Database password.

## Local and Docker Environments

For local execution, the database host is usually `127.0.0.1`.

When running inside Docker, the application connects to the PostgreSQL container using its Docker network service name.

## Security

The `.env` file contains local configuration and should not be uploaded to GitHub. The `.env.example` file provides a template without real credentials.

Never publish database passwords or other secrets.