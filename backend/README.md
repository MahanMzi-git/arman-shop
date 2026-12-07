# Backend

Django project configuration lives in `config/`. Business capabilities live in `modules/`.

Each module should expose a small public interface (for example `api/`, `services/`, or `contracts.py`) and keep implementation details private to that module. Do not make `config/` a home for business logic.
