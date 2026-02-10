# HDC Exchange Converter - Deployment Guide

This guide provides instructions for deploying the HDC Exchange Converter application using Docker.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your server.
- [Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop/Engine).
- Git for version control.

## Project Structure

The deployment relies on the following key files:
- `Dockerfile` / `Dockerfile.debian`: Instructions for building the Next.js application image.
- `docker-compose.yml`: Orchestration for the App, PostgreSQL, and Redis services.
- `.env`: Environment variables for configuration.

## Installation & Deployment

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd exchangeconv/sourcecode/frontend
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory. You can use the example below as a template:

```ini
# --- Database Configuration ---
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=exchangeconv
POSTGRES_PORT=5432
POSTGRES_HOST=postgres

# Database Connection String (Internal Docker Network)
DATABASE_URL=postgres://postgres:your_secure_password@postgres:5432/exchangeconv

# --- Redis Configuration ---
REDIS_URL=redis://redis:6379
REDIS_PORT=6379

# --- Next.js & Auth Configuration ---
NODE_ENV=production
PORT=3000

# Generate a secret with: openssl rand -base64 32
AUTH_SECRET="your_generated_auth_secret"
NEXTAUTH_SECRET="your_generated_auth_secret"
AUTH_TRUST_HOST=true

# Public URL of your application (e.g., https://converter.example.com)
NEXTAUTH_URL=http://localhost:3000
```

> **Important**: Change `POSTGRES_PASSWORD` and `AUTH_SECRET` to secure values for production.

### 3. Build and Start Services

Run the following command to build the Docker images and start the services in detached mode:

```bash
docker-compose up -d --build
```

This command will start:
- **exchangeconv-app**: The Next.js frontend application (Port 3000).
- **exchangeconv-postgres**: The PostgreSQL database (Port 5432).
- **exchangeconv-redis**: Redis for caching (Port 6379).
- **watchtower**: Automatically updates containers if new images are pushed (optional).

### 4. Database Setup

Once the containers are running, you need to push the database schema.

**Option A: Run migration from the app container (Recommended)**
```bash
docker exec -it exchangeconv-app npm run db:push
```

**Option B: Seed initial data (If required)**
```bash
docker exec -it exchangeconv-app npm run db:seed
```

## Maintenance

### Check Logs
To view logs for all services:
```bash
docker-compose logs -f
```

To view logs for a specific service (e.g., the app):
```bash
docker-compose logs -f app
```

### Stop Services
To stop all services:
```bash
docker-compose down
```

### Update Application
1. Pull the latest code:
   ```bash
   git pull origin main
   ```
2. Rebuild and restart:
   ```bash
   docker-compose up -d --build --force-recreate
   ```

## Troubleshooting

- **Database Connection Error**: Ensure the `DATABASE_URL` in `.env` matches the postgres credentials and uses `postgres` as the host (service name in docker-compose).
- **Permission Issues**: If you encounter permission errors with Docker volumes, verify folder permissions or try running with `sudo`.
