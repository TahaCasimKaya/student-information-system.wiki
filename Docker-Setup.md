# Docker Setup

## Overview

The project uses Docker to run the Student Information System and its PostgreSQL database in separate containers.

## Docker Components

- **Application Container:** Runs the C++ Student Information System.
- **PostgreSQL Container:** Stores student records.
- **Docker Network:** Allows the containers to communicate privately.
- **Named Volume:** Keeps database data persistent even if the container is stopped or removed.

## Starting the Containers

The project provides a Bash script to start the required containers:

```bash
./scripts/start.sh
```

## Stopping the Containers

To stop the containers, run:

```bash
./scripts/stop.sh
```

## Checking Container Status

Docker commands can be used to check running containers:

```bash
docker ps
```

## Data Persistence

The PostgreSQL database uses a named Docker volume called `sis-postgres-data`. This helps preserve student records when containers are restarted.