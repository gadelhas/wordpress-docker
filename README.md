# wp-docker

A production-ready Docker template for WordPress using MariaDB.

## Stack

- **WordPress** (latest)
- **MariaDB** (latest)

## Getting Started

1. Copy the example env file and fill in your values:
   ```bash
   cp .env.example .env
   ```

2. Start the containers:
   ```bash
   docker compose up -d
   ```

3. Open [http://localhost:8080](http://localhost:8080) to complete the WordPress setup.

## Environment Variables

| Variable | Description |
|---|---|
| `MARIADB_ROOT_PASSWORD` | MariaDB root password |
| `MARIADB_DATABASE` | Database name |
| `MARIADB_USER` | Database user |
| `MARIADB_PASSWORD` | Database password |

## Project Structure

```
├── docker-compose.yml
├── php.ini               # Custom PHP configuration
└── wp-content/
    ├── mu-plugins/
    ├── plugins/
    ├── themes/
    └── uploads/
```

## Usage

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f
```
