# Bash Scripts

## Overview

The project includes Bash scripts to simplify Docker container management and deployment tasks.

## Available Scripts

### start.sh

Starts the application and PostgreSQL containers.

```bash
./scripts/start.sh
```

### stop.sh

Stops the running containers.

```bash
./scripts/stop.sh
```

### reset.sh

Resets the Docker environment according to the script configuration. Use this script carefully because it may remove container data.

```bash
./scripts/reset.sh
```

### push.sh

Builds and pushes the application image to Docker Hub.

```bash
./scripts/push.sh
```

## Notes

Run the scripts from the project root directory. Make sure Docker is installed and running before using them.