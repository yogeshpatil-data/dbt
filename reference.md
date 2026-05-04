# 🚀 DBT MASTER GUIDE (FINAL • STAFF LEVEL • ULTRA DEEP)

---

# 1. WHAT DBT REALLY IS (BEYOND BASIC)

dbt (data build tool) is a SQL-first transformation framework that enables you to define data transformations as code.
It compiles Jinja-templated SQL into executable SQL and runs it inside your data warehouse (Snowflake, BigQuery, etc.).

Key understanding:
- dbt does NOT move data → it transforms data already present in warehouse
- dbt builds DAG internally using `ref()`
- dbt manages lineage, testing, documentation, and deployment

---

# 2. DBT EXECUTION FLOW (INTERNALS)

When you run `dbt run`, internally:

1. Parses project files
2. Builds DAG using `ref()`
3. Compiles Jinja → raw SQL
4. Resolves dependencies
5. Executes models in correct order

Example:
```bash
dbt run --select orders
```

This runs all upstream dependencies automatically.

---

# 3. PROJECT STRUCTURE (PRODUCTION STANDARD)

```
models/
  staging/
  intermediate/
  marts/
macros/
tests/
snapshots/
seeds/
dbt_project.yml
profiles.yml
```

Explanation:
- staging → raw cleaned data
- intermediate → transformations
- marts → business-ready datasets

---

# 4. MODELS (DEEP)

Models are SELECT statements compiled into tables/views.

Example:
```sql
SELECT
  id,
  name,
  created_at
FROM {{ ref('stg_customers') }}
```

Key:
- `ref()` creates dependency graph
- dbt automatically orders execution

---

# 5. MATERIALIZATIONS (DETAILED)

Controls how dbt stores results.

## view
- Lightweight
- Always recomputed

## table
- Fully rebuilt every run

## incremental
- Processes only new/changed data

## ephemeral
- Not created physically
- Inlined as CTE

Example:
```sql
{{ config(materialized='incremental') }}
```

---

# 6. INCREMENTAL MODELS (CRITICAL)

Used for large datasets to avoid full refresh.

Example:
```sql
{{ config(materialized='incremental') }}

SELECT * FROM source_table

{% if is_incremental() %}
WHERE updated_at > (SELECT MAX(updated_at) FROM {{ this }})
{% endif %}
```

Important:
- Must handle late-arriving data
- Must ensure idempotency

---

# 7. MACROS (ADVANCED)

Macros are reusable SQL logic using Jinja.

Example:
```sql
{% macro add_prefix(column) %}
  CONCAT('prefix_', {{ column }})
{% endmacro %}
```

Usage:
```sql
SELECT {{ add_prefix('name') }}
```

Advanced:
- Adapter macros
- Dispatch mechanism
- Package macros

---

# 8. SNAPSHOTS (SCD TYPE 2)

Used to track historical changes.

Example:
```sql
{% snapshot customer_snapshot %}
{{
  config(
    target_schema='snapshots',
    unique_key='id',
    strategy='timestamp',
    updated_at='updated_at'
  )
}}

SELECT * FROM raw.customers

{% endsnapshot %}
```

Result:
- Maintains history with `valid_from`, `valid_to`

---

# 9. TESTING (ENTERPRISE LEVEL)

## Generic Tests
Defined in YAML.

```yaml
columns:
  - name: id
    tests:
      - unique
      - not_null
```

## Custom Tests

```sql
SELECT *
FROM {{ ref('orders') }}
WHERE amount < 0
```

Best Practice:
- Every model must have tests
- Critical columns must have constraints

---

# 10. YAML CONFIG (DEEP)

Defines metadata, tests, documentation.

Example:
```yaml
version: 2

models:
  - name: orders
    description: "Orders table"
    columns:
      - name: id
        tests:
          - unique
```

---

# 11. DBT COMMANDS (FULL)

```bash
dbt run
dbt test
dbt seed
dbt snapshot
dbt compile
dbt debug
dbt docs generate
dbt docs serve
```

Explanation:
- compile → see generated SQL
- debug → validate connection

---

# 12. SEEDS

Used to load static CSV data.

Example:
```bash
dbt seed
```

Use cases:
- lookup tables
- static configs

---

# 13. PROFILES (CONNECTION MANAGEMENT)

Defines warehouse connections.

Example:
```yaml
my_profile:
  outputs:
    dev:
      type: snowflake
      account: xxx
      user: xxx
      password: xxx
```

---

# 14. DEPENDENCY GRAPH

dbt automatically builds DAG using `ref()`.

Example:
```sql
SELECT * FROM {{ ref('orders') }}
```

Ensures:
- correct execution order
- lineage tracking

---

# 15. ARTIFACTS (VERY IMPORTANT)

dbt generates:

- manifest.json → DAG + metadata
- run_results.json → execution results

Used for:
- CI/CD
- debugging
- lineage tools

---

# 16. PERFORMANCE OPTIMIZATION

- Use incremental models
- Avoid SELECT *
- Partition data
- Use warehouse clustering

---

# 17. PRODUCTION BEST PRACTICES

- Layered architecture (staging → marts)
- Strict testing
- Modular SQL
- Version control (Git)
- CI/CD integration

---

# 18. REAL PIPELINE (INDUSTRY)

S3 → Snowflake → dbt → BI

Airflow triggers dbt runs:
```bash
dbt run --models marts
```

---

# 19. DBT + AIRFLOW INTEGRATION

Airflow triggers dbt CLI or dbt Cloud jobs.

Example:
```python
BashOperator(
    task_id="run_dbt",
    bash_command="dbt run"
)
```

---

# 20. FINAL MENTAL MODEL

dbt = Transformation layer  
Airflow = Orchestration  
Snowflake = Compute + Storage  

Separation is key for scalability.

---

# END (FINAL MASTER GUIDE)
