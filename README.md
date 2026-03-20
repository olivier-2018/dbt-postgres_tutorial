# dbt + PostgreSQL Tutorial

This project sets up a dbt development environment with PostgreSQL using Docker.

## Prerequisites

- Python 3.11 or higher
- [uv](https://github.com/astral-sh/uv) package manager
- Docker and Docker Compose

## Setup Instructions

### 1. Create Python 3.11 Virtual Environment with uv

```bash
# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create a Python 3.11 environment
uv venv --python 3.11 .venv

# Activate the virtual environment
source .venv/bin/activate  # On Linux/Mac
# or on Windows:
# .venv\Scripts\activate
```

### 2. Install dbt-postgres Dependencies

```bash
# Install dependencies from requirements.txt
uv pip install -r requirements.txt
```

### 3. Start PostgreSQL Container

First define you DB credentials in a .env file by copying the .env.sample file.

```bash
# Start the PostgreSQL container
docker compose up -d

# Verify PostgreSQL is running
docker  ps
```

### 4. Initialize dbt Project

```bash
# Create a new dbt project
dbt init dbt_project1

# Navigate to the project directory
cd dbt_project1

# Test the connection to PostgreSQL
dbt debug
```
**Notes:**
- A dbt project is created with 2 models located in the "example" folder.  
Those models creates a table with a column "id" and populate one row, then display the row.  
```bash
# Run the example models (inside the dbt_project1 folder)
dbt run 
```
- Logs of the dbt run are located in the 'logs' folder.
- A profile with DB creadentials and related project is create in ~/.dbt folder

### 5. Configure dbt Profiles

When running `dbt init`, you'll be prompted to configure your connection.   
Use the settings defined in your .env:

- **host**: <POSTGRES_HOST> (or <container_name> if running in Docker)
- **user**: <POSTGRES_USER>
- **password**: <POSTGRES_PASSWORD>
- **port**: 5432
- **dbname**: <POSTGRES_DB>
- **schema**: public (or your preferred schema)
- **threads**: 1

### 6. Run dbt Commands

```bash
# cd into the project folder
cd <my_project>

# Run all dbt models
dbt run

# Run selected dbt models
dbt run --select model1.sql model2.sql 

# Run dbt models by environment assuming folder structure:
# /dbt_project1/models/prod/*.sql
# /dbt_project1/models/staging/*.sql
dbt run --select staging.*

# Test data quality
dbt test

# Generate documentation
dbt docs generate
dbt docs serve
```

## Useful Commands

```bash
# Stop PostgreSQL container
docker compose down

# View PostgreSQL logs
docker compose logs postgres

# Access PostgreSQL shell
docker exec -it dbt_postgres psql -U dbt_user -d dbt_database
```

## File Structure

```
.
├── .venv/                    # Python virtual environment (created by uv)
├── requirements.txt          # Python dependencies
├── .env.sample               # Sample env varriables
├── docker-compose.yml        # PostgreSQL service configuration
├── README.md                 # This file
├── my_dbt_project            # dbt project (created with dbt init)
│   ├── README.md
│   ├── analyses
│   ├── dbt_packages
│   ├── dbt_project.yml
│   ├── logs
│   ├── macros
│   ├── models
│   ├── seeds
│   ├── snapshots
│   ├── target
│   └── tests
```

## Notes

- PostgreSQL 15.x is compatible with dbt 1.7.x
- The Docker volume `postgres_data` persists database data between container restarts
- The health check ensures PostgreSQL is ready before connecting
