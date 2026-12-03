# Hive Beginner Guide

Welcome! This guide explains what this project does, how its main pieces fit together, and what Docker is doing. It is written for someone who is new to programming and cybersecurity.

For the short project overview, see [README.md](./README.md). For deeper lessons, see the files in [learn/](./learn/).

## 1. What is Hive?

Hive is a **honeypot**: a decoy computer service that researchers can use to observe and study activity. It pretends to offer services such as SSH, a website, FTP, MySQL, and Redis. When someone connects, Hive records what they try to do and displays the information on a dashboard.

Think of it like a pretend shop with cameras. The shop looks real enough to attract attention, but the cameras record what visitors try. The project is for learning and defensive security; it is not a real computer for safely running unknown programs.

### Important safety rules

- Run the project only on your own computer or on a network where you have permission.
- Do not forward its ports to the public internet unless an adult or qualified administrator has planned and secured that deployment.
- Hive records submitted usernames, passwords, commands, and connection details. Use made-up test credentials only. Never type a real password.
- The SSH shell is a simulation. It uses a pretend filesystem and pretend command responses; it is not a normal shell on your computer. Even so, treat everything you type as recorded.

## 2. Start the development version on Windows

You need Git and Docker Desktop with Docker Compose enabled. If you have already cloned the repository, open PowerShell in the repository folder and change to this project:

```powershell
cd .\PROJECTS\advanced\honeypot-network
```

If you have not cloned it yet, clone the repository first, then enter the project folder:

```powershell
git clone https://github.com/CarterPerez-dev/Cybersecurity-Projects.git
cd .\Cybersecurity-Projects\PROJECTS\advanced\honeypot-network
```

On the first run, copy the example settings file. Do not overwrite an existing `.env` file:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Build and start the development containers, create the database tables, then restart the backend so it can use those tables:

```powershell
docker compose -f dev.compose.yml up -d --build
docker compose -f dev.compose.yml exec backend go run ./cmd/hive migrate up
docker compose -f dev.compose.yml restart backend
```

Open the dashboard at <http://localhost:56722>. To connect to the **local fake SSH service**, open another PowerShell window and run:

```powershell
ssh root@localhost -p 1262
```

Use a made-up password. The fake shell may show pretend system information and responses. Do not enter real secrets or download/run files.

Useful Docker commands:

```powershell
docker compose -f dev.compose.yml ps
docker compose -f dev.compose.yml logs -f backend
docker compose -f dev.compose.yml down
```

`ps` lists containers, `logs` shows what a service is saying, and `down` stops the stack. Avoid `docker compose down -v` unless you deliberately want to erase the database and other saved Docker volumes.

## 3. What the ports mean

Docker connects a **host port** on your computer to a **container port** inside Docker. In a mapping such as `1262:2222`, the left number (`1262`) is where your computer connects; the right number (`2222`) is where the service listens inside its container.

These are the development mappings in [dev.compose.yml](./dev.compose.yml):

| What you connect to | Host port | Container port | Example |
|---|---:|---:|---|
| Dashboard (Vite) | 56722 | 5173 | Open `http://localhost:56722` |
| SSH honeypot | 1262 | 2222 | `ssh root@localhost -p 1262` |
| HTTP honeypot | 8339 | 8080 | Open `http://localhost:8339` |
| FTP honeypot | 2633 | 2121 | FTP client connects to port 2633 |
| SMB honeypot | 4459 | 4450 | SMB client connects to port 4459 |
| MySQL honeypot | 3344 | 3307 | MySQL client connects to port 3344 |
| Pretend Redis service | 6355 | 6380 | Redis client connects to port 6355 |
| Backend API | 8184 | 8000 | `http://localhost:8184/api/health` |
| PostgreSQL database | 53743 | 5432 | Normally used by the containers |
| Redis used by Hive | 16329 | 6379 | Normally used by the containers |

The last two Redis rows refer to different things:

