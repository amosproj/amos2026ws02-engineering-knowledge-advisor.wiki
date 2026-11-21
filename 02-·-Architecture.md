# 02 · Architecture

## 1. Purpose and Scope

This page describes how the Engineering Knowledge Advisor (EKA) is structured as a system: its architectural boundaries, service relationships, communication paths, and main data flows.

## 2. Architectural Style

EKA uses a **containerized, multi-service web application architecture**. The application is split into independently runnable services with distinct responsibilities:

- The **web frontend** provides the browser-based user interface
- The **Nginx web server** serves the production frontend and reverse-proxies API requests
- The **backend API** handles application requests and coordinates access to persistent data and object storage
- The **CAD file worker** performs compute-intensive CAD processing asynchronously, outside the request/response path
- The **database migration service** applies schema migrations before application services start
- **PostgreSQL** stores structured application data and provides the `pgvector` extension for planned semantic retrieval
- **MinIO** stores uploaded CAD files and derived artifacts

Docker Compose connects and orchestrates these services in the local and staging environments. Service-specific implementation details are documented on the [System Components](04-%C2%B7-System-Components) page.

## 3. High-Level System Architecture

```mermaid
flowchart TB
    User([Engineer]) --> Browser["Browser"]

    subgraph Layout[" "]
        direction LR

        subgraph Runtime["Docker Compose Environment"]
            direction TB

            Nginx["Nginx Reverse Proxy"]
            Frontend["Web Frontend"]

            subgraph Backend["Backend API Container"]
                direction TB
                API["FastAPI Application"]
                Adapter["LLM Adapter"]
                API --- Adapter
            end

            Worker["CAD File Worker<br/>including CAD Parser"]
            Migrate["Database Migration Service<br/>Alembic"]
            DB[("PostgreSQL<br/>Application Data + pgvector")]
            MinIO[("MinIO<br/>CAD Files + Derived Artifacts")]

            Nginx -->|"Frontend requests"| Frontend
            Nginx -->|"API requests /api/*"| API
            Frontend -->|"API calls via Nginx"| API

            API -->|"Dispatches CAD processing task"| Worker
            API -->|"Read / write structured data"| DB
            API -->|"Store / retrieve objects"| MinIO

            Worker -->|"Read source CAD / write results"| MinIO
            Worker -->|"Persist extracted structures"| DB

            Migrate -->|"Apply schema migrations"| DB
        end

        Runtime ~~~ Providers

        subgraph Providers["LLM Providers / Inference Endpoints"]
            direction TB
            ProviderConnection["Provider Integrations"]
            OpenAI["OpenAI"]
            Anthropic["Anthropic"]
            Google["Google Gemini"]
            Mistral["Mistral"]
            Ollama["Ollama"]
            Azure["Azure OpenAI"]
            Hetzner["Hetzner Inference<br/>Experimental"]

            ProviderConnection --> OpenAI
            OpenAI ~~~ Anthropic
            Anthropic ~~~ Google
            Google ~~~ Mistral
            Mistral ~~~ Ollama
            Ollama ~~~ Azure
            Azure ~~~ Hetzner
        end
    end

    Browser -->|"HTTP / HTTPS"| Nginx
    Frontend -->|"Frontend application response"| Nginx
    Nginx -->|"Returns response"| Browser
    Adapter --> ProviderConnection

    style Layout fill:none,stroke:none

    classDef client fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef service fill:#fff3e0,stroke:#ef6c00,color:#4e342e
    classDef data fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef provider fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c

    class User,Browser client
    class Nginx,Frontend,API,Adapter,Worker,Migrate service
    class DB,MinIO data
    class ProviderConnection,OpenAI,Anthropic,Google,Mistral,Ollama,Azure,Hetzner provider
```

The diagram shows the logical service relationships. It is not a deployment topology or a statement that every optional feature is complete. The browser communicates with the application through the web entry point; backend services communicate with PostgreSQL and MinIO over the internal service network.

## 4. Service Boundaries and Responsibilities

The services are separated according to their primary role:

| Service / component | Architectural responsibility |
|---|---|
| `web` | User-facing application and browser entry point |
| `api` | Synchronous application requests, validation, and coordination of data access |
| `cad-file-worker` | Receives processing tasks from the API, parses CAD files, and generates derived visualization artifacts |
| `migrate` | Applies versioned database schema changes during startup |
| `db` | Persistent structured data and vector-storage capability |
| `minio` | Persistent storage for source CAD files and derived binary artifacts |

The detailed component descriptions, technology choices, and implementation notes belong to [System Components](04-%C2%B7-System-Components).

