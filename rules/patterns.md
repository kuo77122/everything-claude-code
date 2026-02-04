# Common Patterns

## API Response Format

```python
from __future__ import annotations

from typing import Generic, Optional, TypeVar

from pydantic import BaseModel


T = TypeVar("T")


class ApiMeta(BaseModel):
    """Pagination metadata returned alongside an API response."""

    total: int
    page: int
    limit: int


class ApiResponse(BaseModel, Generic[T]):
    """Standard API response envelope used across services."""

    success: bool
    data: Optional[T] = None
    error: Optional[str] = None
    meta: Optional[ApiMeta] = None
```

## Custom Hooks Pattern

```python
from __future__ import annotations

import threading
from collections.abc import Callable
from typing import Any, Optional, TypeVar


T = TypeVar("T")


def debounce(delay_seconds: float) -> Callable[[Callable[..., T]], Callable[..., None]]:
    """Create a decorator that debounces calls to the wrapped function.

    The wrapped function will only be invoked after ``delay_seconds`` of inactivity.
    """

    def decorator(func: Callable[..., T]) -> Callable[..., None]:
        """Wrap ``func`` so that rapid calls are coalesced into one."""
        timer: Optional[threading.Timer] = None

        def wrapper(*args: Any, **kwargs: Any) -> None:
            """Schedule ``func`` to run after the debounced interval."""
            nonlocal timer
            if timer is not None:
                timer.cancel()
            timer = threading.Timer(delay_seconds, func, args=args, kwargs=kwargs)
            timer.start()

        return wrapper

    return decorator
```

## Repository Pattern

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from collections.abc import Mapping
from typing import Generic, Optional, TypeVar


T = TypeVar("T")
CreateDto = Mapping[str, object]
UpdateDto = Mapping[str, object]
Filters = Mapping[str, object]


class Repository(ABC, Generic[T]):
    """Abstract repository interface for working with entities of type ``T``."""

    @abstractmethod
    def find_all(self, filters: Optional[Filters] = None) -> list[T]:
        """Return all entities that match the optional ``filters``."""

    @abstractmethod
    def find_by_id(self, entity_id: str) -> Optional[T]:
        """Return the entity with the given identifier, if it exists."""

    @abstractmethod
    def create(self, data: CreateDto) -> T:
        """Persist a new entity created from ``data`` and return it."""

    @abstractmethod
    def update(self, entity_id: str, data: UpdateDto) -> T:
        """Update the entity identified by ``entity_id`` with ``data``."""

    @abstractmethod
    def delete(self, entity_id: str) -> None:
        """Delete the entity identified by ``entity_id``."""
```

## Skeleton Projects

When implementing new functionality:
1. Search for battle-tested skeleton projects
2. Hexagonal Architecture pattern with Clean Architecture is highly recommended
3. Use parallel agents to evaluate options:
   - Security assessment
   - Extensibility analysis
   - Relevance scoring
   - Implementation planning
4. Clone best match as foundation
5. Iterate within proven structure