- **Redis on container port 6379** is a real Redis database used by Hive to keep an event stream.
- **The pretend Redis service on container port 6380** is part of the honeypot. It imitates a Redis service that a visitor might connect to.

The production [compose.yml](./compose.yml) uses different host ports. Its defaults come from `.env.example`; do not assume the development and production port numbers are the same.

## 4. How information travels through Hive

Here is the main path, in simple terms:

```text
Visitor connects to a fake service
              |
              v
The service creates an event
              |
              v
The in-memory event bus shares it with interested parts of Hive
              |
              v
The processor adds useful context and saves the event
       |                       |
       v                       v
PostgreSQL database       Redis event stream
       |
       v
Backend API ------ WebSocket events ------> Dashboard in your browser
```

An **event** is one recorded thing, such as a connection, login attempt, command, web request, or file upload. A **session** is a group of events from one connection.

The processor can add location information when a GeoIP database is available, check events against MITRE ATT&CK detection rules, and save records to PostgreSQL. Events are also published to Redis. The dashboard asks the backend API for pages of saved information and uses a WebSocket connection to receive live events.

The MITRE ATT&CK labels are clues produced by rules; they do not prove who someone is or what they intended. GeoIP information is approximate, and local/private addresses usually do not have useful public location data.

## 5. The code, folder by folder

### Backend (Go)

The backend is the program that listens for connections, creates events, stores information, and serves the API.

| Folder | What it is for |
|---|---|
| `cmd/hive/` | The small starting point for the `hive` command-line program. |
| `internal/cli/` | Commands such as `serve`, `migrate`, and `keygen`; `serve` starts the services. |
| `internal/config/` | Default settings, ports, service names, and environment-variable overrides. |
| `pkg/types/` | Shared data shapes such as `Event`, `Session`, `Attacker`, `Credential`, and `IOC`. |
| `internal/sshd/` | Fake SSH server, pretend filesystem, command responses, and terminal-style shell. |
| `internal/httpd/` | Fake web service and its pretend WordPress/phpMyAdmin-style pages and request traps. |
| `internal/ftpd/` | Fake FTP service and handling of FTP connections and uploads. |
| `internal/smbd/` | Fake SMB service; responds to protocol negotiation requests. |
| `internal/mysqld/` | Fake MySQL service; handles its greeting and selected client messages. |
| `internal/redisd/` | Fake Redis service; understands a limited set of Redis-style commands. |
| `internal/event/` | The in-memory event bus and the workers that process events. |
| `internal/session/` | Tracks active connections and records SSH terminal sessions for replay. |
| `internal/store/` | Interfaces and code for saving data to PostgreSQL and publishing to Redis. |
| `internal/api/` | REST API routes and the WebSocket endpoint used by the dashboard. |
| `internal/geo/` | Optional lookup of country/city/organization information from a GeoIP database. |
| `internal/mitre/` | Rules that connect some observed behavior to MITRE ATT&CK techniques. |
| `internal/intel/` | Finds indicators of compromise (IOCs), recognizes some client tools, and formats intelligence exports. |
| `internal/ratelimit/` | Limits how quickly one IP address can make connections. |
| `internal/ui/` | Small terminal display helpers, such as the startup banner. |

The fake services are simplified simulations, not complete copies of SSH, FTP, SMB, MySQL, or Redis products. Their purpose is to record activity safely, not to provide real databases or a real computer shell.

### Frontend (React and TypeScript)

The frontend is the website shown in your browser.

| Folder or file | What it is for |
|---|---|
| `frontend/src/main.tsx` | Starts the React application in the browser page. |
| `frontend/src/App.tsx` | Sets up shared app features such as page routing and notifications. |
| `frontend/src/core/app/` | Navigation and the shared page frame. |
| `frontend/src/core/api/` | The HTTP client and settings for asking the backend for data. |
| `frontend/src/core/lib/` | Shared browser utilities, including live WebSocket event state. |
| `frontend/src/pages/` | The Dashboard, Events, Sessions, Attackers, MITRE, and Intel pages. |
| `frontend/src/components/` | Reusable parts such as maps, event feeds, statistic cards, and session playback. |
| `frontend/src/styles/` | Global styles and design tokens. |

