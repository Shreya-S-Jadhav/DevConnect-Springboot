# DevConnect API (Group B — Lab 01)

Spring Boot backend for **DevConnect**, implementing the **Developer** and **Project** modules end-to-end with DTOs at the API boundary, service-layer mapping, and Spring Data JPA / JPQL queries.

---

## 1. Setup & Database Instructions

### Prerequisites
- Java 17+ (tested with JDK 24)
- PostgreSQL 19 (running on `localhost:5432`)

### Database Setup
Connect to PostgreSQL (`psql -U postgres`) and run:
```sql
CREATE USER devconnect_b WITH PASSWORD '<your-password>';
CREATE DATABASE "devconnectB" OWNER devconnect_b;
GRANT ALL PRIVILEGES ON DATABASE "devconnectB" TO devconnect_b;
```
Configure `src/main/resources/application.properties` with your local credentials (do not commit real passwords).

### Run the Application
```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-24"
.\mvnw.cmd spring-boot:run
```
The server starts on `http://localhost:8080`.

---

## 2. API Endpoints

### Health
- `GET /health` — Health check
- `GET /api/v1/status` — Service status

### Developers (`/api/v1/developers`)
| Method | Endpoint | Description | Status Codes |
|---|---|---|---|
| `POST` | `/api/v1/developers` | Create a developer | `201 Created`, `409 Conflict` |
| `GET` | `/api/v1/developers` | List all developers | `200 OK`, `204 No Content` |
| `GET` | `/api/v1/developers/{id}` | Get developer by ID | `200 OK`, `404 Not Found` |
| `PUT` | `/api/v1/developers/{id}` | Full update of developer | `200 OK`, `404 Not Found` |
| `PATCH` | `/api/v1/developers/{id}` | Partial update (omitted/`null` fields unchanged) | `200 OK`, `404 Not Found` |
| `GET` | `/api/v1/developers/search?skill={name}` | Search developers by skill (case-insensitive) | `200 OK`, `204 No Content` |

### Projects (`/api/v1/projects`)
| Method | Endpoint | Description | Status Codes |
|---|---|---|---|
| `POST` | `/api/v1/projects` | Create a project (resolves `ownerId`) | `201 Created`, `404 Not Found` |
| `GET` | `/api/v1/projects` | List all projects | `200 OK`, `204 No Content` |
| `GET` | `/api/v1/projects/{id}` | Get project by ID | `200 OK`, `404 Not Found` |
| `PUT` | `/api/v1/projects/{id}` | Full update of project | `200 OK`, `404 Not Found` |
| `PATCH` | `/api/v1/projects/{id}` | Partial update (omitted/`null` fields unchanged) | `200 OK`, `404 Not Found` |
| `GET` | `/api/v1/projects/search?skill={name}` | Search projects by owner/member skill | `200 OK`, `204 No Content` |
| `GET` | `/api/v1/projects/developer/{developerId}` | List projects owned by or involving a developer | `200 OK`, `204 No Content`, `404 Not Found` |

---

## 3. DTO Contracts

- **Developer**
  - `CreateDeveloperRequestDTO` / `UpdateDeveloperRequestDTO` / `PatchDeveloperRequestDTO`: `name`, `email`, `phoneNumber`, `bio`, `city` (on PUT/PATCH), `yearsOfExperience`, `gitHubUrl`, `linkedInUrl`.
  - `DeveloperResponseDTO`: `id`, `name`, `email`, `bio`, `yearsOfExperience`, `githubUrl`, `linkedinUrl`, `skills` (list of skill names), `createdAt`, `updatedAt`.
- **Project**
  - `CreateProjectRequestDTO` / `UpdateProjectRequestDTO` / `PatchProjectRequestDTO`: `title`, `description`, `status` (`OPEN`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`), `ownerId`.
  - `ProjectResponseDTO`: `id`, `title`, `description`, `status`, `ownerId`, `ownerName`, `memberCount`, `createdAt`, `updatedAt`.

---

## 4. Verification Checklist (Postman / curl)
1. **Create & Retrieve**: `POST /api/v1/developers`, then `GET /api/v1/developers/{id}` and `GET /api/v1/developers`.
2. **Duplicate Conflict**: `POST /api/v1/developers` with the same `email` or `phoneNumber` → `409 Conflict`.
3. **PUT vs PATCH**: `PUT /api/v1/developers/{id}` replaces all fields; `PATCH /api/v1/developers/{id}` with only `{"bio": "Updated"}` leaves other fields unchanged.
4. **Projects**: `POST /api/v1/projects` with valid `ownerId` → `201 Created`; invalid `ownerId` → `404 Not Found`.
5. **Project Queries**: `GET /api/v1/projects/developer/{developerId}` and `GET /api/v1/projects/search?skill=Java`.
6. **Persistence**: Restart the app and re-run `GET` requests to confirm data persists in PostgreSQL.
