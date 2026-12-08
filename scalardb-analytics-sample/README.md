# ScalarDB Analytics Sample

## Setup

### 1. Start services

```bash
docker compose up -d --wait
```

This command will start all services and automatically load sample data on the first run.

### 2. Create catalog

```bash
docker compose run --rm scalardb-analytics-cli catalog create --catalog sample_catalog
```

### 3. Register data sources

```bash
# Register ScalarDB data source
docker compose run --rm scalardb-analytics-cli data-source register \
  --catalog sample_catalog \
  --data-source scalardb \
  --provider-file /config/data-sources/scalardb.json

# Register PostgreSQL data source
docker compose run --rm scalardb-analytics-cli data-source register \
  --catalog sample_catalog \
  --data-source postgres \
  --provider-file /config/data-sources/postgres.json
```

### 4. Run Spark SQL

```bash
docker compose run --rm spark-sql
```

## Query examples

```sql
-- List catalogs
SHOW CATALOGS;

-- Use ScalarDB catalog
USE sample_catalog;

-- Query ScalarDB tables
SELECT * FROM scalardb.mysqlns.orders LIMIT 10;
SELECT * FROM scalardb.cassandrans.lineitem LIMIT 10;

-- Query PostgreSQL tables
SELECT * FROM postgres.sample_ns.customer LIMIT 10;
```

## Stop services

```bash
docker compose down
```
