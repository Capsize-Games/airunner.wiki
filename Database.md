# Database

AI Runner uses SQLAlchemy with Alembic migrations. The database layer lives in `services/src/airunner_services/database/`:

- **Models** - `services/src/airunner_services/database/models/`, inheriting from the service `BaseModel` in `services/src/airunner_services/database/base.py`
- **Session and engine** - `services/src/airunner_services/database/session.py` and `services/src/airunner_services/database/db/engine.py`
- **Migrations** - `services/src/airunner_services/database/alembic/` with config `services/src/airunner_services/database/alembic.ini`
- **Custom column helpers** - `services/src/airunner_services/database/db/column.py`, `table.py`, and `foreign_key.py`

## Engine

By default, AI Runner uses an SQLite database under `AIRUNNER_BASE_PATH` (typically `~/.local/share/.airunner/` on Linux). The default URL comes from `AIRUNNER_DB_URL` in `airunner-common`.

To use a different database, set the `AIRUNNER_DATABASE_URL` environment variable:

```bash
export AIRUNNER_DATABASE_URL="postgresql+psycopg2://user:password@hostname/database_name"
```

These URLs follow SQLAlchemy's database URL format. PostgreSQL URLs are normalized through `services/src/airunner_services/database/runtimes/postgresql_runtime.py`.

## Environment Variables

- `AIRUNNER_DATABASE_URL` - SQLAlchemy connection string for the primary database.
- `AIRUNNER_DB_TENANCY` - Tenancy mode (`single` by default); see `services/src/airunner_services/database/session.py`.

## Migrations

AI Runner uses Alembic for database migrations.

**CRITICAL:** Always pass `-c services/src/airunner_services/database/alembic.ini` to specify the config file path.

To generate migrations, run alembic from the project root:

```bash
alembic -c services/src/airunner_services/database/alembic.ini revision --autogenerate -m "Migration message"
```

Apply migrations manually with:

```bash
alembic -c services/src/airunner_services/database/alembic.ini upgrade head
```

Downgrade one revision:

```bash
alembic -c services/src/airunner_services/database/alembic.ini downgrade -1
```

## Models

### ORM models

Models are defined in `services/src/airunner_services/database/models/` and inherit from `BaseModel` (`services/src/airunner_services/database/base.py`):

```python
from airunner_services.database.base import BaseModel

class ExampleModel(BaseModel):
    ...
```

`BaseModel` provides a swappable `.objects` manager; the default `RealBaseManager` is used by the API layer. The model factory is registered via `set_objects_factory()` and must be called before any model query runs.

### Migration helpers

Migrations use the service helpers in `services/src/airunner_services/database/db/` instead of calling Alembic or SQLAlchemy directly. Generated migrations include upgrade and downgrade functions reflecting the model changes; manual edits may be required for additional checks. Refer to existing migrations under `services/src/airunner_services/database/alembic/versions/` for best practices.

### Example

This example migration adds multiple columns on upgrade and removes them on downgrade:

```python
"""add nodegraph settings

Revision ID: 904f01f8f439
Revises: 1a9e7c2de7c9
Create Date: 2025-05-17 06:08:53.850366

"""

from typing import Sequence, Union

from airunner_services.database.db import add_column, drop_column
from airunner_services.database.models.application_settings import ApplicationSettings

# revision identifiers, used by Alembic.
revision: str = "904f01f8f439"
down_revision: Union[str, None] = "1a9e7c2de7c9"
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    add_column(ApplicationSettings, "nodegraph_zoom")
    add_column(ApplicationSettings, "nodegraph_center_x")
    add_column(ApplicationSettings, "nodegraph_center_y")


def downgrade() -> None:
    drop_column(ApplicationSettings, "nodegraph_zoom")
    drop_column(ApplicationSettings, "nodegraph_center_x")
    drop_column(ApplicationSettings, "nodegraph_center_y")
```

#### Applying Migrations

Migrations are applied when the service starts (see `services/src/airunner_services/database/setup_database.py` and `bootstrap/`). You can also run them manually:

```bash
# From project root
alembic -c services/src/airunner_services/database/alembic.ini upgrade head

# Downgrade one revision
alembic -c services/src/airunner_services/database/alembic.ini downgrade -1
```

For more details on Alembic commands, see [Alembic's documentation](https://alembic.sqlalchemy.org/).
