# Desktop Monitoring Application

A workforce/desktop activity monitoring platform for organizations. It consists of a Spring Boot **backend server**, a cross-platform **desktop agent** that runs on employee machines, a shared **common library**, and a **Chrome extension** that reports the active browser tab.

The system captures screenshots, tracks active applications and websites, measures keyboard/mouse activity and idle time, and exposes dashboards and productivity reports for admins and employees.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the repository](#1-clone-the-repository)
  - [2. Configure environment variables](#2-configure-environment-variables)
  - [3. Create the database](#3-create-the-database)
  - [4. Build the project](#4-build-the-project)
  - [5. Run the server](#5-run-the-server)
  - [6. Run the desktop agent](#6-run-the-desktop-agent)
  - [7. Load the browser extension](#7-load-the-browser-extension)
- [Configuration Reference](#configuration-reference)
  - [Server](#server)
  - [Agent](#agent)
  - [Browser extension](#browser-extension)
- [API Overview](#api-overview)
- [Docker Deployment](#docker-deployment)
- [How Monitoring Works](#how-monitoring-works)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- **Authentication & onboarding** – registration, login, logout, organization onboarding, password reset via email, and JWT-based sessions.
- **Organization management** – organizations, organization settings, and per-organization monitoring settings.
- **Employee / user management** – invite employees by email, list active employees, and look up users by email.
- **Screenshot monitoring** – the agent captures the screen on a configurable interval and uploads it; the server stores images on Cloudinary and metadata in MySQL.
- **App usage tracking** – detects the active window/application and records sessions with start time, end time, and duration.
- **Website usage tracking** – records the active browser tab/domain and classifies websites as **productive**, **unproductive**, or **neutral**.
- **Activity & idle tracking** – global keyboard/mouse hooks plus idle detection drive activity status.
- **Productivity reporting** – daily, yesterday, weekly, custom-range, and trend reports per agent.
- **Dashboards** – admin dashboard (organization-wide) and per-user dashboard with summaries, trends, app usage, website usage, and screenshots.
- **Project & task management** – projects, tasks, priorities, statuses, comments, and project members.
- **Device registry** – register devices and receive heartbeats (creation, update, listing, lookup by ID).
- **Email notifications** – employee invitations and password-reset emails via SMTP.
- **API documentation** – OpenAPI/Swagger UI (springdoc).

---

## Architecture

```
┌──────────────────────────┐        ┌──────────────────────────┐
│  Desktop Agent (Java)    │        │  Chrome Extension        │
│  • screenshots           │        │  • active tab URL/title  │
│  • active app/window     │        │  • sends to server       │
│  • keyboard/mouse/idle   │        └────────────┬─────────────┘
│  • local login (port 8888)│                     │
└────────────┬─────────────┘                     │
             │  HTTP (JWT bearer)                │  HTTP
             ▼                                   ▼
      ┌───────────────────────────────────────────────┐
      │        monitoring-server (Spring Boot)        │
      │  REST API • JWT security • JPA • Swagger       │
      └───────────────┬───────────────────────────────┘
                      │
          ┌───────────┴────────────┐
          ▼                        ▼
   ┌─────────────┐          ┌─────────────┐
   │  MySQL 8    │          │ Cloudinary  │
   │  metadata   │          │ screenshots │
   └─────────────┘          └─────────────┘
```

- **monitoring-common** is a shared library (DTOs, API response envelope, exceptions) used by both the server and the agent.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.5.x (Web, Data JPA, Security, Validation, Mail, Thymeleaf) |
| Build | Maven (multi-module) + Maven Wrapper |
| Database | MySQL 8 |
| Auth | JWT (`jjwt` 0.11.5) |
| Image storage | Cloudinary (`cloudinary-http44` 1.39.0) |
| Desktop hooks | JNativeHook 2.2.2, JNA 5.13.0 |
| API docs | springdoc-openapi 2.8.5 |
| Browser extension | Chrome Manifest V3 (JavaScript) |
| Containerization | Docker, Docker Compose |

---

## Repository Structure

```
Desktop-Monitoring-Application/
├── pom.xml                     # Parent POM (modules, versions)
├── mvnw / mvnw.cmd             # Maven Wrapper
├── docker-compose.yml          # MySQL + server
├── Dockerfile                  # Multi-stage build of monitoring-server
├── .env.example                # Template for local environment variables
├── extension/                  # Chrome (Manifest V3) extension
│   ├── manifest.json
│   ├── config.js
│   ├── background.js
│   └── utils/logger.js
├── monitoring-commonn/         # Shared DTOs & exceptions (artifact: monitoring-common)
├── monitoring-server/          # Spring Boot backend (port 9090)
│   └── src/main/java/com/braininventory/monitoring/server/module/
│       ├── auth/               # login, register, JWT, password reset
│       ├── user/               # employees, invitations
│       ├── organization/       # orgs + settings
│       ├── device/             # device registry / heartbeat
│       ├── activitybackend/    # screenshots, apps, websites, active tab
│       ├── productivity/       # productivity reports
│       ├── dashboard/          # admin & user dashboards
│       ├── project/            # projects, tasks, comments
│       ├── notification/       # email notifications
│       └── config/             # security, swagger, cloudinary, web
└── monitoring-agent/           # Desktop agent (Spring Boot + Swing login)
    └── src/main/java/com/braininventory/monitoring/agent/
        ├── activity/           # keyboard/mouse tracking, idle detection
        ├── apptracking/        # active window detection (Win/Mac/Linux)
        ├── website/            # browser detection & website sessions
        ├── screenshot/         # capture, local storage, upload
        ├── client/             # HTTP clients to the server
        └── config/             # token manager, local auth, login dialog
```

---

## Prerequisites

- **JDK 17+**
- **Maven 3.8+** (or use the included `./mvnw` / `mvnw.cmd`)
- **MySQL 8+** (local install or Docker)
- **Google Chrome / Chromium** – to load the extension
- A **Cloudinary** account (cloud name, API key, API secret)
- An SMTP account (e.g. Gmail app password) for email features

---

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd Desktop-Monitoring-Application
```

### 2. Configure environment variables

The server and agent read credentials from environment variables. Copy the template and fill in your own values:

```bash
cp .env.example .env
```

`.env` is git-ignored, so your credentials stay local. At minimum, provide:

```properties
DB_URL=jdbc:mysql://localhost:3306/DesktopMonitoringDB?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
DB_USER=root
DB_PASS=your_password

CLOUD_NAME=your_cloud_name
CLOUD_API_KEY=your_api_key
CLOUD_API_SECRET=your_api_secret

JWT_SECRET=a_long_random_secret
JWT_EXPIRATION=3600000

MAIL_USER=your_email@example.com
MAIL_PASS=your_app_password

BACKEND_API_KEY=dev-secret-key
AGENT_ID=agent-001
```

> Load these into your shell before starting the apps (for example with `set -a; source .env; set +a` on Linux/macOS, or set them in your IDE run configuration on Windows).

### 3. Create the database

```sql
CREATE DATABASE DesktopMonitoringDB;
```

Schema is created/updated automatically by Hibernate (`spring.jpa.hibernate.ddl-auto=update`).

Or let Docker Compose start MySQL for you (see [Docker Deployment](#docker-deployment)).

### 4. Build the project

Use the wrapper so you don't need a global Maven install:

```bash
# Linux / macOS
./mvnw clean package -DskipTests

# Windows
mvnw.cmd clean package -DskipTests
```

Build outputs:

| Module | Artifact |
|---|---|
| Server | `monitoring-server/target/monitoring-server-*.jar` |
| Agent | `monitoring-agent/target/monitoring-agent-*.jar` |
| Common | `monitoring-commonn/target/monitoring-common-*.jar` |

### 5. Run the server

```bash
java -jar monitoring-server/target/monitoring-server-*.jar
```

The server starts on **http://localhost:9090** by default.

- Swagger UI: `http://localhost:9090/swagger-ui.html`
- OpenAPI JSON: `http://localhost:9090/v3/api-docs`
- A Postman collection is included: `BI Work Monitor Postman Collection`

### 6. Run the desktop agent

```bash
java -jar monitoring-agent/target/monitoring-agent-*.jar
```

Or run `AgentApplication` from your IDE. On first launch, a Swing login dialog appears if no valid token is stored. The agent also exposes a local authentication endpoint on port **8888**.

Useful agent settings (environment variables / properties):

| Property | Default | Description |
|---|---|---|
| `app.base-url` | `http://localhost:9090` | Server URL (`SERVER_URL`) |
| `agent.id` | `agent-001` | Agent identifier (`AGENT_ID`) |
| `agent.screenshot.interval-minutes` | `20` | Screenshot capture interval |
| `agent.app.interval` | `5000` | Active-app polling interval (ms) |
| `agent.website.interval` | `5000` | Website polling interval (ms) |
| `agent.tracking.activity-rate-ms` | `5000` | Activity sampling interval (ms) |
| `agent.tracking.idle-check-rate-ms` | `5000` | Idle check interval (ms) |
| `agent.screenshot.storage-path` | `./screenshots` | Local screenshot directory |

### 7. Load the browser extension

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select the `extension/` folder.
4. Update `extension/config.js` (`BASE_URL`) and the `host_permissions` in `extension/manifest.json` to point at your server (replace the hard-coded LAN IP with `http://localhost:9090` or your deployed URL).

The extension listens for tab activation/update events and POSTs `{ url, title, timestamp }` to `/api/active-tab`.

---

## Configuration Reference

### Server

`monitoring-server/src/main/resources/application.properties`

| Property | Env var | Description |
|---|---|---|
| `server.port` | `SERVER_PORT` | HTTP port (default `9090`) |
| `app.base-url` | – | Public base URL used in email links |
| `spring.datasource.url` | `DB_URL` | JDBC URL |
| `spring.datasource.username` | `DB_USER` | DB user |
| `spring.datasource.password` | `DB_PASS` | DB password |
| `jwt.secret` | `JWT_SECRET` | JWT signing secret |
| `jwt.expiration` | – | Token lifetime (ms, default 1 hour) |
| `cloudinary.cloud_name` | `CLOUD_NAME` | Cloudinary cloud |
| `cloudinary.api_key` | `CLOUD_API_KEY` | Cloudinary key |
| `cloudinary.api_secret` | `CLOUD_API_SECRET` | Cloudinary secret |
| `spring.mail.username` | `MAIL_USER` | SMTP user |
| `spring.mail.password` | `MAIL_PASS` | SMTP password / app password |

### Agent

`monitoring-agent/src/main/resources/application.properties` also supports `SERVER_URL` and `BACKEND_API_KEY`. The agent stores its JWT locally and skips tracking while unauthenticated.

### Browser extension

| File | Setting |
|---|---|
| `extension/config.js` | `CONFIG.BASE_URL`, `CONFIG.API_ACTIVE_TAB`, `CONFIG.LOG_LEVEL` |
| `extension/manifest.json` | `host_permissions` must match `BASE_URL` |

---

## API Overview

All endpoints are under `/api`. Responses use a common `ApiResponse<T>` envelope with a request ID.

| Module | Base path | Endpoints |
|---|---|---|
| Auth | `/api/auth` | `POST /register`, `POST /login`, `POST /logout`, `POST /forget-password`, `POST /reset-password`, `POST /onboard` |
| Users | `/api/users` | `GET /active/employees/{organizationId}`, `POST /invite`, `GET /by-email/{email}` |
| Organizations | `/api/organizations` | `GET /{id}`, `PATCH /{id}`, `DELETE /{id}` |
| Org settings | `/api/organizations/{organizationId}/settings` | get/update organization settings |
| Monitoring settings | `/api/organizations/{organizationId}/monitoring-settings` | get/update monitoring settings |
| Devices | `/api/devices` | `POST /`, `GET /`, `PUT /{id}`, `GET /{id}` |
| Activity | `/api/monitor` | `POST /activity` |
| Screenshots | `/api/screenshots` | `POST /upload` (multipart: `file`, `agentId`, `timestamp`), `GET /` (filter by agent/date, paged) |
| App usage | `/api/app-usage` | `POST /` |
| Website usage | `/api/website-usage` | `POST /` |
| Active tab | `/api/active-tab` | `POST /`, `GET /current` |
| Productivity | `/api/productivity` | `GET /{agentId}/daily`, `/yesterday`, `/weekly`, `/custom`, `/trend` |
| Dashboard | `/api/dashboard` | `GET /admin?organizationId=&start=&end=`, `GET /user/{userId}?start=&end=` |
| Projects | `/api/projects` | `POST /`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}`, `POST /{projectId}/users` |
| Tasks | `/api/tasks` | `POST /`, `GET /{taskId}`, `PUT /{taskId}`, `DELETE /{taskId}`, `GET /project/{projectId}`, `GET /user/{userId}` |

> The checked-in `SecurityConfig` currently permits all requests. Enable the commented-out route rules and role checks before deploying to production.

---

## Docker Deployment

`docker-compose.yml` starts MySQL 8 and the server image (`vivek9589/monitoring-server:latest`). It reads credentials from your local `.env` file (Docker Compose loads it automatically):

```bash
docker compose up --build
```

| Service | Port | Notes |
|---|---|---|
| `mysql` | 3306 (internal) | Database `DesktopMonitoringDB`, root password `password` |
| `monitoring-server` | `8080:8080` | Waits for MySQL health check |

The `Dockerfile` builds the server in a multi-stage build (`maven:3.9.6-eclipse-temurin-17` → `eclipse-temurin:17-jre`) and exposes **9090**. Build and run the image directly with:

```bash
docker build -t monitoring-server .
docker run -p 9090:9090 --env-file .env monitoring-server
```

> Make sure `SERVER_PORT`, the compose port mapping, and the container's exposed port agree. The checked-in compose file maps `8080:8080` while the app defaults to `9090`.

See [`README.Docker.md`](README.Docker.md) for additional build/publish notes.

---

## How Monitoring Works

1. **Local authentication** – the agent opens a login dialog and authenticates against `/api/auth/login`. The returned JWT is stored by `TokenManager`; tracking is skipped until a token exists.
2. **Activity** – JNativeHook captures keyboard/mouse events; the agent samples activity and marks the user idle when there is no input.
3. **Applications** – platform-specific detectors (Windows via JNA/Psapi, macOS, Linux) read the foreground window. When the app/window changes, an app-usage session is sent.
4. **Websites** – the extension (and/or browser detection in the agent) reports the active URL. The server extracts the domain and classifies it using stored rules, falling back to heuristics (GitHub/Stack Overflow → productive; YouTube/Netflix → unproductive; otherwise neutral).
5. **Screenshots** – every configured interval the agent captures the screen, saves it locally, and uploads it. The server pushes it to Cloudinary and stores the URL plus metadata.
6. **Reporting** – the server aggregates activity, app, website, and screenshot data into productivity reports and admin/user dashboards.

---

## Security Notes

> **Read this before deploying.**

- **Rotate any previously committed secrets.** Earlier revisions of this repository committed a real-looking Cloudinary key/secret, SMTP password, and JWT secret. They have been removed from the working tree (`.env` is now git-ignored and `docker-compose.yml` reads from environment variables), but they still exist in git history. Rotate those credentials and consider rewriting history.
- **Never commit `.env`.** Start from `.env.example`; only `application.properties` placeholders should reference environment variables.
- **Security is currently disabled.** `SecurityConfig` uses `.anyRequest().permitAll()`. Restore the intended `authenticated()` rules, role-based access (`@PreAuthorize`), and restrict CORS/host permissions before production.
- **Transport is plain HTTP.** Use HTTPS in production, especially since the agent transmits screenshots and JWT tokens.
- **Monitoring consent.** Desktop monitoring captures screenshots and input activity. Ensure employees are informed and that deployment complies with applicable privacy and labor laws.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `DB_URL`/`JWT_SECRET` not found | Export the variables from `.env` or set them in your run configuration |
| Docker Compose warns about unset variables | Create `.env` from `.env.example` before running `docker compose` |
| MySQL connection refused | Start MySQL, verify port `3306`, and confirm the database exists |
| Agent never uploads data | Ensure the agent is logged in and `SERVER_URL` points at the running server |
| Extension reports CORS/host errors | Match `BASE_URL` in `config.js` with `host_permissions` in `manifest.json` |
| Screenshot upload fails | Verify Cloudinary credentials and outbound network access |
| Emails not sent | Use a Gmail app password (not the account password) and enable SMTP |
| Docker container exits immediately | Confirm `SERVER_PORT` matches the published port and MySQL is healthy |

---

## License

No license file is included in this repository. Add one (for example, proprietary or MIT) before distributing the project.
