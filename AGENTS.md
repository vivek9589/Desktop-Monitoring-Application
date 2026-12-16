# AGENTS.md

## Project snapshot
- Maven multi-module Spring Boot app (Java 17, parent `pom.xml`, Spring Boot 3.5.11).
- Modules (folder = Maven module): `monitoring-server` (REST API, port 9090 by default), `monitoring-agent` (desktop/Swing agent, local auth port 8888), `monitoring-commonn` (shared DTOs/exceptions; artifactId is `monitoring-common`, note folder name).
- Main classes: `monitoring-server/.../server/module/ServerApplication.java`, `monitoring-agent/.../agent/AgentApplication.java`.
- No automated tests or CI workflows were found in the repo (`*/src/test` empty/missing, no `.github/workflows`).

## Commands (Windows; use `mvnw.cmd`)
- Build all: `mvnw.cmd clean package -DskipTests`
- Build one module (and deps): `mvnw.cmd -pl monitoring-server -am package -DskipTests` (or `monitoring-agent`)
- Run server (dev): `mvnw.cmd -pl monitoring-server spring-boot:run`
- Run agent (dev): `mvnw.cmd -pl monitoring-agent spring-boot:run` (or run `AgentApplication` from IDE)
- Run built jars: `java -jar monitoring-server\target\monitoring-server-*.jar` / `java -jar monitoring-agent\target\monitoring-agent-*.jar`
- Docker (server image only): `docker build -t monitoring-server .` then run with env vars; `docker-compose.yml` starts MySQL + a prebuilt server image (see gotchas).

## Config / runtime gotchas
- Server config is env-driven (`monitoring-server/src/main/resources/application.properties`): required `DB_URL`, `DB_USER`, `DB_PASS`, `JWT_SECRET`, `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET`, `MAIL_USER`, `MAIL_PASS`. Agent uses `SERVER_URL`/`app.base-url` and `BACKEND_API_KEY` (`monitoring-agent/src/main/resources/application.properties`).
- README references `.env.example`, but no `.env.example` is present; do not commit secrets. `docker-compose.yml` currently contains hardcoded credentials and a port mismatch (`8080:8080` + `SERVER_PORT=8080` while app/Dockerfile default to 9090) — reconcile ports/env before relying on compose.
- Root `pom.xml` has an `exec-maven-plugin` bound to `validate` that runs `node validate.js` (and `validate.js` spawns `node service` detached). Maven lifecycle commands will invoke this; ensure Node is available and be aware of this side effect.
- Security is intentionally/permissively open right now: `monitoring-server/.../module/config/SecurityConfig.java` uses `anyRequest().permitAll()` with JWT/role rules commented out. Preserve this context when changing auth.
- Agent is not headless (`spring.main.headless=false`, AWT/Swing login dialog via `TokenManager`/`LoginDialogProvider`); it skips tracking until authenticated. Server also sets `java.awt.headless=false`.
- API responses use `ApiResponse<T>` (`monitoring-commonn/.../common/dto/ApiResponse.java`); shared exceptions live in `monitoring-commonn/.../common/exception`.
- Browser extension (`extension/`) has hardcoded LAN URLs in both `extension/config.js` (`BASE_URL`) and `extension/manifest.json` (`host_permissions`); keep them consistent with the server URL when changing.

## Where to look
- Server feature code is organized by module under `monitoring-server/src/main/java/com/braininventory/monitoring/server/module/` (`auth`, `user`, `organization`, `device`, `activitybackend`, `productivity`, `dashboard`, `project`, `notification`, `config`).
- Agent feature code is under `monitoring-agent/src/main/java/com/braininventory/monitoring/agent/` (`activity`, `apptracking`, `website`, `screenshot`, `client`, `config`).
- `README.md` has the fuller product/API overview; prefer executable config (`pom.xml`, `application.properties`, `Dockerfile`, `docker-compose.yml`) when docs disagree.
