# PDF Extractor

A full-stack document processing platform for uploading PDF files, extracting their text in the background, and viewing the extracted results through a React dashboard.

## What the application does

- **User accounts:** users can register and log in with a JWT-issued session.
- **PDF uploads:** authenticated users upload PDF files from the dashboard.
- **Document isolation:** each document belongs to a user, and document APIs restrict access to the owning user.
- **Background processing:** uploaded files create database-backed processing jobs that are handled by a hosted worker.
- **Text extraction:** PdfPig reads and extracts text from PDF files stored in Supabase Storage.
- **Processing status:** the UI can show `Pending`, `Processing`, `Completed`, or `Failed` states.
- **Real-time updates:** SignalR sends `JobStatusChanged` events to the signed-in user's group.
- **Retries and recovery:** the worker retries failed jobs and requeues jobs whose processing lease expires.
- **Original file download:** authenticated users can download the source PDF associated with their document.
- **Health checks:** database, storage, and combined diagnostics endpoints are available for deployment monitoring.

## Architecture

```
Browser / React Dashboard
  │ HTTPS / JSON
  ▼
ASP.NET Core API
  ├── AuthController       — register and login
  ├── DocumentsController  — upload, list, status, result, and download
  ├── ProcessingHub        — real-time SignalR updates
  └── DocumentProcessingWorker
       │
       ├── PostgreSQL      — users, documents, jobs, and extracted results
       └── Supabase Storage — original PDF files
```

**Request flow**

1. A user registers or logs in.
2. The client sends JWT authentication data with API requests.
3. Uploading a PDF saves the original file to Supabase Storage.
4. PostgreSQL receives a document record and a `Pending` processing job.
5. The background worker claims the oldest eligible job with a database row lock.
6. It downloads the PDF from storage and uses PdfPig to extract text.
7. The extracted text and final job state are saved in PostgreSQL.
8. The worker sends a SignalR update to `user-{userId}`, and the React UI refreshes the result.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router 7, TypeScript, Tailwind CSS 4, shadcn/ui, Microsoft SignalR |
| API | ASP.NET Core 10, ASP.NET Core Controllers, Minimal health endpoints |
| Data access | Entity Framework Core 10, Npgsql, PostgreSQL 17 |
| PDF processing | PdfPig 0.1.16 |
| File storage | Supabase Storage via HTTP |
| Authentication | JWT bearer authentication, ASP.NET Identity password hasher |
| Real-time messaging | ASP.NET Core SignalR |
| Testing | xUnit, WebApplicationFactory, real PostgreSQL |
| Build and deployment | Docker, Docker Compose, GitHub Actions, Render |

## API overview

Document endpoints require a valid JWT bearer token. JWTs are sent by the React client in the `Authorization: Bearer <token>` header. The SignalR hub also accepts `access_token` as a query parameter.

### Authentication

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Creates a user account |
| `POST` | `/api/auth/login` | Validates credentials and returns a JWT |

### Documents

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/documents` | Lists documents owned by the signed-in user |
| `POST` | `/api/documents` | Uploads a PDF and creates a processing job |
| `GET` | `/api/documents/{id}` | Returns document metadata owned by the signed-in user |
| `GET` | `/api/documents/{id}/status` | Returns the processing job state and error message |
| `GET` | `/api/documents/{id}/result` | Returns the extracted text |
| `GET` | `/api/documents/{id}/file` | Downloads the original PDF |

Example upload request:

```bash
curl -X POST http://localhost:5116/api/documents \
  -H "Authorization: Bearer <jwt>" \
  -F "file=@document.pdf"