In development, Vite serves the frontend and forwards `/api` and `/ws` requests to the backend. In production, Nginx serves the built website and forwards those same kinds of requests to the backend.

### Database, Docker, and other folders

| File or folder | What it is for |
|---|---|
| `migrations/` | Numbered SQL instructions that create or change the PostgreSQL tables. Run `migrate up` before the backend can use a new database. |
| `infra/docker/` | Docker build recipes for the Go backend and frontend, in development and production versions. |
| `infra/nginx/` | Nginx settings for serving the production website and forwarding API/WebSocket traffic. |
| `infra/redis/` | Settings for the real Redis database used by the project. |
| `data/` | Local runtime data, such as generated keys or downloaded data; contents may be ignored by Git. |
| `testdata/` | Small sample inputs used by tests. |
| `learn/` | Longer lessons about the project and its ideas. |
| `Justfile` | Shortcuts for common tasks such as tests, linting, and Docker commands. `just` is optional. |
| `.air.toml` | Settings for Air, the Go development tool that rebuilds the backend when code changes. |
| `go.mod` and `go.sum` | The Go module name, Go version, package list, and verified package checksums. |
| `frontend/package.json` and `frontend/pnpm-lock.yaml` | Frontend scripts and packages, plus the exact locked package versions. |
| `.env.example` | Example environment values for Compose. Copy it to `.env`; keep private values out of Git. |
| `dev.compose.yml` | Starts the development version, with source folders mounted for fast changes. |
| `compose.yml` | Starts the production-style version. |
| `cloudflared.compose.yml` | Optional Cloudflare Tunnel service. A tunnel can make a local service reachable from elsewhere; do not enable it casually. |
| `install.sh` | Optional helper for installing and checking local development tools; Docker users do not need it for the Quick Start. |

## 6. What Docker does

Docker is like a set of small, separate boxes for programs:

- An **image** is a recipe for a box, including the program and the files it needs.
- A **container** is a running box made from an image.
- A **Compose file** is a list of the boxes to start, how they connect, which ports to publish, and which folders to keep.
- A **volume** is a storage area that survives when a container is stopped or replaced.

The development and production setups are different on purpose:

| Development: `dev.compose.yml` | Production-style: `compose.yml` |
|---|---|
| Uses the Go source folder mounted into the backend container. | Compiles Go into a small executable image. |
| Air rebuilds Go code after changes. | Runs the compiled program without the Go compiler. |
| Vite serves the frontend and supports quick changes. | Vite builds static website files; Nginx serves them. |
| Uses development port mappings shown above. | Uses host ports from `.env`, with defaults shown in `.env.example`. |

Important image versions in these files are Go 1.25, Node 25, PostgreSQL 18, Redis 8.0, and Nginx 1.29. The frontend containers install the pinned pnpm version 10.29.1. The development backend installs Air v1.66.1, which matches the project's Go 1.25 version.

The database and application data are saved in named volumes. Stopping containers with `docker compose down` keeps those volumes. Removing volumes erases their contents, so do not add `-v` unless you mean to delete saved data.

## 7. Dependencies: what the project borrows

Most projects use packages made by other developers. A dependency is one of those packages. The lock/checksum files help keep versions repeatable.

### Go backend packages

These are the main direct Go packages listed in [go.mod](./go.mod):