## 5. Communication and Processing Flows

### 5.1 Browser-to-Backend Requests

1. The user opens the application in a browser.
2. In the production profile, Nginx serves the built frontend.
3. The frontend sends API requests through the `/api/` path.
4. Nginx forwards those requests to the backend API.
5. The API validates and processes the request, accessing PostgreSQL and/or MinIO as required.
6. The API returns the response to the frontend through Nginx.

In the development profile, the frontend is served by Vite; API requests are routed to the backend using the development proxy configuration. The profile-specific setup is described in [Installation & Setup](03-%C2%B7-Installation-%26-Setup).

### 5.2 CAD Import and Processing

CAD processing is separated from the API request lifecycle because parsing 3D models can be computationally expensive.

The processing flow involves both an incoming task and outgoing results for the worker:

1. The user submits a supported CAD file through the frontend.
2. The API accepts the upload and stores the source file in MinIO.
3. The API dispatches a CAD-processing task to the dedicated worker
4. The worker receives the task, retrieves the source file from MinIO, and parses the STEP model.
5. The worker extracts the machine and assembly hierarchy and relevant element metadata.
6. The worker generates a GLB visualization artifact for the machine view.
7. The resulting structured data is persisted in PostgreSQL, while the derived artifact is stored in MinIO.
8. The frontend retrieves the machine structure and visualization through the API.

The supported file formats and user-visible import behavior are documented in the [User Guide](06-%C2%B7-User-Guide). The CAD parser and worker implementation are described in [System Components](04-%C2%B7-System-Components).

### 5.3 Database Initialization and Migrations

The migration service is a startup/lifecycle component rather than a service that handles normal user requests.

1. PostgreSQL starts and becomes available.
2. The migration service connects to the database.
3. Alembic applies pending versioned schema migrations and required database initialization, including extension setup.
4. The API and CAD worker can start after the migration step has completed successfully.

The exact startup dependencies and automation are covered in [CI/CD](05-%C2%B7-CICD) and [Installation & Setup](03-%C2%B7-Installation-%26-Setup).

### 5.4 Knowledge Retrieval and LLM Integration

The backend contains an LLM adapter boundary intended to decouple application logic from individual LLM providers and hosting endpoints.

The planned knowledge-retrieval path is intended to combine:

- relational machine and element hierarchy data,
- metadata-based filtering,
- vector similarity search using `pgvector`,
- relevant engineering knowledge supplied as context to the LLM adapter

The retrieval layer is documented as a placeholder and is not yet implemented. The presence of `pgvector` in the database does not, by itself, mean that embeddings are being generated or semantic retrieval is operational. See [System Components](04-%C2%B7-System-Components) and [User Guide](06-%C2%B7-User-Guide) for feature status.

## 6. Data Ownership and Persistence

The architecture separates structured records from binary files:

| Data | Primary persistence | Notes |
|---|---|---|
| Machines, elements, hierarchy, and application metadata | PostgreSQL | Structured, relational application data |
| Vector embeddings | PostgreSQL with `pgvector` | Infrastructure capability for semantic retrieval; retrieval is not yet implemented |
| Uploaded CAD source files | MinIO | Binary source artifacts |
| Derived 3D visualization files (GLB) | MinIO | Generated by CAD processing |

The API and worker access these stores from inside the container network. The browser does not connect directly to PostgreSQL or MinIO.

## 7. Runtime and Deployment View

Docker Compose defines the services, their configuration, dependencies, network, and persistent volumes. The migration step is part of service initialization; the API and worker depend on the database being initialized before they process application work.

The project also has a staging deployment and automated image publishing process. Operational instructions, environment variables, startup commands, and deployment/rollback procedures are deliberately maintained in [Installation & Setup](03-%C2%B7-Installation-%26-Setup) and [CI/CD](05-%C2%B7-CICD), rather than duplicated here.

## 8. Architectural Rationale

The current structure supports the project's engineering-knowledge use case through a few key design choices:

- **Separation of concerns:** UI, API, CAD processing, schema migration, relational data, and object storage have distinct responsibilities
- **Asynchronous CAD processing:** Heavy file parsing is handled by a worker instead of blocking normal API requests
- **Structured and binary storage separation:** PostgreSQL manages queryable application data while MinIO stores large source and derived files
- **Provider-independent LLM integration:** The adapter boundary is intended to reduce coupling between application logic and a particular LLM provider
- **Incremental extensibility:** The existing services provide a foundation for future knowledge retrieval and AI-assisted workflows without requiring those planned capabilities to be treated as already implemented

