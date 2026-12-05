# Python rules

Applies to `.py` and `.pyi` files.

- **PY-1** No `Protocol` classes; interfaces are abstract classes (`abc.ABC`). An abstract class only declares methods; no implemented default methods.
- **PY-2** Services are plain classes with an explicit `__init__` storing injected collaborators as private attributes. Not dataclasses, attrs or Pydantic models; those are for data.
- **PY-3** Every function and method signature has type hints. DTOs crossing a function or layer boundary are `@dataclass` or Pydantic models, never `dict[str, Any]` or a loose tuple. `Any` and `# type: ignore` need a reason.
- **PY-4** No silent exception handling: no bare `except:`, no `except Exception: pass`, no catching broader than the code can handle. Every `except` logs with `exc_info` or re-raises as the layer's own error.
- **PY-5** No blocking calls in async code: no `requests`, `time.sleep`, sync DB or file I/O inside `async def`. Use the async client or run the call in a thread.
- **PY-6** No mutable default arguments, and no module-level state mutated at runtime (`global`).
- **PY-7** Datetimes are timezone-aware. Flag `datetime.now()` / `utcnow()` without a timezone and naive datetimes compared with aware ones.
- **PY-8** Logs use the module logger (`logging.getLogger(__name__)`), not `print`, and pass values as arguments or `extra`, not only inside an f-string, so log search can filter on them.