```

### Health and diagnostics

| Route | Purpose |
|---|---|
| `/api/health` | Basic process health |
| `/api/health/database` | PostgreSQL connectivity |
| `/api/health/storage` | Supabase Storage connectivity |
| `/api/health/diagnostics` | Combined database and storage status |

## Background job behavior

Processing jobs are stored in PostgreSQL rather than kept only in memory. This makes them safe across API or worker restarts.

- A new upload starts in `Pending` status.
- The worker uses `FOR UPDATE SKIP LOCKED` so concurrent workers do not claim the same job.
- A claimed job has a five-minute processing lease.
- If processing succeeds, the result is saved and the job becomes `Completed`.
- If processing throws an exception, the job is requeued or marked `Failed` according to retry information.
- If a worker disappears while processing, expired leases are recovered on the next worker cycle.
- Completed processing results are updated rather than duplicated if a job is retried or reprocessed.

The worker polls for eligible jobs every five seconds. Set `Worker__Enabled=false` when running an API instance that should not process jobs.

## Local development

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js 22](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 1. Configure environment variables

```bash
cp DocumentProcessing.Api/.env.example DocumentProcessing.Api/.env
```

Open `.env` and fill in:

| Variable | Description |
|---|---|
| `POSTGRES_DB` | Database name (e.g. `document_processing`) |
| `POSTGRES_USER` | Postgres user |
| `POSTGRES_PASSWORD` | Postgres password |
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_BUCKET` | Storage bucket name |
| `SUPABASE_SECRET_KEY` | Supabase service role key |
| `JWT_SECRET` | Long random string — generate with `openssl rand -base64 32` |

### 2. Start everything with Docker Compose

```bash
cd DocumentProcessing.Api
docker compose up --build
```

This starts three containers: the API, the React frontend, and PostgreSQL. EF Core migrations run automatically on startup.

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:5116 |
| API docs (OpenAPI) | http://localhost:5116/openapi/v1.json |

### 3. Run the frontend in dev mode (optional, for hot reload)

```bash
cd client
npm install
npm run dev
```

The Vite dev server proxies `/api` calls to the API container.

## Running tests

The test suite uses real PostgreSQL. Start the database first (Docker Compose is the easiest way), then:

```bash
dotnet test DocumentProcessing.Api.Tests/DocumentProcessing.Api.Tests.csproj
```

Tests run serially (parallelization is disabled) and truncate all tables between test cases via `TestDatabase.CreateCleanContextAsync()`. External services (Supabase, the background worker) are replaced with in-memory fakes.

## CI/CD pipeline

The pipeline is defined in `.github/workflows/ci-cd.yml` and runs on every push and pull request to `main`.

```
Push / PR to main
  └─ test-and-build job
       ├─ postgres:17-alpine service container
       ├─ dotnet restore + dotnet test
       ├─ dotnet build (Release)
       ├─ npm ci + npm run build
       ├─ docker build ./client
       └─ docker build ./DocumentProcessing.Api
            │
            │ (only on push to main, after all steps pass)
            ▼
       deploy job
            ├─ curl RENDER_API_DEPLOY_HOOK_URL
            └─ curl RENDER_CLIENT_DEPLOY_HOOK_URL
```

**Pull requests** run the full `test-and-build` job but the deploy job is skipped. Nothing reaches Render until a PR is merged into `main` and CI passes again on the merge commit.

### Setting up deployment

1. In each Render service go to **Settings → Deploy Hook** and create a hook URL.
2. Add two secrets to your GitHub repository (**Settings → Secrets and variables → Actions**):

   | Secret | Value |
   |---|---|
   | `RENDER_API_DEPLOY_HOOK_URL` | Deploy hook URL from your Render API service |
   | `RENDER_CLIENT_DEPLOY_HOOK_URL` | Deploy hook URL from your Render frontend service |

3. In each Render service, **disable Auto-Deploy** from Git pushes so Render only deploys when GitHub Actions tells it to.

## Project structure

```
document-processing-platform/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── client/
│   ├── src/
│   │   ├── api/          # fetch wrappers (auth, documents)
│   │   ├── components/   # AuthModal, shadcn UI primitives
│   │   ├── context/      # AuthContext (JWT storage + state)
│   │   └── pages/        # UploadPage, DocumentsPage, DocumentDetailPage
│   ├── Dockerfile
│   └── nginx.conf
├── DocumentProcessing.Api/
│   ├── Controllers/      # AuthController, DocumentsController
│   ├── Data/             # AppDbContext, EF Core migrations
│   ├── DTOs/
│   ├── Hubs/             # ProcessingHub (SignalR)
│   ├── Models/
│   ├── Services/         # DocumentsService, AuthService, JwtTokenService, SupabaseFileStorage
│   ├── Workers/          # DocumentProcessingWorker (background PDF processor)
│   ├── Dockerfile
│   └── compose.yaml
└── DocumentProcessing.Api.Tests/
    ├── ApiFactory.cs     # WebApplicationFactory with fakes wired in
    ├── TestDatabase.cs   # Shared Postgres helpers
    └── *Tests.cs
```
