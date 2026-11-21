https://github.com/user-attachments/assets/f2ef7ee5-257a-4a13-8c14-6292911ef833

# Build process
1. **Clone & Branch Setup:** Clone the repository (`https://github.com/amosproj/amos2026ws02-engineering-knowledge-advisor`) and switch to the `dev` branch
2. **Environment Configuration:** Copy `.env.example` to `.env` and populate the required environment variables and secrets (e.g. database credentials, S3 storage keys, and LLM provider configuration)
3. **Build & Start Services:** Run `docker compose up --build -d` to build fresh container images and start the stack in detached mode
4. **Startup Orchestration Order:**
   - **Infrastructure:** PostgreSQL database (with `pgvector` extension) and S3-compatible object storage bucket start first
   - **Database Migration:** The `migrate` service runs Alembic migrations automatically to bring the schema up to date
   - **Application Services:** Once migrations complete, the CAD file worker (`worker`), backend API (`api`), and frontend (`web`) start up

# Pre-commit Hooks
Pre-commit hooks run automatically whenever a developer attempts to commit changes locally, enforcing:
- **SBOM Synchronization:** Verifies that the CycloneDX Software Bill of Materials manifests (`web.cdx.json` and `api.cdx.json`) match current dependencies
- **Tooling Version Sync:** Checks that Python, `uv`, and `npm` versions are aligned across the project
- **Code Quality:** Runs linting and auto-formatting checks (`eslint` / `prettier` on `web`, and Python linters/formatters on `api`) before allowing the commit to proceed
- **Automated Test Execution:** Runs `pytest` across backend services (including the LLM adapter integration and CAD file parser)

Does not include frontend tests / vitest and frontened linting / eslint.

# Testing
- **Backend Integration Tests (`pytest`):**
  - Located in the `api` directory, covering core services such as the CAD file parser (`cadquery-ocp`) and LLM adapter integration
  - Run automatically via pre-commit hooks and Pull Request CI workflows
- **Frontend Tests (`vitest`):**
  - Executed automatically as part of the Pull Request CI pipeline for `web`
- **Manual Feature & Smoke Testing (`testing.md`):**
  - Per the team's Definition of Done, every new feature is manually verified on stage
  - After local builds or staging deployments, a smoke test is performed by uploading an example `.step` file through the UI and confirming that the machine assembly tree renders properly

# Reviews
- **Branch Protection:** Both `dev` and `main` are protected branches; direct pushes are blocked
- **Issue-Linked Pull Requests:** Every feature branch must be merged into `dev` via a Pull Request linked to its corresponding GitHub issue
- **Mandatory Peer Review:** Every Pull Request requires review and approval from **at least one other software developer** on the team (often multiple reviewers) before merging
- **Commit History Policy:** Commits are **not squashed**; small, atomic commits are preserved so individual contributions remain traceable
- **Quality Gate:** A PR cannot be merged until all automated CI status checks pass, new domain terms/API changes (`openapi.json`) are updated where applicable, and peer approval is granted

# Workflows
GitHub Actions automates verification and image publishing across two main workflow categories:
1. **Pull Request Validation Workflows (`api` & `web`):**
   - Triggered automatically whenever a Pull Request is opened or updated against protected branches
   - Runs separate test suites (`pytest` and `vitest`), linting, formatting, and SBOM verification checks for the backend (`api`) and frontend (`web`)
2. **Docker Publish Workflow:**
   - Triggered automatically when a release is created after changes have been reviewed, tested, and merged
   - Checks out the repository, sets up build tools, logs into Docker Hub, generates version/release build tags, builds images for the services (`web`, `api`, `worker`, `migrate`), pushes the resulting artifacts to the team's Docker Hub registry, and logs out/cleans up build tools

# Deployment
- **Weekly Release & Tagging Cadence:**
  - Completed features are merged from `dev` into `main` on a weekly basis
  - Releases are tagged as `sprint-XY-release-candidate`, smoke-tested on stage using the Bosch example CAD file, and finalized as `sprint-XY-release` after team approval (with milestone tags `mid-project-release` and `final-project-release` at major project checkpoints)
- **Registry-Driven VPS Staging (`https://ek-advisor.com/`):**
  - The VPS staging environment runs a watch service that continuously monitors the team's Docker Hub registry
  - Whenever updated service images are published to Docker Hub, the watch service automatically pulls the new images and redeploys the containers on the staging server
- **Manual Staging Prerequisites:** Initial setup or infrastructure changes require copying the staging `docker-compose` configuration onto the VPS and manually configuring the staging/production `.env` secrets

# Staging Recovery / Rollback Strategy
The staging environment does not support a direct rollback to a previously deployed version. Instead, recovery from a faulty deployment is performed by creating and publishing a new release or release candidate containing the necessary fixes.