| Package | Kid-friendly explanation |
|---|---|
| `github.com/fatih/color` | Adds color to command-line messages. |
| `github.com/go-chi/chi/v5` | Helps connect web addresses such as `/api/events` to the right backend function. |
| `github.com/google/uuid` | Makes unique IDs for sessions and events. |
| `github.com/jackc/pgx/v5` | Lets Go talk to PostgreSQL. |
| `github.com/oschwald/maxminddb-golang` | Reads MaxMind GeoIP database files when one is installed. |
| `github.com/pressly/goose/v3` | Applies numbered database migrations. |
| `github.com/redis/go-redis/v9` | Lets Go talk to the real Redis database. |
| `github.com/rs/zerolog` | Writes structured log messages that are easier for programs to read. |
| `github.com/spf13/cobra` | Builds the `hive serve`, `hive migrate`, and other commands. |
| `github.com/stretchr/testify` | Makes Go tests easier to write and read. |
| `github.com/tidwall/redcon` | Helps implement the limited fake Redis protocol service. |
| `golang.org/x/crypto` | Provides SSH protocol and cryptography tools for the SSH honeypot. |
| `golang.org/x/sync` | Helps coordinate multiple background workers and services. |
| `golang.org/x/term` | Provides terminal behavior for the simulated SSH shell. |
| `golang.org/x/time` | Provides rate-limiting tools. |
| `gopkg.in/yaml.v3` | Reads YAML configuration files. |
| `nhooyr.io/websocket` | Sends live events to browsers over WebSockets. |

Go's standard library also supplies many basics, including networking, HTTP, JSON, files, and time.

### Frontend packages

The frontend packages are listed in [frontend/package.json](./frontend/package.json):

| Package | What it helps with |
|---|---|
| `react` and `react-dom` | Build and display the pages in the browser. |
| `react-router-dom` | Switch between Dashboard, Events, Sessions, and other pages. |
| `axios` | Send HTTP requests to the backend API. |
| `@tanstack/react-query` | Load, cache, and refresh API data. |
| `zustand` | Keep small pieces of shared browser state, including live events. |
| `@xterm/xterm` and `@xterm/addon-fit` | Display recorded terminal sessions and size the terminal display. |
| `leaflet` and `react-leaflet` | Show maps in React pages. |
| `recharts` | Draw charts. |
| `sonner` | Show small pop-up messages. |
| `zod` | Check that data has the shape the app expects. |

Development tools include TypeScript (types and checks), Vite (dev server and build tool), Sass (styles), Biome (code checks/formatting), Stylelint (SCSS checks), and React/type packages. `pnpm-lock.yaml` records the selected frontend package versions.

Docker itself also uses ready-made images: the Go and Node images build the app; PostgreSQL and Redis provide storage; Nginx serves the production website.

## 8. Words you will see

- **API:** A set of agreed ways for one program to ask another program for information.
- **WebSocket:** A connection that can stay open so the server can send new events right away.
- **Protocol:** The rules two computers follow when they talk, like a shared language.
- **IOC:** “Indicator of Compromise,” a clue such as an IP address or URL that may be useful to defenders. A clue is not proof by itself.
- **MITRE ATT&CK:** A public catalog that gives names and IDs to common attacker behaviors.
- **Migration:** A saved set of database changes, such as “create the events table.”
- **Hot reload:** A development feature that rebuilds/reloads a program after its source code changes.
- **Fake service:** A limited imitation that captures interactions; it is not the real product it resembles.

## 9. Where to start reading the code

If you want to understand how one connection becomes a dashboard event, try this path:

1. `cmd/hive/main.go` starts the command-line app.
2. `internal/cli/serve.go` connects the pieces and starts services.
3. A service such as `internal/sshd/server.go` accepts a connection and creates events.
4. `internal/event/bus.go` shares events inside the backend.
5. `internal/event/processor.go` adds context and sends events to storage.
6. `internal/api/router.go` exposes information to the dashboard.
7. `frontend/src/main.tsx` and `frontend/src/App.tsx` start the browser app.
8. `frontend/src/pages/` contains the pages that display the data.

You do not need to understand every file at once. Pick one small part, read its comments, then follow the functions it calls.
