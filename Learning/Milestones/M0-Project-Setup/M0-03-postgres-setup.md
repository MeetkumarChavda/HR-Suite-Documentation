# Task M0-03: PostgreSQL Setup

**Type:** DB
**Status:** NOT_STARTED
**Depends On:** None

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Docker & Docker Compose (containers = isolated environments)
- [ ] PostgreSQL basics (what is a database, connecting, basic SQL)
- [ ] Environment variables for configuration

### Resources
- [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/) — Understand `docker-compose.yml` (10 min)
- [PostgreSQL Tutorial: Connect](https://www.postgresqltutorial.com/postgresql-getting-started/connect-to-postgresql-database/) (5 min)
- Read `Concepts/02-PostgreSQL-Fundamentals.md` — Section 1 (Data Types)

### Self-Check
1. What's the difference between a Docker container and a virtual machine?
2. What does `docker compose up -d` do? What does `-d` mean?
3. Why do we mount a volume for PostgreSQL data?

---

## 2. Scope

### What This Task Produces
- `docker-compose.yml` with PostgreSQL 16 service
- `.env.example` with database connection variables
- `.env` (gitignored) with actual local values
- Database accessible via `psql`
- Data persists between container restarts (volume)

### What This Task Does NOT Do
- No tables created (that's M0-04 onward)
- No Go database connection (that's M0-05)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `docker-compose.yml` | PostgreSQL service definition |
| CREATE | `.env.example` | Template for environment variables |
| CREATE | `.env` | Local environment (gitignored) |
| MODIFY | `.gitignore` | Ensure .env is ignored |

---

## 3. Dependencies

### Global Dependencies
| Dependency | Check | Why |
|------------|-------|-----|
| Docker | `docker --version` | Container runtime |
| Docker Compose | `docker compose version` | Multi-container orchestration |
| psql | `psql --version` | PostgreSQL client for testing |

---

## 4. Implementation Flow

### Step-by-Step
1. **Create docker-compose.yml**
2. **Create .env.example** with template values
3. **Copy to .env** with actual local values
4. **Add .env to .gitignore**
5. **Start PostgreSQL** — `docker compose up -d`
6. **Verify connection** — `psql` connect

### docker-compose.yml
```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: hrsuite-db
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ${DB_NAME:-hrsuite}
      POSTGRES_USER: ${DB_USER:-hrsuite}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-hrsuite_local}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-hrsuite}"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

### .env.example
```bash
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hrsuite
DB_USER=hrsuite
DB_PASSWORD=hrsuite_local
DB_SSLMODE=disable
DATABASE_URL=postgres://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:${DB_PORT}/${DB_NAME}?sslmode=${DB_SSLMODE}

# Server
PORT=8080
```

### Data Flow
```
docker compose up -d → PostgreSQL container starts → port 5432 exposed → psql can connect
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Port 5432 already in use | Container fails to start | Stop existing PG or use different port |
| Docker not running | `docker compose up` fails | Start Docker daemon first |
| Data loss after restart | Data persists via volume | Volume `pgdata` is mounted |
| Wrong password | `psql` auth fails | Check .env matches docker-compose |

---

## 6. Testing

### How to Verify It Works
- [ ] `docker compose up -d` starts without errors
- [ ] `docker compose ps` shows postgres container "healthy"
- [ ] `psql -h localhost -U hrsuite -d hrsuite` connects successfully
- [ ] Run `SELECT version();` in psql — shows PostgreSQL 16.x
- [ ] `docker compose down` stops cleanly
- [ ] `docker compose up -d` again — data from previous session still there (volume)

### Test Commands
```bash
docker compose up -d
docker compose ps
psql -h localhost -U hrsuite -d hrsuite -c "SELECT version();"
# Enter password from .env
```

---

## 7. Done Checklist

- [ ] Docker Compose file with PostgreSQL 16
- [ ] .env.example with all variables documented
- [ ] .env created locally (gitignored)
- [ ] PostgreSQL starts and accepts connections
- [ ] Volume persists data across restarts
- [ ] Committed: "M0-03: add PostgreSQL 16 Docker Compose setup"
- [ ] Updated TRACKER.md
