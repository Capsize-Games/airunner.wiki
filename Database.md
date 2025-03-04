By default, AI Runner uses a SQLite database which is located at `~/local/share/.airunner` on Linux. 

We use the sqlalchemy ORM. Models are defined in `src/airunner/data/models/`. All models extend from the `Base` class.

```python
From airunner.data.models.base import Base


class Foo(Base):
    ...
```

If you need to use a different database, you can do so by setting the `AI_RUNNER_DATABASE_URL` and `ASYNC_AI_RUNNER_DATABASE_URL` environment variables.

Example

```
AI_RUNNER_DATABASE_URL="postgresql+psycopg2://user:password@hostname/database_name"
```

## Modifying models

When modifying models, we must generate and run migrations.

We use alembic to maintain our migrations. 

In order to generate alembic migrations with the `autogenerate` flag we must be in the `src/airunner` directory where the `alembic.ini` file is located.

**Example**

```bash
cd src/airunner
alembic revision --autogenerate -m "Add use_grid_image_as_input and lock_input_image to OutpaintSettings"
```

After generating the migration, both `upgrade` and `downgrade` functions should automatically contain the database changes which match any changes you have made to a given model or models, however it is still be nessecary to edit the generated migration and add db inspections and exception handling. Reference existing migrations for examples on how to handle this.

Running `airunner` will automatically run the alembic migration, but you can also run `alembic upgrade head` to manually run migrations.

See alembic's documentation for more information on how to upgrade, downgrade or otherwise use alembic.