This guide explains how to set up and run the Engineering Knowledge Advisor locally.

The recommended setup uses Docker Compose to start all required services. This means you do not need to install Python, Node.js, PostgreSQL, or MinIO separately.

https://github.com/user-attachments/assets/f2ef7ee5-257a-4a13-8c14-6292911ef833

## Prerequisites

Before getting started, make sure you have installed:

- **Git** – for cloning and managing the repository
- **Docker Desktop** (Windows/macOS) or **Docker Engine** with the Docker Compose plugin (Linux)
- At least 8GB of RAM

Verify your installations:

```bash
git --version
docker --version
docker compose version
```

Make sure Docker is running before continuing.

## 1. Clone the Repository

Clone the project repository and navigate into the project directory:

```bash
git clone https://github.com/amosproj/amos2026ws02-engineering-knowledge-advisor.git

cd amos2026ws02-engineering-knowledge-advisor
```

## 2. Configure Environment Variables

The application uses environment variables for local configuration.

Create your local `.env` file by copying the provided `.env.example`:

**Linux / macOS:**
```bash
cp .env.example .env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
```

Open the `.env` file and configure the required values.

This file contains configuration for services such as:

- PostgreSQL database
- MinIO object storage
- Frontend development mode

### Frontend Configuration

The `WEB_PROFILE` variable determines how the frontend is served:

| Value | Description |
|---|---|
| `dev` | Runs the frontend using Vite with hot reload. |
| `prod` | Serves the production frontend build through Nginx. |

Set `WEB_PROFILE=dev` if you want to actively develop the frontend.

If omitted, the production profile is used.

## 3. Start the Application

Start the application:

```bash
docker compose up --build
```

Docker Compose automatically:

1. Pulls the required Docker images
2. Builds the frontend and backend containers
3. Creates the required network and persistent volumes
4. Starts the application services and infrastructure
5. Displays the service logs

The first startup may take several minutes.

### Run in the Background

Alternatively, start the application in detached mode:

```bash
docker compose up --build -d
```

To view the logs:

```bash
docker compose logs -f
```

To check the status of the services:

```bash
docker compose ps
```

## 4. Access the Application

Once all services are running, the application should be available at:

| Service | URL |
|---|---|
| Frontend | http://localhost:8080 |
| API Health Check | http://localhost:8080/api/health/live |

The API health check should return:

```json
{
  "status": "ok"
}
```

This confirms that the API is running and that Nginx can forward requests to the backend.

## 5. Stop the Application

To stop the application, run:

```bash
docker compose down
```

This stops and removes the containers and network. Persistent volumes are preserved, so your local database and object-storage data remain available.

To stop the services without removing the containers:

```bash
docker compose stop
```

To start stopped services again:

```bash
docker compose start
```

**Warning:** If you want to completely reset your local environment, you can remove the volumes as well:

```bash
docker compose down -v
```

This permanently deletes the data stored in the Compose-managed database and object-storage volumes. Only use this command if you intentionally want to reset your local data.

## 6. Optional: Local Development Without Docker

Docker Compose is the recommended way to run the complete application.

However, you can also run the frontend and backend independently during development.

### Frontend

Requirements:
- Node.js
- npm

Navigate to the frontend directory:

```bash
cd apps/web
```

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Frontend tests can be executed with:

```bash
npm test
```

To run tests in watch mode:

```bash
npm run test:watch
```

### Backend

Requirements:
- Python
- uv

Install backend dependencies:

```bash
uv sync --directory apps/api
```

Start the API using the project's configured development command:

```bash
uv run --directory apps/api uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The backend is then available at:

http://127.0.0.1:8000

Note that local backend execution may require additional configuration and running external services, such as PostgreSQL and MinIO.

## Troubleshooting

### Docker is not running

Make sure Docker Desktop or the Docker Engine is running.

Verify the connection:

```bash
docker info
```

### A container fails to start

Check the status of all services:

```bash
docker compose ps
```

Inspect the logs:

```bash
docker compose logs --tail 100
```

### A port is already in use

If the application cannot start because port `8080` is occupied, check which process is using the port or change the published port in `compose.yaml`.

### Environment configuration errors

Make sure:
- The `.env` file exists in the repository root
- All required environment variables are configured
- Variable names match those referenced in `compose.yaml`

For more information, see the [Docker Compose documentation](https://docs.docker.com/compose/).

---

For more information about the individual components, continue with the [System Components](System-Components) documentation.
