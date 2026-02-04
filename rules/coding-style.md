# Coding Style

## File Organization

MANY SMALL FILES > FEW LARGE FILES:
- High cohesion, low coupling
- 200-400 lines typical, 800 max
- Extract utilities from large components
- Organize by feature/domain, not by type

## Error Handling

ALWAYS handle errors comprehensively.

Write custom error classes for domain-specific errors.

```python
class DomainError(Exception):
    """Base exception for all domain-specific errors."""
    pass

class NotFoundError(DomainError):
    """Raised when a requested resource is not found."""
    pass

class ConflictError(DomainError):
    """Raised when a resource conflict occurs."""
    pass

class BadRequestError(DomainError):
    """Raised when a bad request is made."""
    pass
```

## Python Style Essentials

### Imports
```python
# Standard library
import os
from pathlib import Path

# Third-party
import numpy as np

# Application
from myproject import utils
```
- Absolute imports only, alphabetized within groups
- **Application imports**: Prefer module imports (`from myproj import utils`) to avoid circular deps.
- **Third-party/Std**: Class imports ok (`from pathlib import Path`, `from pydantic import BaseModel`).

### Type Annotations
```python
def process(items: list[str], config: dict[str, Any] | None = None) -> int:
    """Process items with optional config."""
    if config is None:
        config = {}
    return len(items)
```
- Use built-in types: `list`, `dict`, `set`, `tuple` (not `typing.List`)
- Annotate all public functions
- Never use mutable defaults: `= None` then check inside

### Naming

| Type | Style | Example |
|------|-------|---------|
| module | `lower_under` | `my_module.py` |
| class | `CapWords` | `MyClass` |
| function/method | `lower_under` | `do_thing()` |
| constant | `UPPER_UNDER` | `MAX_SIZE` |
| private | `_leading` | `_internal` |

### Docstrings (Google style)
```python
def fetch_data(url: str, timeout: int = 30) -> dict[str, Any]:
    """Fetch data from URL.

    Args:
        url: The endpoint URL.
        timeout: Request timeout in seconds.

    Returns:
        Parsed JSON response as dict.

    Raises:
        ConnectionError: If request fails.
    """
```

### Key Rules
- **f-strings** for string interpolation
- **Logging**: Use Loguru: `logger.info("Item {}", item)` (lazy `{}`)
- **Implicit false**: `if not items:` not `if len(items) == 0:`
- **Comprehensions**: keep simple, use loop if complex
- **Exceptions**: catch specific, never bare `except:`
- **Empty `__init__.py`**: no code in `__init__.py` files

### Preferred Libraries

| Purpose | Library |
|---------|---------|
| Data validation | `pydantic` |
| Logging | `loguru` |
| Testing | `pytest`, `pytest-mock` |

### Common Patterns

```python
# Property
@property
def area(self) -> float:
    return self._side ** 2

# Ternary
x = "yes" if condition else "no"

# Main guard
if __name__ == "__main__":
    main()
```

## Code Quality Checklist

Before marking work complete:
- [ ] Code is readable and well-named
- [ ] Functions are small (<50 lines)
- [ ] Files are focused (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling
- [ ] No console.log statements
- [ ] No hardcoded values
- [ ] No mutation (immutable patterns used)
