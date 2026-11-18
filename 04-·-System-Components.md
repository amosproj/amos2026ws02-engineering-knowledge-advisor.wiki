# Frontend (`web`)
* **Responsibilities:**
  * Provides the browser-based interface for uploading CAD files, navigating the hierarchical machine structure (`Machine → Module → Sub-module → Part`), and inspecting element metadata.
  * Renders interactive 3D visualizations of machines and assemblies.
  * Enables engineers to assign **Function Tags** to assembly groups and attach free-text **Knowledge Items** (with author attribution) to specific elements.
  * Hosts the search interface and conversational AI assistant view *(post-mid-project milestone)*.
* **Key Technologies:** React 19, TypeScript, Vite (with hot reload in dev), Tailwind CSS v4, shadcn/ui / Radix UI, TanStack Router, and TanStack Query.

# Backend API Service (`api`)
* **Responsibilities:**
  * Exposes a typed REST API documented via an OpenAPI specification (`openapi.json`).
  * Coordinates CAD file ingestion, element tree traversal, metadata enrichment, and knowledge item CRUD operations.
  * Manages database migrations and enforces domain validation rules.
  * **CAD & 3D Processing Module (Internal):**
    * Reads uploaded 3D CAD exchange files (`.stp` / `.step`, with `.iam` and `.jt` planned) and extracts the assembly hierarchy and component metadata.
    * Classifies elements into **Machines** (`G00`), **Main/Sub-Assemblies** (`801–899`), **Manufactured Parts** (`001–599`), and **Purchased Assemblies** (`600–799`, treated as leaf parts), while filtering out temporary **Working Assemblies** (`900–999`).
    * Groups identical component occurrences (`:1`, `:2`, etc.) and generates lightweight 3D visualization assets for the frontend viewer.
  * **LLM Adapter *(Planned / In Integration)*:**
    * Internal backend module that decouples the application from specific model hosting providers via a unified adapter interface.
    * Retrieves relevant machine structures, metadata, and captured engineering knowledge from PostgreSQL/`pgvector` to answer engineer queries via an external open-source LLM provider.
* **Key Technologies:** Python, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2, Alembic, `cadquery-ocp`, `vtk`, `numpy`, and `httpx`.

# Relational & Vector Database (`PostgreSQL + pgvector`)
* **Responsibilities:**
  * Persists imported machine trees, element hierarchies, Bosch drawing numbers/metadata, function tags, and machine-scoped knowledge items.
  * Stores vector embeddings via `pgvector` to support semantic retrieval and knowledge-graph/RAG queries for the AI assistant.
* **Key Technologies:** PostgreSQL with `pgvector` extension, accessed via `psycopg` (v3) and SQLAlchemy.

# Object Storage (`S3-Compatible Storage`)
* **Responsibilities:**
  * Stores raw uploaded CAD files and derived 3D mesh/visualization artifacts separately from relational metadata.
* **Key Technologies:** S3-compatible object store integrated via `boto3`.