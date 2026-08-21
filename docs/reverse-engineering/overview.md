# Repository reverse-engineering overview

## 1. Purpose

This repository implements a small, backend-only, multi-user drive service. Authenticated users create nested folders, upload/download files, soft-delete resources, and share individual files or folders with viewer/editor access. SQL stores metadata and permissions; the configured local filesystem stores file bytes.

There is no frontend, user-registration endpoint, search, rename/move operation, or cloud object-storage adapter in the repository.

## 2. Main features

- OAuth2 password-form login backed by email/password and JWT bearer tokens.
- Nested folder creation and direct-child content listing.
- Multipart file upload, streamed to disk in 1 MiB chunks.
- File download through a streamed `FileResponse`.
- Per-resource sharing with `viewer` or `editor` permissions.
- Permission listing, updating (share the same resource/user again), and removal.
- Soft deletion of files and folders; a file's physical bytes are removed on file deletion.
- Async database and HTTP implementation throughout.

## 3. Business rules and noteworthy behavior

- A resource owner always has viewer and editor access.
- A viewer may read/list/download; an editor may also create/upload/delete/share and manage permissions.
- Sharing accepts only `file` or `folder` and only `viewer` or `editor`. The target user must exist and cannot be the resource owner.
- One permission row exists per `(user, resource_type, resource_id)`; sharing again changes its role.
- Creating a child folder and uploading a file require editor access to the parent folder.
- Names are database-unique per folder for files and per `(owner, parent)` for folders. SQL integrity errors are not translated into friendly API errors.
- Access is attached to exactly the addressed resource. Folder access does **not** automatically grant access to a child file or child folder.
- Deletes are mostly soft deletes. Deleting a file removes its blob and timestamps its metadata. Deleting a folder timestamps that folder, its direct files, and direct child folders, but does not remove file blobs and does not recursively mark deeper descendants.
- Upload paths are grouped by the uploading user's ID, even when that user is an editor of somebody else's folder; uploaded file ownership belongs to the uploader.
- Permission targets are polymorphic application references. `permissions.resource_id` deliberately has no database foreign key to either resource table, so referential integrity is enforced only in services.
- A missing/deleted resource often produces `403` because `has_access` returns false before the service's later `404` check.

## 4. Architecture

![Architecture](architecture.svg)

The application is a layered monolith:

1. `app/main.py` creates FastAPI and mounts the versioned router.
2. Endpoint modules parse requests, invoke dependencies, and serialize Pydantic response schemas.
3. `app/api/deps.py` validates the bearer JWT and loads the current user.
4. Service modules implement authorization and use cases.
5. SQLAlchemy models and `AsyncSession` persist metadata; `storage.py` performs local async file I/O.

The auth endpoint is a small exception to strict layering: it queries the `User` model directly rather than calling a service.

## 5. Request flow

The representative upload path below includes both authentication and authorization. Other protected requests follow the same first four steps, then call their respective service.

![Upload request flow](request-flow.svg)

Failure mapping is conventional FastAPI HTTP errors (`400`, `401`, `403`, `404`), while unhandled database or filesystem errors become `500` responses. There is no explicit global exception middleware or compensating transaction: for example, a blob can remain on disk if the subsequent metadata commit fails.

## 6. Data model

![Entity relationship model](data-model.svg)

All primary keys are integer IDs. `folders` form an adjacency-list tree through nullable `parent_id`. `files` must belong to a folder. Both files and folders retain `deleted_at` for soft deletion. Cascades declared on real foreign keys apply to hard database deletes, which normal resource endpoints do not perform.

## 7. Typical user scenarios

- Alice logs in, creates a root folder and nested folder, uploads a document, and lists the parent contents.
- Alice shares a specific file with Bob as viewer; Bob can then download it but cannot delete or reshare it.
- Alice shares a folder with Bob as editor; Bob can add a direct child folder or upload a file to that folder. That grant does not give Bob access to existing child resources.
- An owner/editor changes an existing share from viewer to editor by repeating the share request, lists grants, then revokes one by permission ID.
- An owner/editor deletes a file. Its local blob is removed and its metadata is marked deleted.

## 8. API style and formats

The API is REST-like HTTP, not GraphQL, gRPC, SOAP, or WebSockets. Most request and response bodies are JSON. Login uses `application/x-www-form-urlencoded` OAuth2 password fields; upload uses `multipart/form-data`; download returns the stored binary content using its MIME type. Errors use FastAPI's JSON `{"detail": ...}` shape.

## 9. Technology stack

| Concern | Implementation |
|---|---|
| Language/runtime | Python 3 (type syntax requires 3.11 for `StrEnum`) |
| API | FastAPI, Uvicorn |
| Validation/schema | Pydantic via FastAPI; `pydantic-settings` |
| Database | Configurable SQLAlchemy URL; repository/tests are oriented to SQLite via `aiosqlite` |
| Data access | SQLAlchemy 2 async ORM (no raw SQL) |
| Migrations | Alembic async environment |
| File storage | Local filesystem, `aiofiles` |
| Authentication | `python-jose` JWT, bcrypt password hashing, OAuth2 bearer dependency |
| Tests | pytest, pytest-asyncio, HTTPX ASGI transport |
| Jobs/cache | None |

Dependencies are unpinned. `passlib[bcrypt]` is listed, although application code imports `bcrypt` directly.

## 10. External integrations

There are no remote service integrations. The service depends only on its database and local storage volume. Comments mention S3 as a possible future storage backend, but no S3 client or adapter exists.

