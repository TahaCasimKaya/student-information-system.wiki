# Installation Guide

## Requirements

Before installing the project, make sure the following tools are available:

- Ubuntu 22.04 or compatible Linux distribution
- C++ compiler supporting C++17
- CMake
- PostgreSQL
- libpqxx
- Git
- Docker (optional)

## Clone the Repository

```bash
git clone https://github.com/TahaCasimKaya/student-information-system.git
cd student-information-system
```

## Install Dependencies

```bash
sudo apt update
sudo apt install build-essential cmake pkg-config libpq-dev libpqxx-dev libgtest-dev postgresql-client
```

## Build the Project

```bash
cmake -S . -B build
cmake --build build
```

## Run Tests

```bash
ctest --test-dir build --output-on-failure
```

## Notes

Configure the required database environment variables before running database integration tests. Never upload real passwords or `.env` files to GitHub.