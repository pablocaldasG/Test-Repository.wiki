# Code Standards

## Naming Conventions

Following a clear and consistent naming convention makes the code more readable and maintainable.

### General Guidelines:
- Use **descriptive** and **meaningful** names.
- Use **snake_case** for variables and function names.
- Use **PascalCase** for class names.
- Use **UPPER_CASE** for constants.
- Avoid abbreviations unless they are well known.
- Keep names concise but clear.
- Prefix private variables and methods with an underscore (`_`).

### Examples:
```python
# Good
user_name = "John Doe"
def calculate_total():
    pass

class DataProcessor:
    pass

MAX_RETRIES = 5

# Bad
usrNm = "John Doe"
def calc():
    pass

class dataprocessor:
    pass

maxRetries = 5
```

## Folder Structure

```
/project_root
│── src/         # Python application code
│── terraform/   # Infrastructure-as-Code
│── tests/       # Unit and integration tests
│── ci-cd/       # Pipeline configuration
```

## Code Commenting Rules

- Write comments to **explain why**, not what the code does.
- Keep comments **concise** and **relevant**.
- Use docstrings (`""" """`) for **functions, classes, and modules**.
- Use `#` for **inline** and **block comments**.
- Remove outdated comments to avoid confusion.

### Examples:
```python
# Bad Example
x = 10  # Assign 10 to x

def add(a, b):
    return a + b  # This function adds a and b (redundant comment)

# Good Example
PI = 3.14159  # Mathematical constant used for circle calculations

def calculate_area(radius):
    """Returns the area of a circle given its radius."""
    return PI * radius ** 2
```

## Formatting Rules

- Use **Black** for Python code formatting to ensure consistency.
- Run Black before committing code.
- Indentation: **4 spaces, no tabs**.
- Keep line length **≤ 88 characters**.
- Avoid unnecessary blank lines.

### Example:
```bash
black src/ tests/
```

## Testing Standards

- Use **pytest** for writing and running tests.
- Store all tests in the `tests/` directory.
- Use **moto** to mock AWS services.
- Each function/class should have at least one test.
- Run tests before pushing code.

### Example Test:
```python
import pytest
from src.calculator import add

def test_add():
    assert add(2, 3) == 5
```

---

This document will be updated as needed. Follow these guidelines to ensure clean and maintainable code.