By default, AI Runner uses a SQLite database which is located at `~/local/share/.airunner` on Linux. 

We use the sqlalchemy ORM. Models are defined in `src/airunner/data/models/`. All models extend from the `Base` class.

```python
From airunner.data.models.base import Base


class Foo(Base):
    ...
```

If you need to use a different 

This can be changed by setting the AI_RUNNER_DATABASE_URL and ASYNC_AI_RUNNER_DATABASE_URL environment variables.

Example

AI_RUNNER_DATABASE_URL="postgresql+psycopg2://user:password@hostname/database_name"

Models use SQL Alchemy and [are defined here.](https://github.com/Capsize-Games/airunner/blob/master/src/airunner/data/models/settings_models.py)

We use alembic to maintain our migrations. 

## Modifying models

When modifying models, we must generate and run migrations.

In order to generate alembic migrations with the `autogenerate` flag we must be in the `src/airunner` directory where the `alembic.ini` file is located.

**Example**

```bash
cd src/airunner
alembic revision --autogenerate -m "Add use_grid_image_as_input and lock_input_image to OutpaintSettings"
```

After generating the migration, ensure that both `upgrade` and `downgrade` functions are set correctly

**Example**

```python
def upgrade() -> None:
    try:
        with op.batch_alter_table('outpaint_settings') as batch_op:
            batch_op.add_column(sa.Column('use_grid_image_as_input', sa.Boolean(), nullable=True))
            batch_op.add_column(sa.Column('lock_input_image', sa.Boolean(), nullable=True))
    except sqlite.DatabaseError:
        pass



def downgrade() -> None:
    try:
        with op.batch_alter_table('outpaint_settings') as batch_op:
            batch_op.drop_column('use_grid_image_as_input')
            batch_op.drop_column('lock_input_image')
    except sqlite.DatabaseError:
        pass
```

Running `airunner` will automatically run the alembic migration