## 11. Database migrations

Alembic reads the same application settings and imports `Base.metadata` for autogeneration. The repository contains one initial, reversible revision creating all four tables. Normal workflow:

```bash
alembic upgrade head
alembic revision --autogenerate -m "describe schema change"
alembic downgrade -1
```

Tests do not run migrations; fixtures call `Base.metadata.drop_all/create_all`, so migration correctness is not covered by tests.

## 12. Authentication and authorization

Login treats the OAuth2 `username` field as an email, validates bcrypt, and returns an HS256 JWT whose `sub` is the numeric user ID and whose expiry defaults to 60 minutes. Protected endpoints use `OAuth2PasswordBearer`; there is no refresh token, logout/revocation, signup, account status, or password-reset flow.

Authorization is resource-role-based access control: ownership implies full control, otherwise a `viewer`/`editor` role is looked up for the exact resource. It is not capability/token-scope based, and OAuth scopes are not used. Editors can manage sharing, so editor is effectively full control except ownership itself.

## 13. API versioning

Versioning is in the URL path: every endpoint is mounted under `/api/v1`. There is no header- or query-based negotiation and no compatibility policy encoded in the project.

## 14. CI/CD

No GitHub Actions, GitLab CI, container, deployment manifest, or other CI/CD configuration is present.

## 15. Environments and configuration

`APP_ENV` defaults to `dev` and selects `.env.<APP_ENV>` (for example `.env.dev` or `.env.test`). Environment variables override the selected file and are case-insensitive. Required settings are:

- `DATABASE_URL_TEMPLATE` (supports `{DB_USER}` and `{DB_PASSWORD}` placeholders)
- `STORAGE_DIR`
- `JWT_SECRET_KEY`

Optional settings are `APP_ENV`, `DEBUG=false`, `LOG_LEVEL=INFO`, `DB_USER`, `DB_PASSWORD`, `JWT_ALGORITHM=HS256`, and `ACCESS_TOKEN_EXPIRE_MINUTES=60`. No environment files or examples are committed, so onboarding requires creating one. Settings are cached and several modules resolve them at import time; change environment variables before starting Python.

## 16. Tests and coverage

- API integration-style tests cover successful/failed login, folder creation, upload/list, sharing/download, and file deletion against the in-process ASGI app.
- Service tests cover folder creation, owner access, viewer limitations, and sharing.
- Fixtures rebuild the configured database schema and seed Alice/Bob for each test; file tests redirect storage to a temporary directory.
- There are no browser/UAT, migration, concurrency, recursive-folder, validation-edge, token-expiry, permission-removal/listing, or failure-rollback tests.
- No coverage tool, threshold, or report configuration exists.

Important safety note: tests use the configured `DATABASE_URL_TEMPLATE` and drop every mapped table. Always point `APP_ENV=test` at a disposable test database.

## 17. Local operation

See the repository [README](../../README.md) for setup, migrations, test execution, server launch, and an executable curl scenario.

## 18. OpenAPI / Swagger

FastAPI generates both automatically while the server runs:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- OpenAPI JSON: `http://127.0.0.1:8000/openapi.json`

## 19. Project structure and navigation

```text
app/
  main.py                 FastAPI composition root
  api/deps.py             database/current-user dependencies
  api/v1/router.py        v1 route aggregation
  api/v1/endpoints/       thin auth/folder/file/permission controllers
  core/                   environment settings, JWT/passwords, logging
  db/session.py           async engine/session factory
  db/seed.py              two local demonstration users
  models/                 SQLAlchemy entities and relationships
  schemas/drive.py        Pydantic request/response contracts
  services/               use cases, access checks, filesystem adapter
migrations/               Alembic environment and version history
tests/                    async API/service tests and fixtures
alembic.ini               migration configuration
pytest.ini                pytest async/import settings
requirements.txt          Python dependencies
```

For a new endpoint, start at `app/api/v1/router.py`, open the matching endpoint module, then follow its service call into `app/services`. For storage/schema work, compare the model with the latest migration and its Pydantic contract.

## 20. Endpoint catalog

All routes except login require `Authorization: Bearer <JWT>`.

| Method | Path | Request | Success response | Required access |
|---|---|---|---|---|
| POST | `/api/v1/auth/token` | Form: `username` (email), `password` | `200` token JSON | Public |
| POST | `/api/v1/drive/folders` | JSON `FolderCreate` | `201` `FolderRead` | Authenticated; editor on parent if supplied |
| GET | `/api/v1/drive/folders/{folder_id}/contents` | — | `200` folders/files JSON | Viewer on folder |
| DELETE | `/api/v1/drive/folders/{folder_id}` | — | `204` | Editor on folder |
| POST | `/api/v1/drive/folders/{folder_id}/files` | Multipart field `upload` | `201` `FileRead` | Editor on folder |
| GET | `/api/v1/drive/files/{file_id}/download` | — | `200` binary file | Viewer on file |
| DELETE | `/api/v1/drive/files/{file_id}` | — | `204` | Editor on file |
| POST | `/api/v1/drive/{resource_type}/{resource_id}/share` | JSON `{user_id, role}` | `201` `PermissionRead` | Editor on resource |
| GET | `/api/v1/drive/{resource_type}/{resource_id}/permissions` | — | `200` permission array | Editor on resource |
| DELETE | `/api/v1/drive/permissions/{permission_id}` | — | `204` | Editor on permission's resource |

The path parameter `resource_type` must be exactly `file` or `folder`; this is checked in the service rather than constrained in the route schema.
