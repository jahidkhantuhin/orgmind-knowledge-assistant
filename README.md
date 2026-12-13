# OrgMind

OrgMind is a workspace knowledge assistant for teams: upload or connect company documents, ask questions in natural language, and inspect the source passages behind each answer.

[![CI](https://github.com/jahidkhantuhin/orgmind-knowledge-assistant/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jahidkhantuhin/orgmind-knowledge-assistant/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-green.svg)](https://nodejs.org/)

![OrgMind product tour](docs/media/orgmind-feature-tour.gif)

## What it does

- Finds answers across workspace documents with citations to the source passages.
- Imports PDF, DOCX, Markdown, and TXT uploads, one-file-at-a-time GitHub sources, and Google Drive PDFs, DOCX files, or Google Docs.
- Applies workspace, role, group, and individual document access rules to listing and retrieval.
- Offers simple and bounded Agentic RAG, optional query rewriting and Cohere reranking, and Google Gemini or Ollama model options.
- Gives workspace admins feedback, audit, usage, and evaluation views.

## Tech stack

| Area                        | Technologies                                                                                               |
| --------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Frontend                    | Next.js App Router, React, Tailwind CSS                                                                    |
| Backend                     | Node.js, TypeScript, Express 5, Better Auth, Zod                                                           |
| Database and jobs           | MongoDB Atlas Local / MongoDB Search and Vector Search, Redis, BullMQ                                      |
| AI and retrieval            | Google Gemini or Ollama for chat and embeddings; Vercel AI SDK; LangGraph; optional Cohere reranking       |
| Integrations and operations | GitHub read-only MCP, Google Drive OAuth/API, Docker Compose, GitHub Actions, Pino, optional OpenTelemetry |

## Architecture

```mermaid
flowchart LR
  User[Workspace user] --> Web[Next.js app]
  Web --> API[Express API]
  API --> Auth[Better Auth and access checks]
  API --> Mongo[(MongoDB)]
  API --> Redis[(Redis)]
  Redis --> Worker[BullMQ ingestion worker]
  Worker --> Mongo
  Worker --> Embed[Gemini or Ollama embeddings]
  API --> Search[ACL-filtered vector and text search]
  Search --> API
  API --> Model[Gemini or Ollama chat]
  API --> Cohere[Optional reranking]
  GitHub[Read-only GitHub MCP] --> API
  Drive[Google Drive API] --> API
```

Uploads and connector imports pass through the same ingestion path: text extraction, chunking, embeddings, and MongoDB indexing. Chat retrieves organization- and ACL-filtered evidence, optionally reranks it, then streams a cited response. See [the architecture guide](docs/ARCHITECTURE.md) and [architecture decisions](docs/DECISIONS.md).

## Engineering decisions

- **Search and access control:** MongoDB vector and text search apply organization and ACL filters in each search leg. This keeps access checks within retrieval, while making search-index availability a runtime dependency; there is no automatic external-search fallback.
- **Background ingestion:** Redis and BullMQ keep parsing and embedding out of the upload request and allow retryable jobs. This adds Redis as a required local service.
- **Two chat paths:** Simple mode uses fewer model steps; Agentic RAG routes, grades evidence, can retry a broader search, and checks grounding. Agentic runs add latency and model usage, so configured iteration and estimated-cost limits bound the work. The cost limit is an estimate, not a provider billing cap.
- **Provider choice:** Google Gemini is the default; chat and embedding providers can be configured for Ollama. Embeddings are tagged by model profile, so changing embedding providers requires reprocessing documents before they are retrievable under the new profile.

## Getting started

Requirements: Node.js 22.13+, pnpm 11.28.10, and Docker Compose.

```powershell
Copy-Item .env.example .env
# Add GOOGLE_API_KEY to .env for the default Gemini chat and embedding setup.
docker compose up -d --wait
pnpm install
pnpm setup:local
pnpm dev
```

Open [http://localhost:3001](http://localhost:3001). The API listens at [http://localhost:4001](http://localhost:4001); its health endpoint is `/health`. The seed administrator email and password come from `.env` (`SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD`). Change the sample password before sharing the environment. `pnpm setup:local` runs migrations, creates search indexes, and seeds the local workspace. Wait for seeded documents to reach **Ready** before asking document-grounded questions.

The example configuration uses local development defaults. If MongoDB or Redis host ports are occupied, set `MONGODB_PORT` or `REDIS_PORT` in `.env` and update the host-side `MONGODB_URI` or `REDIS_URL` port to match. Container-to-container addresses in the optional Compose app profile use the internal service ports.

## Usage and integrations

After the seed completes, open **Assistant** and ask a question covered by the sample documents. Answers include citations; select a citation to inspect its passage. The Assistant has **Simple** and **Agentic** modes. Open **Knowledge base** to upload PDF, DOCX, Markdown, or TXT files and manage document access.

Workspace admins can connect a single GitHub Markdown/TXT file using a read-only token, or one Google Drive PDF, DOCX, or native Google Doc using read-only OAuth access. Connector sync is manually triggered; imports become workspace documents and use the same processing and access-control pipeline. GitHub credentials and Google refresh tokens are encrypted at rest. Details and source limitations are described in the code under `apps/api/src/modules/integrations/`.

![Assistant answer with a source citation](docs/screenshots/assistant-cited-answer.png)

## Testing and code quality

Run the local quality checks:

```sh
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

GitHub Actions runs those checks plus a deterministic evaluation smoke test using fixtures. The optional Playwright end-to-end job is gated by the `RUN_PLAYWRIGHT_E2E` repository variable and `GOOGLE_API_KEY` secret; it exercises sign-in, document upload, ingestion, and a cited answer against the real configured services and model. That test can consume provider quota. The project also includes a developer-operated evaluation harness for retrieval recall/MRR and LLM-judged grounding/relevance; its small fixture set is a regression aid, not a real-world benchmark. See [CI configuration](.github/workflows/ci.yml) and the [evaluation source](packages/evals/src/index.ts).

## Known limitations and roadmap

- Documents are stored locally by default; production object storage and retention controls remain future work.
- GitHub and Google Drive sync is manually triggered; scheduled sync and additional source types are roadmap items.
- Retrieval depends on MongoDB Search and Vector Search indexes being available and ready; there is no search-provider fallback.
- Evaluation uses a small golden fixture set. Broader independently reviewed coverage and deployment guidance for managed data services, secrets, backups, and monitoring remain future work.
- Prompt-injection and PII checks are pattern-based safeguards, not guarantees against every attack or a comprehensive PII detector.

## License

This project is distributed under the [MIT License](LICENSE).

## Author

**Jahid Khan Tuhin** — Full Stack JavaScript Engineer

- LinkedIn: [jahidkhantuhin](https://www.linkedin.com/in/jahidkhantuhin/)
- GitHub: [ADD GITHUB PROFILE LINK]
- Email: [ADD PUBLIC CONTACT EMAIL]

## Further reading

- [Architecture overview](docs/ARCHITECTURE.md)
- [Architecture decisions (ADRs)](docs/DECISIONS.md)
- [Development progress notes](docs/PROGRESS.md)
- [Local screenshot and product tour assets](docs/media/)

## Optional configuration and deeper guides

The repository's `.env.example` lists all configuration variables and local defaults. Common optional settings include `COHERE_API_KEY` for reranking and `GOOGLE_DRIVE_CLIENT_ID` / `GOOGLE_DRIVE_CLIENT_SECRET` for Google Drive OAuth. To use Ollama, configure `CHAT_PROVIDER=ollama`, `EMBEDDING_PROVIDER=ollama`, `OLLAMA_BASE_URL`, and compatible chat/embedding model names; the checked-in example documents a local setup. When changing embedding model, provider, or dimensions, reprocess documents because retrieval filters vectors by embedding profile.

The API supports workspace-authenticated chat, knowledge-base, membership, audit, usage, analytics, and integration routes. Route definitions live under `apps/api/src/modules/`; request and response schemas are shared through `packages/shared`. See the implementation and integration guide for endpoint details.

For the optional Playwright browser test, stop any running `pnpm dev` process first because Playwright starts its own API and web servers. Configure the test environment and services as shown in `.github/workflows/ci.yml`; the browser test uses `TEST_MONGODB_DATABASE` and can call the real Gemini API.

For local structured logs in Docker Compose, run `docker compose --profile app up -d --build --wait` and follow logs with `docker compose --profile app logs --follow --tail=100 --no-log-prefix api`. The `app` profile runs API and web containers on the same published ports as `pnpm dev`; don’t run both at once.
