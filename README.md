# Customer Data Pipeline

A 3-service Docker pipeline: Flask mock server, FastAPI ingestion service, and PostgreSQL.

## Architecture

```
Flask :5000  -->  FastAPI :8000  -->  PostgreSQL :5432
(JSON data)       (ingest/query)      (storage)
```

## Quick Start

```bash
# Build and start all services
docker-compose up -d

# Check all services are running
docker-compose ps
```

## Testing

### Flask Mock Server

```bash
# Health check
curl http://localhost:5000/api/health

# Get paginated customers
curl "http://localhost:5000/api/customers?page=1&limit=5"

# Get single customer
curl http://localhost:5000/api/customers/CUST001
```

### FastAPI Pipeline Service

```bash
# Health check
curl http://localhost:8000/api/health

# Ingest data from Flask into PostgreSQL
curl -X POST http://localhost:8000/api/ingest

# Get paginated customers from DB
curl "http://localhost:8000/api/customers?page=1&limit=5"

# Get single customer from DB
curl http://localhost:8000/api/customers/CUST001
```

## Project Structure

```
project-root/
├── docker-compose.yml
├── README.md
├── mock-server/
│   ├── app.py
│   ├── data/customers.json
│   ├── Dockerfile
│   └── requirements.txt
└── pipeline-service/
    ├── main.py
    ├── models/customer.py
    ├── services/ingestion.py
    ├── database.py
    ├── Dockerfile
    └── requirements.txt
```

## Notes

- `POST /api/ingest` handles full pagination automatically; re-running it upserts existing records.
- FastAPI auto-creates the `customers` table on startup via SQLAlchemy.
- Docker Compose health checks ensure PostgreSQL is ready before dependent services start.
