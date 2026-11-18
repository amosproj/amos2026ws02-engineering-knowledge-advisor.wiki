# Technology Stack Overview

| Component                    | Technology               | Purpose                                       |
| ---------------------------- | ------------------------ | --------------------------------------------- |
| Frontend                     | React, TypeScript, Vite  | Web user interface                            |
| Web server                   | Nginx                    | Serves the frontend and forwards API requests |
| Backend                      | Python, FastAPI, Uvicorn | REST API                                      |
| Database                     | PostgreSQL 16            | Persistent relational data                    |
| Vector search                | pgvector                 | Foundation for vector similarity search       |
| Object storage               | MinIO                    | Local S3-compatible document storage          |
| Containerization             | Docker                   | Builds and runs application containers        |
| Orchestration                | Docker Compose           | Configures and connects the services          |
| Python dependency management | uv                       | Manages backend dependencies and the lockfile |
| CAD file parsing             | cadquery-ocp             | Parses STEP files & extracts structure        |

# System Components
The Engineering Knowledge Advisor uses a containerized service architecture orchestrated via Docker Compose which include the following services.

## Web Frontend (`web`)
- **Responsibilities:**
  - Provides the browser-based interface for uploading CAD files, navigating the hierarchical machine structure, and inspecting element metadata
  - Renders interactive 3D visualizations of machines and assemblies
  - Enables engineers to assign **Function Tags** to assembly groups and attach free-text **Knowledge Items** (with author attribution) to specific elements
  - Hosts the search interface and conversational AI assistant view *(planned post-mid-project milestone)*
- **Key Technologies:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui / Radix UI, TanStack Router/Query

## Backend API Service (`api`)
- **Responsibilities:**
  - Exposes a typed REST API documented via an OpenAPI specification (`openapi.json`)
  - Coordinates CAD file uploads to object storage, element tree retrieval, metadata enrichment, and knowledge item CRUD operations
  - Enforces domain validation rules and interacts with the database and object store
  - **LLM Adapter (Internal Module):**
    - Provides a unified adapter interface inside the backend that decouples application logic from specific open-source LLM providers and hosting endpoints
    - Handles prompt formatting, request routing, and response parsing for downstream AI features
  - **Knowledge Retrieval *(Placeholder — Not Yet Implemented)*:**
    - Planned retrieval layer that will combine relational machine hierarchies, metadata filters, and `pgvector` similarity search (RAG / knowledge-graph retrieval) to supply grounded engineering context to the LLM Adapter
- **Key Technologies:** Python, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2, `httpx`, and `boto3`

## CAD File Worker Service (`cad-file-worker`)
- **Responsibilities:**
  - Runs as a dedicated background worker service built from the backend codebase to handle compute-intensive 3D CAD processing asynchronously without blocking API requests
  - Reads uploaded 3D CAD exchange files (`.stp` / `.step`) from object storage and extracts the assembly hierarchy and component metadata
  - Parses the STEP files and processes them
  - Converts STEP file to GLB file for frontend machine view
- **Key Technologies:** Python, `cadquery-ocp` (OpenCascade Python bindings), `vtk`, `numpy`, SQLAlchemy 2, and `boto3`.

## Database Migration Service (`migrate`)
- **Responsibilities:**
  - Runs as a dedicated initialization/lifecycle service built from the backend codebase
  - Applies versioned database schema migrations and enables required extensions (such as `pgvector`) on startup before the API and worker services accept traffic
- **Key Technologies:** Python, Alembic, SQLAlchemy 2, and `psycopg`

## Relational & Vector Database (`db`)
- **Responsibilities:**
  - Persists imported machine trees, element hierarchies, metadata, function tags, and machine-scoped knowledge items
  - Provides vector storage capabilities via `pgvector` to support semantic retrieval once the Knowledge Retrieval layer is implemented
- **Key Technologies:** PostgreSQL with `pgvector` extension

## Object Storage (`minio`)
- **Responsibilities:**
  - Stores raw uploaded CAD files and derived 3D mesh/visualization artifacts
- **Key Technologies:** MinIO