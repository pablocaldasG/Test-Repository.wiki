# Overview

The project includes a `Makefile` to automate setup and common tasks. Below are the available commands and their descriptions.

## Setup the Project

### Install Dependencies and Configure the Environment

To install all required dependencies and set up the environment, run:

```sh
make requirements
```

This will:
- Create a Python virtual environment.
- Install `pip-tools`.
- Install required dependencies from `requirements.txt`.

## Development Setup

### Install Development Dependencies

To install development tools such as Bandit, Black, and Coverage, run:

```sh
make dev-setup
```

This will install:
- `bandit` (for security checks)
- `black` (for code formatting)
- `coverage` (for test coverage analysis)

Alternatively, you can install each tool individually:

```sh
make bandit
make black
make coverage
```

## Running Tests

### Execute All Test Cases

To run all unit tests, execute:

```sh
make unit-test
```

This will:
- Run `pytest` with verbose output.
- Ensure `PYTHONPATH` is correctly set.

### Run Test Coverage

To check test coverage, execute:

```sh
make check-coverage
```

## Code Quality Checks

### Run Security Tests

To run security checks using Bandit, execute:

```sh
make security-test
```

### Run Code Formatting Checks

To check code formatting using Black, execute:

```sh
make run-black
```

### Run All Checks

To execute all quality checks, including security tests, formatting, unit tests, and coverage checks, run:

```sh
make run-checks
```

This command will:
- Run security checks (`bandit`)
- Run code formatting checks (`black`)
- Execute unit tests (`pytest`)
- Check test coverage

## Makefile Commands Overview

| Command | Description |
|---------|-------------|
| `make create-environment` | Create a Python virtual environment |
| `make requirements` | Install required dependencies |
| `make bandit` | Install Bandit for security checks |
| `make black` | Install Black for code formatting |
| `make coverage` | Install Coverage for test coverage analysis |
| `make dev-setup` | Install development dependencies (bandit, black, coverage) |
| `make security-test` | Run security checks with Bandit |
| `make run-black` | Check code formatting with Black |
| `make unit-test` | Run unit tests using `pytest` |
| `make check-coverage` | Run test coverage analysis |
| `make run-checks` | Run all quality checks |
| `make all` | Execute full setup and checks (requirements, dev-setup, and run-checks) |

---

This page provides an overview of the available `Makefile` commands to help streamline development and testing within the project.
We were following this example 
[MAKEFILE example](https://github.com/northcoders/de-quotable-quotes-students/blob/main/Makefile)
