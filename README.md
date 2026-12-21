# Multi-Service Docker Compose Stack 
Small DevOps project: A polyglot microservices app (Python, Node.js, .NET, Redis, PostgreSQL) packaged behind an nginx reverse proxy, with multi-stage 
Docker builds, health checks, and Compose profiles for separate dev and prod setups.

**Attribution:** The application code (vote, result, worker and seed services) is **not my original work**: It comes from Docker's 
official sample, dockersamples/example-voting-app, licensed under Apache 2.0.

My work is the containerization and infrastructure layer: Dockerfiles, Compose setup, Nginx config, health checks, dev/prod profiles and config
handling. 

## Architecture
![architecture](imgs/compose_architecture.png)

### Service     Tech           Role
```
vote    |     Python / Flask    | Web page for casting a vote
redis   |     Redis             | Ephemeral queue that holds incoming votes
worker  |     .NET              | Moves votes from Redis into Postgres
db      |     PostgreSQL        | Stores the votes
result  |     Node.js/Socket.io | Live results page
nginx   |     Nginx             | Reverse proxy, the only published port
```

## Guide to Get Started
Prerequisite: Docker with Compose v2.


```bash
git clone https://github.com/suffragettecity/Multi-Service-Compose-Stack-.git
cd Multi-Service-Compose-Stack-
cp .env.example .env
```

Development (live reload, Node debugger on 127.0.0.1:9229):
```bash
docker compose --profile dev up --build
```

Production (small images, no source mounts, auto-restart):
```bash
docker compose --profile prod up -d --build
```

**Then open**:
Vote page: http://vote.localhost
Results: http://results.localhost

Optional: seed 3,000 fake votes:
```bash
docker compose --profile dev --profile seed up
```

Stop and clean up:
```bash 
docker compose --profile dev --profile prod down -v
```

## What changed from the original repo
### 1. Nginx Reverse Proxy
- Added an nginx service as a the single entry point on port 80. The app containers are no longer published to the host.
- Routes by hostname (vote.localhost and results.localhost) rather than by path. Both apps load assets from absolute paths (/stylesheets/...
, <base href="/index.html">), so path-based routing would break them unless the app code was changed.
- Passes through WebSocket upgrades, which the results page needs for its live Socket.io updates.
- Has a /healthz enpoint for its own health check.

### 2. Dev and prod via Compose profiles
- vote and result each have a dev and a prod variant (vote-dev/vote and result-dev/result).
- Both variants share the same network alias, so Nginx config is identical in both modes. 
- Shared settings are defined once with yaml anchors (x-vote-base, x-result-base) to avoid duplication.
- redis, db, worker and nginx have no profile, so they run in both modes.

### 3. Multi-stage builds and smaller images
- result: Rewrote a single-stage Dockerfile into deps / dev / prod stages on Node 22 Alpine. The prod image ships only production dependencies, with no nodemon, and runs as a non-root user under tini.
- worker: Upgraded from .NET 7 (end of life) to .NET 8.
- vote: Runs as a non-root user in the final stage.

### 4. Health checks
- redis uses redis-cli ping, and db uses ping_isready. These replaced the custom shell scripts with the tools already in each image.
- vote, result and nginx each have an HTTP health check. 
- Startup order uses depends_on: condition: service_healthy, so no service starts before its dependencies are ready. 
- worker has no HTTP endpoint to check, so it relies on restart: unless-stopped and its built-in reconnect logic.

### 5. Network isolation and config
- Two networks: front-tier (Nginx <-> web apps) and back-tier (apps <-> data stores). Redis and Postgres are unreachable from Nginx.
- Database credentials moved into a git-ignored .env file, with a committed .env.example.

### 6. Cleanup
- Removed files not used by this project: Swarm and Kubernetes manifests, and the upstream CI workflows that published to Docker's own
  registry.

## Credits and Licence
Original application: dockersamples/example-voting-app by Docker, Inc. and contributors.
Licensed under the Apache License 2.0. This repository keeps the original license; my changes are released under the same terms.