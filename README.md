# Docsup

> Your family's documents. Securely organized.

Docsup is a privacy-focused family document vault. Family members can organize documents into family spaces, manage profiles and categories, upload files to private object storage, review and approve documents, and search document metadata. The web application is built with Next.js; PostgreSQL and Prisma hold application data, while Appwrite Cloud Storage holds document bytes.

> **Project status:** This repository contains a working web application and API, but not every planned feature is production-ready. Email OTP delivery requires your own Resend configuration, document uploads require Appwrite, and the dashboard currently includes illustrative statistics. See [current feature status](docs/feature-matrix.md) before relying on any feature.

## Contents

- [Features](#features)
- [Technology](#technology)
- [Run locally](#run-locally)
- [Environment variables](#environment-variables)
- [Application structure](#application-structure)
- [API overview](#api-overview)
- [Development and tests](#development-and-tests)
- [Security and privacy](#security-and-privacy)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)

## Features

- **Family spaces and memberships:** create a family space, manage memberships, and authorize data access within the family.
- **Invitations:** owners and admins can create copyable, one-time invitation links or codes. Acceptance checks expiry, revocation, duplicate membership, and optional email targeting. Invitation email delivery is not implemented.
- **Profiles and categories:** organize family records around profiles and document categories.
- **Document vault:** upload, list, view, approve, download, and delete documents through authenticated routes. Uploads are limited to 25 MB and checked against allowed MIME types and file signatures.
- **Private storage:** document files are stored in a private Appwrite bucket; public Appwrite file URLs are not returned to clients.
- **Search:** family-scoped search and filters cover document text/metadata, profile, category, status, verification, date ranges, and pagination.
- **Authentication:** email one-time passcodes (OTP) and opaque server-side sessions are implemented. Google OAuth routes are present but optional.
- **Auditing:** document and family operations write audit events; a family-scoped audit API is available.
- **Optional AI gateway:** server-side Gemini and Groq provider integration exists for document processing. AI is not required for core vault operations.

## Technology

| Area | Technology |
| --- | --- |
| Web application and API | Next.js App Router, React, TypeScript |
| Database | PostgreSQL 16, Prisma |
| File storage | Appwrite Cloud Storage, private bucket |
| Email OTP | Resend API (optional; required for live email sign-in) |
| AI providers | Gemini and Groq (optional) |
| Local infrastructure | Docker Compose (optional); Redis is not required by the MVP |

## Run locally

### Prerequisites

- Node.js 20 or newer and npm
- PostgreSQL 16 (use Docker Compose or an existing PostgreSQL server)
- An Appwrite project and private bucket to use document upload/download

Email OTP sign-in additionally needs a Resend API key and a permitted sender/recipient. Google OAuth and AI provider credentials are optional.

### 1. Install and configure

From the repository root:

```bash
cp .env.example .env
npm ci
```

Set at least `DATABASE_URL` and a `SESSION_SECRET` of 32 or more characters in `.env`. For example, when using the included Compose PostgreSQL service:

```dotenv
DATABASE_URL="postgresql://docsup:docsup@localhost:5432/docsup?schema=public"
SESSION_SECRET="replace-with-a-random-secret-at-least-32-characters"
APP_URL="http://localhost:3000"
```

### 2. Start PostgreSQL

Docker is optional. To start only the included PostgreSQL service:

```bash
docker compose up -d postgres
```

The Compose file uses database `docsup`, username `docsup`, and password `docsup`, exposed on port `5432`. For any non-local or shared environment, replace these example credentials and use an appropriately secured database.

### 3. Prepare the database

With PostgreSQL running and `DATABASE_URL` set, generate Prisma Client and apply the database migrations:

```bash
npm run db:generate
npm run db:migrate
```

### 4. Configure private file storage

To enable document uploads and downloads, configure `APPWRITE_ENDPOINT`, `APPWRITE_PROJECT_ID`, `APPWRITE_API_KEY`, and `APPWRITE_BUCKET_ID` in the server environment. Use a private bucket with file security enabled and an API key limited to the required storage permissions. `SESSION_SECRET` is also used to sign short-lived download tokens.

After setting these values, initialize or validate the bucket:

```bash
npm run storage:setup
```

The setup script is idempotent and stops if an existing bucket is public or lacks file security. Do not run it before setting the Appwrite variables.

### 5. Start the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The health endpoint is `GET /api/health`.

The landing page and dashboard include illustrative/demo UI. To use live email sign-in, configure `RESEND_API_KEY` and `AUTH_EMAIL_FROM` as described in [email authentication](docs/authentication.md). The shared `onboarding@resend.dev` sender is restricted to the Resend account owner's inbox; configure a verified domain to send to other recipients. Authentication does not automatically create a family; create or join one through the family onboarding pages.

### Optional demo data

After migrations, `npm run db:seed` creates a demo user and family with sample profiles and categories. It does not create uploaded documents. Use synthetic data only, and do not use real personal documents in development or tests.

## Environment variables

Copy `.env.example` to `.env`. Values are read by the server; never prefix secrets with `NEXT_PUBLIC_` or commit a populated `.env`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `SESSION_SECRET` | Yes | At least 32 characters; signs short-lived download tokens |
| `APP_URL` | No | Application base URL; defaults to `http://localhost:3000` |
| `APPWRITE_ENDPOINT` | For file storage | Appwrite API endpoint |
| `APPWRITE_PROJECT_ID` | For file storage | Appwrite project identifier |
| `APPWRITE_API_KEY` | For file storage | Server-only API key with required storage permissions |
| `APPWRITE_BUCKET_ID` | For file storage | Private Appwrite bucket identifier |
| `RESEND_API_KEY` | For email OTP | Server-only Resend sending API key |
| `AUTH_EMAIL_FROM` | For email OTP | Sender address permitted by Resend |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Optional | Google OAuth credentials |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | Optional | Gemini AI provider configuration |
| `GROQ_API_KEY` / `GROQ_MODEL` | Optional | Groq AI provider configuration |
| `REDIS_URL` | No | Optional infrastructure setting; Redis is not required for core app flows |

For detailed provider setup and behavior, see [email authentication](docs/authentication.md), [storage](docs/storage.md), and [AI](docs/ai.md).

## Application structure

```text
apps/
  web/
    app/             Next.js pages and API route handlers
    components/      Web UI components
    lib/             Authentication, authorization, database, AI, and storage services
prisma/
  schema.prisma      Data model
  migrations/        PostgreSQL migrations
  seed.ts            Optional demo family seed
scripts/             Setup and synthetic/integration test scripts
docs/                API, development, deployment, security, and feature guides
```

The application is a modular monolith. API route handlers validate requests and enforce session, family membership, and role permissions on the server. Prisma stores users, families, memberships, profiles, categories, document metadata and versions, processing jobs, shares, and audit records. Appwrite stores private file bytes behind the `StorageProvider` adapter.

## API overview

Successful JSON responses use a `{ "data": ... }` envelope; errors use `{ "error": { "message": ..., "requestId": ... } }`. Most application routes require a valid session, and family data is scoped to the requesting member.

| Area | Routes |
| --- | --- |
| Health | `GET /api/health` |
| Authentication | `POST /api/auth/otp/request`, `POST /api/auth/otp/verify`, `GET /api/auth/google`, `GET /api/auth/google/callback`, `POST /api/auth/logout` |
| Families and invites | `GET/POST /api/families`, `GET/PATCH /api/families/:familyId`, `GET/POST/DELETE /api/families/:familyId/invite`, `POST /api/families/invitations/accept` |
| Profiles and categories | `GET/POST /api/profiles`, `PATCH/DELETE /api/profiles/:profileId`, `GET/POST /api/categories` |
| Documents | `GET/POST /api/documents`, `GET/DELETE /api/documents/:documentId`, `POST /api/documents/:documentId/approve`, `POST /api/documents/:documentId/process`, `POST /api/documents/:documentId/share` |
| Search | `GET /api/search/documents`, `GET /api/search` (compatibility route) |
| Audit and storage | `GET /api/audit?familyId=...`, `GET /api/storage/access` |

Document upload is an authenticated multipart request. The server verifies family membership and profile/category ownership, validates file type/signature and size, stores the file privately, and records the document version and audit event. Downloads require authorization and use short-lived signed tokens; they do not expose public Appwrite URLs.

See the [API guide](docs/api.md) for request behavior and [search guide](docs/search.md) for supported filters and result shape.

## Development and tests

Available root commands:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the web application |
| `npm start` | Start the production Next.js server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript checks |
| `npm run db:generate` | Generate Prisma Client |
| `npm run db:migrate` | Apply development migrations |
| `npm run db:seed` | Create demo user/family data |
| `npm run test:email` | Run email OTP tests with mocked provider/database |
| `npm run test:search` | Run search tests |
| `npm run test:onboarding:api` | Run opt-in onboarding API smoke tests |
| `npm run test:onboarding` | Run opt-in onboarding browser tests |

Onboarding tests require a local app and PostgreSQL, use synthetic fixtures, and are opt-in:

```bash
DOCSUP_ONBOARDING_API_TEST=1 DOCSUP_TEST_URL=http://localhost:3000 npm run test:onboarding:api
DOCSUP_ONBOARDING_TEST=1 DOCSUP_TEST_URL=http://localhost:3000 npm run test:onboarding
```

For other opt-in integration checks, prerequisites, and environment flags, consult the relevant guides under [`docs/`](docs/).

## Security and privacy

- Keep all credentials and secrets server-side; never commit `.env` or paste real secrets into logs, issues, or chat.
- Use HTTPS and a managed secret store in production. `SESSION_SECRET` must be at least 32 characters.
- Keep the Appwrite bucket private and enable file security. Application routes do not return public Appwrite file URLs.
- Server-side authorization checks family membership and role; client-supplied family, profile, or category IDs are not authorization.
- Uploads are restricted by a 25 MB size limit, allowed MIME types, and file signature checks.
- AI configuration is optional. If enabled, processing may send document input to the configured third-party provider; review provider privacy/retention settings before use.
- Use synthetic documents for local development and tests. Production deployments still need operational backup/restore, malware-scanning, abuse controls, and privacy/legal review.

See [security](docs/security.md), [privacy](docs/privacy.md), [storage](docs/storage.md), and [deployment](docs/deployment.md).

## Known limitations

- The dashboard contains illustrative statistics; consult the Documents and Family workspaces for implemented, session-backed flows.
- Email OTP delivery depends on correctly configured Resend credentials and sender permissions. Automated mocked tests do not verify inbox delivery.
- Google OAuth routes exist but are optional and have not been established as the required sign-in path.
- Invitation links/codes are copyable by the manager; invitation email is not implemented.
- Sharing, AI processing, and audit functionality are partial: the API/model exists, but do not assume a complete user-facing workflow or production provider integration.
- `apps/mobile/` is a placeholder, not a mobile application implementation.

The [feature matrix](docs/feature-matrix.md) records current implementation and verification boundaries.

## Documentation

- [Development setup](docs/development.md)
- [Architecture](docs/architecture.md)
- [API surface](docs/api.md)
- [Authentication and email OTP](docs/authentication.md)
- [Family onboarding](docs/onboarding.md)
- [Documents](docs/documents.md)
- [Search](docs/search.md)
- [Database](docs/database.md)
- [Private storage](docs/storage.md)
- [AI processing](docs/ai.md)
- [Security](docs/security.md)
- [Privacy notice draft](docs/privacy.md)
- [Deployment](docs/deployment.md)
- [Feature matrix](docs/feature-matrix.md)
