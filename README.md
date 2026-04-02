# FastAPI Clean Architecture and DDD Template

This repository is a backend template for FastAPI applications that follow a layered structure inspired by Clean Architecture and Domain-Driven Design (DDD).

The template is intended to provide a neutral starting point for new services, with clear separation between domain logic, application use cases, infrastructure details, and HTTP presentation.

## Overview

The project is organized around these goals:

- Keep business rules isolated from frameworks and persistence details.
- Make new modules easy to add without restructuring the whole codebase.
- Encourage testable use cases and explicit dependency boundaries.
- Provide a practical starting point for FastAPI services with authentication, health checks, migrations, logging, and shared utilities.

## Architecture

The codebase follows a layered approach:

- Domain: Entities, value objects, and domain services. This layer should remain independent from frameworks and external systems.
- Application: Use cases and interfaces that coordinate domain operations.
- Infrastructure: Database models, repository implementations, and external integrations.
- Presentation: FastAPI routers, request dependencies, and response schemas.
- Core: Cross-cutting concerns such as settings, security, logging, middleware, database setup, and application lifespan.

Dependencies should point inward. Presentation depends on Application, Application depends on Domain, and Infrastructure implements contracts defined closer to the core.

## Project Structure

```text
fastapi-clean-architecture-ddd-template/
|- app/
|  |- app.py
|  |- core/
|  |  |- database.py
|  |  |- exception_handler.py
|  |  |- key_management.py
|  |  |- logging.py
|  |  |- middleware.py
|  |  |- migrations.py
|  |  |- resources.py
|  |  |- security.py
|  |  `- settings.py
|  `- modules/
|     |- authentication/
|     |- blank/
|     |- example/
|     |- health/
|     |- shared/
|     `- user/
|- docs/
|- migrations/
|- scripts/
|- secrets/
|- test/
|- .env.example
|- alembic.ini
|- docker-compose.yaml
|- Dockerfile
|- Makefile
|- pyproject.toml
|- README.md
|- README-PTBR.md
`- requirements.txt
```

## Key Directories

### app/

Contains the application source code.

- `app.py`: FastAPI entry point and router registration.
- `core/`: Shared runtime concerns such as database access, middleware, exception handling, security, and configuration.
- `modules/`: Feature-oriented modules.

### app/modules/

Each module follows the same internal structure when implemented:

- `domain/`: Core business rules.
- `application/`: Use cases and ports.
- `infrastructure/`: Persistence and external adapters.
- `presentation/`: HTTP routers, schemas, and request wiring.

Current modules include:

- `authentication`: Authentication flows and token handling.
- `blank`: Empty scaffold for a new feature module.
- `example`: Demonstration module for the template structure.
- `health`: Health and readiness endpoints.
- `shared`: Shared enums, responses, and reusable abstractions.
- `user`: User-related behavior and resources.

### migrations/

Alembic migration environment and generated revision files.

### scripts/

Utility scripts that support development tasks such as key generation and directory inspection.

### test/

Test package structured to mirror the application layout.

## Development Workflow

### Requirements

- Python version compatible with `.python-version`
- `uv` for dependency and environment management
- Docker and Docker Compose if container-based execution is preferred

### Environment Configuration

1. Copy `.env.example` to `.env`.
2. Update the values for the local environment.
3. Keep secrets and private credentials out of version control.

### Install Dependencies

```bash
uv sync
```

This command creates or updates the local virtual environment and installs the versions locked for the project.

### Run the Application

```bash
uv run -- uvicorn app.app:app --reload
```

Once started, the default local endpoints are:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Run with Docker

```bash
docker-compose up --build
```

### Makefile Shortcuts

The repository includes a `Makefile` for common tasks such as:

- Starting the full stack
- Starting dependencies only
- Listing running containers
- Stopping and cleaning containers and volumes

Run `make help` if a help target is available, or inspect the `Makefile` directly for the current command list.

## Database Migrations

Alembic is used to manage schema changes.

Create a migration after model changes:

```bash
uv run -- alembic revision --autogenerate -m "describe-change"
```

Apply migrations:

```bash
uv run -- alembic upgrade head
```

## Conventions

- Prefer feature-based organization inside `app/modules/`.
- Keep business logic out of FastAPI routers.
- Define contracts in the application layer and implement them in infrastructure.
- Use explicit type hints.
- Keep test files close to the structure of the code they validate.
- Avoid leaking infrastructure concerns into the domain layer.

## Testing

Run the test suite with:

```bash
uv run -- pytest
```

Suggested test coverage includes:

- Domain entities and services
- Application use cases
- Repository behavior
- API routers and error responses

## Notes

- `README.md` and `README-PTBR.md` are intentionally aligned and kept in English for neutral project documentation.
- `.env.example` contains placeholder values only and should be replaced for real deployments.
- The template can be extended module by module without changing the overall layout.