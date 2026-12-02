# 🐳 Docker — The Complete Guide (A → Z)

### Beginner ➜ Advanced · Development ➜ Testing ➜ Production ➜ Updates

[Docker](https://img.shields.io/badge/Docker-Engine%20%2B%20Compose%20v2-2496ED?logo=docker&logoColor=white) [Node](https://img.shields.io/badge/Node.js-LTS-339933?logo=node.js&logoColor=white) [Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20macOS%20%7C%20Windows-blue) [License](https://img.shields.io/badge/License-MIT-green)

> **Last updated:** December 2026 · Docker Engine + Compose v2 (`docker compose`) · BuildKit default · Examples use Node.js (Express), but every concept works for any language.

---

## 📚 Table of Contents

1. [📅 Daily Use Master Guide (Roz ka kaam — sab ek jagah)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#0--daily-use-master-guide-roz-ka-kaam--sab-ek-jagah)
2. [How To Use This Guide](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#1-how-to-use-this-guide)
3. [Docker Lifecycle Overview](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2-docker-lifecycle-overview)
4. [What is Docker?](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3-what-is-docker)
5. [Installation (Windows / macOS / Linux)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#4-installation)
6. [Verify Your Installation](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#5-verify-your-installation)
7. [Project Setup (Sample App)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#6-project-setup-sample-app)
8. [docker init — Auto-generate Docker Files](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#7-docker-init--auto-generate-docker-files)
9. [Dockerfile — Complete Explanation](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#8-dockerfile--complete-explanation)
10. [.dockerignore](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#9-dockerignore)
11. [Build the Image](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#10-build-the-image)
12. [Run the Container](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#11-run-the-container)
13. [Go Inside the Container, Logs & Files](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#12-go-inside-the-container-logs--files)
14. [Managing Containers](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#13-managing-containers)
15. [Managing Images](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#14-managing-images)
16. [Environment Variables & Configuration](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#15-environment-variables--configuration)
17. [Volumes, Bind Mounts & tmpfs](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#16-volumes-bind-mounts--tmpfs)
18. [Networking](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#17-networking)
19. [Docker Compose — Complete Guide](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#18-docker-compose--complete-guide)
20. [Development Workflow (Hot Reload, Watch, Debugging, Dev Containers)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#19-development-workflow)
21. [Databases & Common Services (Ready-to-use)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#20-databases--common-services-ready-to-use)
22. [Dockerfiles for Popular Stacks](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#21-dockerfiles-for-popular-stacks)
23. [Docker for React Native / Expo Projects](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#22-docker-for-react-native--expo-projects)
24. [Multi-Stage Builds](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#23-multi-stage-builds)
25. [Testing with Docker](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#24-testing-with-docker)
26. [Registries (Docker Hub, GHCR, ECR, GAR, ACR, Self-hosted)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#25-registries)
27. [Image Tagging & Versioning Strategy](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#26-image-tagging--versioning-strategy)
28. [Production Deployment (VPS, Reverse Proxy, HTTPS, Logs, Backups)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#27-production-deployment)
29. [Healthchecks, Restart Policies & Resource Limits](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#28-healthchecks-restart-policies--resource-limits)
30. [Updates, Rollbacks & Maintenance](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#29-updates-rollbacks--maintenance)
31. [Debugging & Troubleshooting](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#30-debugging--troubleshooting)
32. [Cleanup & Disk Space](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#31-cleanup--disk-space)
33. [Security Best Practices](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#32-security-best-practices)
34. [Advanced Topics (BuildKit, Buildx, Bake, Contexts, Swarm, daemon.json)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#33-advanced-topics)
35. [Next Step: Kubernetes Basics](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#34-next-step-kubernetes-basics)
36. [CI/CD with GitHub Actions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#35-cicd-with-github-actions)
37. [Git & GitHub Commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#36-git--github-commands)
38. [Windows & WSL 2 Tips](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#37-windows--wsl-2-tips)
39. [Keyboard Shortcuts & Handy Tricks](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#38-keyboard-shortcuts--handy-tricks)
40. [A → Z Command Index (Cheat Sheet)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#39-a--z-command-index-cheat-sheet)
41. [🎯 Interview Guidebook (2–6 Years Experience)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#40--interview-guidebook-26-years-experience)
42. [Useful Links](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#41-useful-links)

---

## 0\. 📅 Daily Use Master Guide \(Roz ka kaam — sab ek jagah\)

> Ye section **roz** kaam aata hai. Subah se shaam tak jo Docker commands chahiye — sab yahan hai. Detail chahiye to neeche ke sections dekho.

### 0.1 Subah ka start (Morning routine)

```
# 1. Docker chal raha hai? (Windows/Mac par Docker Desktop kholo)
docker info > /dev/null && echo "Docker OK ✅"
docker version

# 2. Project folder mein jao + latest code lo
cd ~/projects/my-node-app
git pull

# 3. Sab services start (build ke saath)
docker compose up -d --build

# 4. Status check
docker compose ps

# 5. Logs dekho
docker compose logs -f api

# 6. Dev mode mein live sync (code save → container update)
docker compose watch
```

### 0.2 Daily commands — kaam ke hisaab se

| Kaam                                  | Command                                             |
| ------------------------------------- | --------------------------------------------------- |
| Sab start (background)                | `docker compose up -d`                              |
| Rebuild + start                       | `docker compose up -d --build`                      |
| Live code sync (dev)                  | `docker compose watch`                              |
| Status                                | `docker compose ps`                                 |
| Sab containers (Compose ke bahar bhi) | `docker ps -a`                                      |
| Logs follow                           | `docker compose logs -f api`                        |
| Last 100 lines                        | `docker compose logs --tail 100 api`                |
| Container ke andar jao                | `docker compose exec api sh`                        |
| Ek command chalao                     | `docker compose exec api npm run migrate`           |
| One-off container (test)              | `docker compose run --rm api npm test`              |
| Ek service restart                    | `docker compose restart api`                        |
| Ek service rebuild                    | `docker compose up -d --build api`                  |
| Fresh container (recreate)            | `docker compose up -d --force-recreate api`         |
| Stop (data safe)                      | `docker compose stop`                               |
| Band + remove (volumes safe)          | `docker compose down`                               |
| ⚠️ Band + DB data delete              | `docker compose down -v`                            |
| CPU / RAM dekho                       | `docker stats`                                      |
| Image build                           | `docker build -t my-node-app .`                     |
| Image run                             | `docker run -d --name app -p 8080:8080 my-node-app` |
| Database shell                        | `docker compose exec db psql -U admin -d appdb`     |
| Redis shell                           | `docker compose exec redis redis-cli`               |
| File bahar nikalo                     | `docker cp app:/app/logs/error.log .`               |
| Port kaun use kar raha                | `docker ps --format "table {{.Names}}\t{{.Ports}}"` |
| Disk usage                            | `docker system df`                                  |
| Safai (safe)                          | `docker system prune`                               |

### 0.3 🔑 Kya badla → Kya karna hai (Kab rebuild chahiye)

| Kya badla                                                | Kya karna hai                                                     | Rebuild?  |
| -------------------------------------------------------- | ----------------------------------------------------------------- | --------- |
| Source code (`.js`, `.ts`) + **bind mount / watch sync** | Kuch nahi — nodemon / watch khud update karega                    | ❌        |
| Source code (**bind mount nahi**, image mein COPY hai)   | `docker compose up -d --build api`                                | ✅        |
| `package.json` / naya npm package                        | `docker compose up -d --build api` (watch mein `action: rebuild`) | ✅        |
| `Dockerfile`                                             | `docker compose build --no-cache api && docker compose up -d api` | ✅        |
| `.env` file                                              | `docker compose up -d` (Compose container ko recreate karega)     | ❌        |
| `docker-compose.yml` (ports, env, volumes)               | `docker compose up -d`                                            | ❌        |
| Base image ka naya version (security patch)              | `docker compose build --pull && docker compose up -d`             | ✅        |
| Remote image ka naya tag (postgres, redis)               | `docker compose pull && docker compose up -d`                     | ❌ (pull) |
| Database schema / migrations                             | `docker compose exec api npm run migrate`                         | ❌        |
| Nginx config (bind mounted)                              | `docker compose exec nginx nginx -s reload`                       | ❌        |

**Shortcut yaad rakhne ke liye:**

```
Code badla (bind mount / watch)   → kuch nahi
Code badla (COPY in image)        → docker compose up -d --build
package.json / Dockerfile badla   → docker compose up -d --build
.env / compose file badla         → docker compose up -d
Naya base image chahiye           → docker compose build --pull && docker compose up -d
```

### 0.4 Dev mein kaam karne ka tareeka

```
# Option A — Compose Watch (recommended)
docker compose watch                 # code save → container mein sync, package.json → rebuild

# Option B — bind mount + nodemon (compose.yml mein volumes: - ./:/app)
docker compose up -d
docker compose logs -f api

# Debugging (Node inspector)
# compose mein: command: node --inspect=0.0.0.0:9229 server.js   +  ports: "9229:9229"
# Chrome → chrome://inspect → Configure → localhost:9229
```

### 0.5 Debugging — roz ka tareeka

| Problem                                  | Kya karo                                                       |
| ---------------------------------------- | -------------------------------------------------------------- |
| Container start hote hi band             | `docker ps -a` (exit code) → `docker logs <name>`              |
| Andar jaake dekhna                       | `docker exec -it <name> sh`                                    |
| App start hi nahi hoti, shell chahiye    | `docker run -it --rm --entrypoint sh my-node-app`              |
| Env vars sahi hain?                      | `docker exec <name> env`                                       |
| Port open hai?                           | `docker port <name>` · `curl localhost:8080`                   |
| Container IP / config                    | `docker inspect <name>`                                        |
| Kya ho raha hai live                     | `docker events`                                                |
| Service dusri service tak pahunchti hai? | `docker compose exec api ping db` / `wget -qO- http://db:5432` |
| Healthy hai ya nahi                      | `docker inspect --format '{{json .State.Health}}' <name>`      |
| Out of memory (exit 137)?                | `docker stats` · `--memory` badhao                             |

### 0.6 Shaam ka end (End-of-day routine)

```
docker compose stop                   # containers band (data safe, next din fast start)
# ya
docker compose down                   # containers + network hatao (volumes safe)

git add . && git commit -m "feat: add orders API" && git push

# Docker Desktop band karna ho to (RAM free)
```

### 0.7 Weekly / monthly maintenance

```
# Weekly
docker system df                      # kitni jagah le raha hai
docker container prune -f             # stopped containers
docker image prune -f                 # dangling images
docker builder prune -f               # build cache

# Monthly
docker image prune -a                 # unused images (⚠️ dobara pull/build karne padenge)
docker compose build --pull           # latest base images (security patches)
docker scout cves my-node-app         # vulnerabilities
docker volume ls                      # kaun se volumes bache hain → unused hatao
# Docker Desktop update karo
```

### 0.8 Emergency fixes — jab kuch na chale

Upar se neeche try karo:

```
# 1️⃣ Logs padho
docker compose logs --tail 200 api

# 2️⃣ Restart
docker compose restart api

# 3️⃣ Recreate
docker compose up -d --force-recreate api

# 4️⃣ Clean rebuild
docker compose build --no-cache api && docker compose up -d api

# 5️⃣ Sab band karke fresh
docker compose down --remove-orphans
docker compose up -d --build

# 6️⃣ Port busy?
docker ps --format "table {{.Names}}\t{{.Ports}}"
lsof -i :8080                         # Mac/Linux
netstat -ano | findstr :8080          # Windows

# 7️⃣ Disk full?
docker system df
docker system prune -a

# 8️⃣ Docker daemon hi atka hai
# Docker Desktop → Restart   |   Linux: sudo systemctl restart docker

# 9️⃣ Nuclear 🔥 (⚠️ volumes ka DATA bhi jayega)
docker compose down -v --rmi all --remove-orphans
docker system prune -a --volumes
```

---

## 1\. How To Use This Guide

| Symbol         | Meaning                                            |
| -------------- | -------------------------------------------------- |
| 🟢             | Beginner — start here                              |
| 🟡             | Intermediate                                       |
| 🔴             | Advanced                                           |
| ⚠️             | Dangerous / data loss possible                     |
| 🪟             | Windows specific                                   |
| 🍎             | macOS specific                                     |
| 🐧             | Linux specific                                     |
| `my-node-app`  | Replace with **your** image name                   |
| `my-container` | Replace with **your** container name               |
| `yourusername` | Replace with **your** Docker Hub / GitHub username |

> 💡 On Windows, run commands in **PowerShell** or a **WSL 2** terminal. Line continuation is `\` in bash and `` ` `` in PowerShell.

---

## 2\. Docker Lifecycle Overview

```
┌─────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ DEVELOPMENT │ ─▶ │   TESTING   │ ─▶ │  PRODUCTION  │ ─▶ │   UPDATES   │
└─────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
 Dockerfile,        compose run        multi-stage build,   rebuild with
 compose up,        tests, CI build,   push to registry,    new base image,
 watch / bind       scan images,       deploy on server,    rolling update,
 mounts, exec       testcontainers     reverse proxy+HTTPS  rollback by tag
```

**Image flow:**

```
Dockerfile ──docker build──▶ Image ──docker push──▶ Registry ──docker pull──▶ Server
                               │                                               │
                               └──docker run──▶ Container ◀──docker run────────┘
```

---

## 3\. What is Docker?

Docker packages an application with everything it needs (runtime, libraries, config) into a portable unit that runs the same everywhere — your laptop, a teammate's machine, CI, or a cloud server. **"It works on my machine" → "It works in every machine."**

| Term               | Meaning                                                       | Analogy                   |
| ------------------ | ------------------------------------------------------------- | ------------------------- |
| **Image**          | Read-only template: app + dependencies + OS libs              | A class / a recipe        |
| **Container**      | A running instance of an image                                | An object / a cooked dish |
| **Dockerfile**     | Text file with instructions to build an image                 | The recipe card           |
| **Layer**          | Each Dockerfile instruction creates a cached filesystem layer | Pages in the recipe       |
| **Registry**       | Storage for images (Docker Hub, GHCR, ECR)                    | GitHub, but for images    |
| **Repository**     | Collection of tags of one image (`node`)                      | A repo                    |
| **Tag**            | Version label (`node:24-alpine`)                              | A git tag                 |
| **Volume**         | Persistent storage outside the container                      | An external hard drive    |
| **Network**        | Virtual network so containers can talk                        | A private LAN             |
| **Compose**        | YAML file to run many containers together                     | An orchestra conductor    |
| **Build context**  | Folder sent to the builder during `docker build`              | Ingredients on the table  |
| **Docker Engine**  | Daemon (`dockerd`) that builds and runs containers            | The kitchen               |
| **Docker CLI**     | `docker` command that talks to the engine                     | The waiter                |
| **Docker Desktop** | GUI app bundling Engine + CLI + Compose (Win/Mac)             | The restaurant            |

### Architecture

```
  docker CLI  ──REST API──▶  dockerd (Docker Engine)  ──▶  containerd  ──▶  runc  ──▶  container
                                   │
                                   ├── images (layers)
                                   ├── volumes
                                   ├── networks
                                   └── BuildKit (builder)
```

### Containers vs Virtual Machines

|            | Containers                          | Virtual Machines               |
| ---------- | ----------------------------------- | ------------------------------ |
| Kernel     | Shares host kernel                  | Own full OS + kernel           |
| Start time | Seconds (or less)                   | Minutes                        |
| Size       | MBs                                 | GBs                            |
| Memory     | Low                                 | High                           |
| Isolation  | Process-level (namespaces, cgroups) | Hardware-level (hypervisor)    |
| Best for   | Microservices, CI, dev environments | Different OS, strong isolation |

---

## 4\. Installation

### 4.1 Windows 🪟

1. Enable virtualization in BIOS.
2. Install WSL 2:

```
wsl --install
wsl --set-default-version 2
wsl --list --verbose
wsl --update
```

3. Install **Docker Desktop** → Settings → General → ✅ _Use the WSL 2 based engine_.
4. Settings → Resources → WSL Integration → enable your Linux distro (e.g., Ubuntu).

```
winget install Docker.DockerDesktop        # or download from docker.com
```

### 4.2 macOS 🍎

```
brew install --cask docker                 # Docker Desktop
open -a Docker
# Apple Silicon: images are arm64 by default; use --platform linux/amd64 if needed
```

Alternatives: **OrbStack** (`brew install orbstack`), **Colima** (`brew install colima docker docker-compose && colima start`).

### 4.3 Linux (Ubuntu / Debian) 🐧

**Quick script (dev machines):**

```
curl -fsSL https://get.docker.com | sh
```

**Official apt repository (recommended for servers):**

```
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Post-install:**

```
sudo usermod -aG docker $USER      # use docker without sudo
newgrp docker                      # or log out & log back in
sudo systemctl enable docker       # start on boot
sudo systemctl enable containerd
sudo systemctl status docker
sudo systemctl restart docker
```

**Fedora / RHEL / CentOS:**

```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

**Rootless mode (extra security) 🔴:**

```
dockerd-rootless-setuptool.sh install
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
```

**Uninstall:**

```
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo rm -rf /var/lib/docker /var/lib/containerd     # ⚠️ deletes all images/containers/volumes
```

> ⚠️ `docker-compose` (with a hyphen, v1) is **deprecated**. Use `docker compose` (v2 plugin).

---

## 5\. Verify Your Installation

```
docker --version
docker version              # client + server versions
docker compose version
docker buildx version
docker info                 # storage driver, cgroups, number of containers/images
docker run hello-world      # pulls & runs a test image
docker run --rm -it alpine sh   # try a tiny Linux shell (type exit to leave)
```

---

## 6\. Project Setup \(Sample App\)

```
my-node-app/
├── Dockerfile
├── .dockerignore
├── compose.yaml            # (docker-compose.yml also works)
├── .env
├── package.json
├── package-lock.json
└── server.js
```

**package.json**

```
{
  "name": "my-node-app",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

**server.js**

```
const express = require("express");
const app = express();
const PORT = process.env.PORT || 8080;

app.get("/", (req, res) => res.send("Hello from Docker! 🐳"));
app.get("/health", (req, res) => res.json({ status: "ok", uptime: process.uptime() }));

// Listen on 0.0.0.0 so the app is reachable from outside the container
const server = app.listen(PORT, "0.0.0.0", () => console.log(`Server running on port ${PORT}`));

// Graceful shutdown on `docker stop` (SIGTERM)
process.on("SIGTERM", () => {
  console.log("SIGTERM received, closing server...");
  server.close(() => process.exit(0));
});
```

```
npm install            # creates package-lock.json (needed for npm ci)
node server.js         # test locally first
```

---

## 7\. docker init — Auto\-generate Docker Files

```
cd my-node-app
docker init
# Asks: platform (Node, Python, Go, Java, Rust, ASP.NET, PHP...), version, package manager, start command, port
# Generates: Dockerfile, compose.yaml, .dockerignore, README.Docker.md
docker compose up --build
```

> 💡 Great starting point — then customize using the sections below.

---

## 8\. Dockerfile — Complete Explanation

### 8.1 Production-ready Node.js Dockerfile 🟢

```
# syntax=docker/dockerfile:1

# Base image — pin a version; alpine = small Linux
FROM node:24-alpine

# Metadata
LABEL org.opencontainers.image.title="my-node-app" \
      org.opencontainers.image.source="https://github.com/yourusername/my-node-app"

# Working directory inside the container
WORKDIR /app

# Copy dependency files first to use Docker's layer cache
COPY package*.json ./

# Install exact production dependencies from the lock file
RUN npm ci --omit=dev && npm cache clean --force

# Copy the rest of the source code (owned by non-root user)
COPY --chown=node:node . .

# Default environment variables (override with -e at runtime)
ENV NODE_ENV=production \
    PORT=8080

# Documents the port the app uses (publishing is done with -p)
EXPOSE 8080

# Container health test
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:8080/health || exit 1

# Run as non-root user (provided by the official Node image)
USER node

# Default start command (exec form handles signals correctly)
CMD ["node", "server.js"]
```

### 8.2 Why copy `package*.json` before the source code?

Each instruction creates a **cached layer**. If only `server.js` changes, Docker reuses the cached `npm ci` layer → rebuilds take seconds instead of minutes.

```
FROM node:24-alpine         ✅ cached
WORKDIR /app                ✅ cached
COPY package*.json ./       ✅ cached (package.json unchanged)
RUN npm ci                  ✅ cached  ← the slow step is skipped!
COPY . .                    🔄 rebuilt (server.js changed)
CMD [...]                   🔄 rebuilt
```

> **Rule:** put things that change **rarely** at the top, things that change **often** at the bottom.

### 8.3 All Dockerfile Instructions

| Instruction   | Purpose                                                          | Example                                |
| ------------- | ---------------------------------------------------------------- | -------------------------------------- |
| `FROM`        | Base image (start of a stage)                                    | `FROM node:24-alpine AS builder`       |
| `WORKDIR`     | Set working directory (creates it)                               | `WORKDIR /app`                         |
| `COPY`        | Copy files from build context / other stage                      | `COPY --from=builder /app/dist ./dist` |
| `ADD`         | Like COPY + extracts local archives / fetches URLs (prefer COPY) | `ADD app.tar.gz /app`                  |
| `RUN`         | Execute command at **build** time                                | `RUN npm ci`                           |
| `CMD`         | Default command at **run** time (overridable)                    | `CMD ["node","server.js"]`             |
| `ENTRYPOINT`  | Fixed executable; CMD becomes its args                           | `ENTRYPOINT ["node"]`                  |
| `ENV`         | Environment variable (build + run)                               | `ENV PORT=8080`                        |
| `ARG`         | Build-time-only variable                                         | `ARG NODE_VERSION=24`                  |
| `EXPOSE`      | Document a port                                                  | `EXPOSE 8080`                          |
| `USER`        | Switch user                                                      | `USER node`                            |
| `VOLUME`      | Declare a mount point                                            | `VOLUME ["/data"]`                     |
| `LABEL`       | Metadata                                                         | `LABEL maintainer="you@mail.com"`      |
| `HEALTHCHECK` | Container health test                                            | see §28                                |
| `SHELL`       | Change default shell for RUN                                     | `SHELL ["/bin/bash","-c"]`             |
| `STOPSIGNAL`  | Signal sent on `docker stop`                                     | `STOPSIGNAL SIGTERM`                   |
| `ONBUILD`     | Trigger instruction for child images                             | `ONBUILD COPY . /app`                  |

### 8.4 CMD vs ENTRYPOINT vs RUN

|              | When it runs                          | Overridable?                  | Typical use                          |
| ------------ | ------------------------------------- | ----------------------------- | ------------------------------------ |
| `RUN`        | While **building** the image          | —                             | Install packages, compile            |
| `CMD`        | When the **container starts**         | Yes: `docker run image <cmd>` | Default app command                  |
| `ENTRYPOINT` | When the container starts, **always** | Only with `--entrypoint`      | Make image behave like an executable |

```
ENTRYPOINT ["node"]
CMD ["server.js"]
# docker run my-node-app            → node server.js
# docker run my-node-app worker.js  → node worker.js
```

### 8.5 Shell form vs Exec form

```
CMD node server.js            # ❌ shell form → runs under /bin/sh, SIGTERM not forwarded to node
CMD ["node", "server.js"]     # ✅ exec form  → node is PID 1, receives signals
```

> If your app spawns child processes or doesn't handle signals, add an init: `docker run --init ...` or `RUN apk add --no-cache tini` + `ENTRYPOINT ["/sbin/tini","--"]`.

### 8.6 ARG vs ENV

```
ARG NODE_VERSION=24              # available only during build (before FROM → only for FROM)
FROM node:${NODE_VERSION}-alpine

ARG APP_VERSION=dev              # redeclare after FROM to use in this stage
ENV APP_VERSION=${APP_VERSION}   # persist into the running container
```

```
docker build --build-arg NODE_VERSION=22 --build-arg APP_VERSION=1.4.0 -t my-node-app .
```

> 🔒 Never pass secrets via `ARG` — they're visible in `docker history`. Use build secrets (§33).

### 8.7 COPY vs ADD

- Use **COPY** for local files (predictable).
- Use **ADD** only when you need auto-extraction of a local `.tar.gz` or a remote URL with checksum (`ADD --checksum=sha256:... https://...`).

### 8.8 Heredocs (multi-line RUN) 🔴

```
# syntax=docker/dockerfile:1
RUN <<EOF
apk add --no-cache curl
npm ci --omit=dev
npm cache clean --force
EOF
```

### 8.9 Base image choices

| Image                                 | Size   | Notes                                                             |
| ------------------------------------- | ------ | ----------------------------------------------------------------- |
| `node:24`                             | Large  | Full Debian, all tools — good for building                        |
| `node:24-slim`                        | Medium | Debian minimal — best compatibility for native modules            |
| `node:24-alpine`                      | Small  | musl libc — smallest; some native modules may need extra packages |
| `gcr.io/distroless/nodejs24-debian12` | Small  | No shell / package manager — most secure, harder to debug         |
| `scratch`                             | 0 MB   | Empty — for static binaries (Go, Rust)                            |

> 💡 Pin versions (`node:24.11-alpine`) or even digests (`node:24-alpine@sha256:...`) for reproducible builds. Avoid `latest` in production.

---

## 9\. \.dockerignore

Keeps the build context small, builds fast, and prevents secrets/local junk from entering the image.

```
# dependencies & builds
node_modules
dist
build
coverage
.next
.expo

# logs
npm-debug.log*
yarn-error.log*
*.log

# VCS & editor
.git
.gitignore
.vscode
.idea
.DS_Store

# env & secrets
.env
.env.*
!.env.example
*.pem
*.key

# docker files themselves
Dockerfile*
compose*.yaml
docker-compose*.yml
.dockerignore

# docs & tests (if not needed in image)
README.md
docs
```

```
# See what gets sent as context (size shown at the start of the build)
docker build --progress=plain -t my-node-app . 2>&1 | grep "transferring context"
```

---

## 10\. Build the Image

```
docker build -t my-node-app .
```

| Part             | Meaning                                                          |
| ---------------- | ---------------------------------------------------------------- |
| `docker build`   | Build an image from a Dockerfile                                 |
| `-t my-node-app` | Image name (`name:tag`; default tag is `latest`)                 |
| `.`              | **Build context** — the folder containing the Dockerfile & files |

> ⚠️ The last argument is a **folder**, not the Dockerfile. Different name/location → use `-f`:

```
docker build -t my-node-app -f docker/Dockerfile.prod .
docker build -t my-node-app -f path/to/Dockerfile path/to/project
```

### All useful build options

```
docker build -t my-node-app:1.0 .                          # version tag
docker build -t my-node-app:1.0 -t my-node-app:latest .    # multiple tags
docker build --no-cache -t my-node-app .                   # ignore cache, rebuild everything
docker build --pull -t my-node-app .                       # always pull newest base image
docker build --build-arg VERSION=2.0 -t my-node-app .      # pass ARG
docker build --progress=plain -t my-node-app .             # detailed output (see RUN logs)
docker build --target builder -t my-node-app:build .       # build up to a specific stage
docker build --platform linux/amd64 -t my-node-app .       # build for another CPU (e.g., Mac M-series → server)
docker build --secret id=npmrc,src=$HOME/.npmrc -t my-node-app .   # build secret
docker build --label version=1.0 -t my-node-app .          # add label
docker build -t my-node-app - < Dockerfile                 # build with no context (stdin)
docker build -t my-node-app https://github.com/user/repo.git#main   # build from git
docker build --network host -t my-node-app .               # host network during build
docker build -q -t my-node-app .                           # quiet: print only image ID
docker build --check .                                     # lint Dockerfile (build checks), no build
docker buildx build --load -t my-node-app .                # buildx (same engine, more features)
```

### Verify

```
docker images                         # or: docker image ls
docker images my-node-app
docker history my-node-app            # layers and their sizes
docker image inspect my-node-app      # full JSON metadata
```

---

## 11\. Run the Container

```
# Interactive — see output in terminal (Ctrl+C to stop)
docker run -it -p 8080:8080 my-node-app

# With a name
docker run --name my-container my-node-app:latest

# ✅ Recommended: background + name + port + auto-restart
docker run -d --name my-container -p 8080:8080 --restart unless-stopped my-node-app:latest
```

Open [http://localhost:8080](http://localhost:8080/) or test:

```
curl http://localhost:8080
curl http://localhost:8080/health
```

### `docker run` flags (complete)

| Flag                                            | Meaning                                             |
| ----------------------------------------------- | --------------------------------------------------- | -------- | ---------------------- |
| `-d`                                            | Detached (background)                               |
| `-it`                                           | Interactive + terminal (for shells)                 |
| `--name my-container`                           | Container name                                      |
| `--rm`                                          | Auto-remove when stopped                            |
| `-p HOST:CONTAINER`                             | Publish a port, e.g. `-p 3000:8080`                 |
| `-p 127.0.0.1:8080:8080`                        | Publish only on localhost (not on LAN)              |
| `-P`                                            | Publish all EXPOSEd ports to random host ports      |
| `-e KEY=value`                                  | Environment variable                                |
| `--env-file .env`                               | Load env vars from a file                           |
| `-v source:/path`                               | Mount volume or folder                              |
| `--mount type=volume,src=data,dst=/data`        | Explicit mount syntax                               |
| `--tmpfs /tmp`                                  | In-memory filesystem                                |
| `--network mynet`                               | Join a network                                      |
| `--network-alias api`                           | Extra DNS name on network                           |
| `--add-host host.docker.internal:host-gateway`  | Add host entry                                      |
| `--restart policy`                              | `no`, `on-failure[:N]`, `always`, `unless-stopped`  |
| `--memory 512m` / `--cpus 1.5`                  | Resource limits                                     |
| `--pids-limit 200`                              | Max processes                                       |
| `--entrypoint sh`                               | Override ENTRYPOINT                                 |
| `-w /app`                                       | Working directory                                   |
| `-u 1000:1000`                                  | Run as user:group                                   |
| `--init`                                        | Tiny init process (signal handling, zombie reaping) |
| `--read-only`                                   | Read-only root filesystem                           |
| `--cap-drop ALL` / `--cap-add NET_BIND_SERVICE` | Linux capabilities                                  |
| `--security-opt no-new-privileges`              | Block privilege escalation                          |
| `--platform linux/amd64`                        | Run a specific architecture                         |
| `--label key=value`                             | Metadata                                            |
| `--log-driver` / `--log-opt max-size=10m`       | Logging config                                      |
| `--health-cmd "curl -f http://localhost/        |                                                     | exit 1"` | Healthcheck at runtime |
| `--gpus all`                                    | GPU access (NVIDIA toolkit needed)                  |
| `--hostname myhost`                             | Container hostname                                  |
| `--dns 8.8.8.8`                                 | Custom DNS                                          |
| `--privileged`                                  | ⚠️ Full host access — avoid                         |

### One-off commands in a new container

```
docker run --rm my-node-app node -v
docker run --rm -it my-node-app sh
docker run --rm -v "$(pwd)":/app -w /app node:24-alpine npm install     # use Node without installing it
docker run --rm -it python:3.13-slim python                              # quick Python REPL
docker run --rm curlimages/curl -s https://api.github.com                # curl without installing
docker run --rm -it --network host nicolaka/netshoot                     # network debugging toolbox
```

---

## 12\. Go Inside the Container\, Logs & Files

```
# Find the container ID or name
docker ps

# Open a shell inside the running container
docker exec -it <container_id_or_name> sh       # Alpine images
docker exec -it <container_id_or_name> bash     # Debian/Ubuntu images
docker exec -it -u root my-container sh         # as root
docker exec -it -w /app/src my-container sh     # in a specific folder
docker exec -e DEBUG=1 my-container node script.js

# Leave the shell (container keeps running)
exit
```

### Run a single command

```
docker exec my-container ls -la /app
docker exec my-container env
docker exec my-container cat /etc/os-release
docker exec my-container node -e "console.log(process.versions)"
```

### Logs

```
docker logs my-container                 # all logs
docker logs -f my-container              # follow live
docker logs --tail 100 my-container      # last 100 lines
docker logs --since 10m my-container     # last 10 minutes
docker logs --since 2026-12-01T10:00:00 --until 2026-12-01T11:00:00 my-container
docker logs -t my-container              # with timestamps
docker logs my-container 2>&1 | grep -i error
```

### Copy files in/out

```
docker cp my-container:/app/server.js ./server.js
docker cp ./config.json my-container:/app/config.json
docker cp my-container:/app/logs ./logs              # whole folder
```

### Attach / debug

```
docker attach my-container          # attach to main process (detach: Ctrl+P, Ctrl+Q)
docker top my-container             # processes inside
docker diff my-container            # files changed since start (A=added, C=changed, D=deleted)
docker debug my-container           # Docker Desktop: debug shell even for slim/distroless images
```

---

## 13\. Managing Containers

```
docker ps                       # running
docker ps -a                    # all (incl. stopped)
docker ps -q                    # only IDs
docker ps -s                    # with size
docker ps --filter "status=exited"
docker ps --filter "name=api"
docker ps --filter "label=env=prod"
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

docker create --name c1 my-node-app    # create without starting
docker start my-container       # start
docker start -a my-container    # start + attach output
docker stop my-container        # graceful (SIGTERM, then SIGKILL after 10s)
docker stop -t 30 my-container  # wait 30s before kill
docker restart my-container
docker kill my-container        # force stop (SIGKILL)
docker kill -s HUP my-container # send a specific signal
docker pause my-container       # freeze processes
docker unpause my-container
docker wait my-container        # block until it stops, print exit code
docker rm my-container          # remove stopped container
docker rm -f my-container       # stop + remove
docker rm -v my-container       # also remove anonymous volumes
docker rename old new
docker update --restart unless-stopped my-container
docker update --memory 1g --cpus 2 my-container

docker inspect my-container                                     # full JSON details
docker inspect -f '{{.State.Status}}' my-container
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-container
docker inspect -f '{{.State.ExitCode}}' my-container
docker stats                    # live CPU / RAM / network / IO
docker stats --no-stream        # one snapshot
docker top my-container         # processes
docker port my-container        # port mappings
docker diff my-container        # changed files
docker logs my-container

docker export my-container -o fs.tar          # export container filesystem
docker commit my-container my-node-app:debug  # ⚠️ snapshot container → image (debug only; use Dockerfile normally)
```

**Bulk operations:**

```
docker stop $(docker ps -q)               # stop all running
docker rm $(docker ps -aq -f status=exited)
docker rm -f $(docker ps -aq)             # ⚠️ remove ALL containers
```

**Lifecycle:**

```
created ──start──▶ running ──pause──▶ paused
   ▲                  │  ▲               │
   │                  │  └───unpause─────┘
 create             stop/kill
   │                  ▼
 image            exited ──start──▶ running
                      │
                     rm
                      ▼
                   removed
```

---

## 14\. Managing Images

```
docker images                                     # list (docker image ls)
docker images -a                                  # include intermediate
docker images --filter "dangling=true"            # <none>:<none> images
docker images --format "{{.Repository}}:{{.Tag}}  {{.Size}}"
docker pull node:24-alpine                        # download
docker pull --platform linux/arm64 node:24-alpine
docker pull -a myrepo                             # all tags
docker search nginx                               # search Docker Hub
docker tag my-node-app yourusername/my-node-app:1.0   # add tag (same image ID)
docker push yourusername/my-node-app:1.0
docker rmi my-node-app                            # remove (docker image rm)
docker rmi -f <image_id>                          # force
docker image prune                                # remove dangling
docker image prune -a                             # remove all unused
docker image prune -a --filter "until=168h"       # unused & older than 7 days
docker save -o my-node-app.tar my-node-app        # export image to file (with layers)
docker save my-node-app | gzip > my-node-app.tar.gz
docker load -i my-node-app.tar                    # import from file
docker import fs.tar my-node-app:imported         # create image from container export
docker image inspect my-node-app
docker image inspect -f '{{.Architecture}}' my-node-app
docker history my-node-app
docker history --no-trunc my-node-app
docker manifest inspect node:24-alpine            # which platforms a tag supports
docker buildx imagetools inspect node:24-alpine   # same, more detail
```

> 💡 Move an image to a server **without a registry**: `docker save my-node-app | ssh user@server docker load`

---

## 15\. Environment Variables & Configuration

```
docker run -e PORT=3000 -p 3000:3000 my-node-app
docker run -e NODE_ENV -p 8080:8080 my-node-app      # pass value from your shell
docker run --env-file .env my-node-app
docker run --env-file .env --env-file .env.local my-node-app   # later files override
```

**.env**

```
PORT=8080
DB_HOST=db
DB_USER=admin
DB_PASS=secret
```

**Precedence (highest → lowest) in Compose:**

1. `docker compose run -e KEY=val`
2. `environment:` in compose file (with `${VAR}` substitution from shell / `.env`)
3. `env_file:` in compose file
4. `ENV` in Dockerfile

**Variable substitution in compose:**

```
services:
  api:
    image: my-node-app:${TAG:-latest}        # default "latest" if TAG not set
    environment:
      DB_PASS: ${DB_PASS:?DB_PASS is required}   # error if missing
```

```
TAG=1.2.0 docker compose up -d
docker compose --env-file .env.prod up -d
docker compose config                       # see final values after substitution
```

> 🔒 Never put secrets in the Dockerfile (`ENV PASSWORD=...`) or copy `.env` into the image. Pass them at runtime, use Compose secrets, or your platform's secret manager (§32).

---

## 16\. Volumes\, Bind Mounts & tmpfs

Data written inside a container is **lost** when the container is removed. Use storage outside it.

| Type             | Managed by        | Best for                               | Syntax                 |
| ---------------- | ----------------- | -------------------------------------- | ---------------------- |
| Named volume     | Docker            | Databases, persistent data             | `-v mydata:/data`      |
| Bind mount       | You (host folder) | Development, live reload, config files | `-v "$(pwd)":/app`     |
| Anonymous volume | Docker            | Temporary, protect a sub-folder        | `-v /app/node_modules` |
| tmpfs            | RAM               | Temporary / sensitive files            | `--tmpfs /tmp`         |

### Named volumes

```
docker volume create mydata
docker run -d --name db -e POSTGRES_PASSWORD=pass \
  -v mydata:/var/lib/postgresql/data postgres:17-alpine
docker volume ls
docker volume ls -f dangling=true
docker volume inspect mydata
docker volume rm mydata
docker volume prune                  # ⚠️ unused volumes (data!)
```

### Bind mount for development

```
# Linux / macOS
docker run -it -p 8080:8080 -v "$(pwd)":/app -v /app/node_modules my-node-app npm run dev

# Windows PowerShell
docker run -it -p 8080:8080 -v "${PWD}:/app" -v /app/node_modules my-node-app npm run dev

# Windows CMD
docker run -it -p 8080:8080 -v "%cd%:/app" -v /app/node_modules my-node-app npm run dev
```

> The extra `-v /app/node_modules` stops your local folder from hiding the container's `node_modules`.

```
-v "$(pwd)/config":/app/config:ro                 # read-only
--mount type=bind,src="$(pwd)",dst=/app,readonly  # explicit syntax
```

### Backup & restore a volume 🟡

```
# Backup
docker run --rm -v mydata:/data -v "$(pwd)":/backup alpine \
  tar czf /backup/mydata-$(date +%F).tar.gz -C /data .

# Restore
docker run --rm -v mydata:/data -v "$(pwd)":/backup alpine \
  sh -c "cd /data && tar xzf /backup/mydata-2026-12-02.tar.gz"

# Copy one volume to another
docker run --rm -v old:/from -v new:/to alpine sh -c "cp -a /from/. /to/"
```

**Database-native backups (preferred for DBs):**

```
docker exec db pg_dump -U admin appdb > backup.sql                    # Postgres
docker exec -i db psql -U admin appdb < backup.sql                    # restore
docker exec db mysqldump -u root -psecret appdb > backup.sql          # MySQL
docker exec db mongodump --archive > backup.archive                   # MongoDB
```

---

## 17\. Networking

Containers on the same **user-defined** network reach each other **by container/service name** (built-in DNS).

```
docker network create mynet

docker run -d --name db  --network mynet -e POSTGRES_PASSWORD=pass postgres:17-alpine
docker run -d --name api --network mynet -p 8080:8080 -e DB_HOST=db my-node-app
# Inside "api", the database host is simply: db

docker network ls
docker network inspect mynet
docker network connect mynet my-container
docker network disconnect mynet my-container
docker network rm mynet
docker network prune
```

| Driver               | Use                                                          |
| -------------------- | ------------------------------------------------------------ |
| `bridge`             | Default, single host (use a **user-defined** bridge for DNS) |
| `host`               | Share host network stack (Linux; no port mapping needed)     |
| `none`               | No networking                                                |
| `overlay`            | Multi-host (Swarm)                                           |
| `macvlan` / `ipvlan` | Container gets its own IP on your LAN                        |

**Ports explained:**

```
-p 3000:8080
    │    └── port the app listens on INSIDE the container
    └─────── port on YOUR machine (localhost:3000)
```

**Reach the host machine from a container:** `host.docker.internal` (on Linux add `--add-host=host.docker.internal:host-gateway`).
**Debug networking:**

```
docker exec api ping db
docker exec api nslookup db
docker exec api wget -qO- http://db:5432 || true
docker run --rm -it --network mynet nicolaka/netshoot     # curl, dig, tcpdump, nmap...
```

---

## 18\. Docker Compose — Complete Guide

Define and run multi-container apps with **one file**. File name: `compose.yaml` (preferred) or `docker-compose.yml`.

> ℹ️ The top-level `version:` key is **obsolete** — don't add it.

### 18.1 Full example (`compose.yaml`)

```
name: myapp                               # project name (optional)

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: runner                      # multi-stage target
      args:
        APP_VERSION: ${APP_VERSION:-dev}
    image: yourusername/my-node-app:${TAG:-latest}
    container_name: my-node-app           # ⚠️ remove if you want to --scale
    ports:
      - "8080:8080"
    environment:
      NODE_ENV: production
      DB_HOST: db
      REDIS_URL: redis://redis:6379
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - backend
    labels:
      com.example.team: "platform"

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    networks:
      - backend

volumes:
  pgdata:
  redisdata:

networks:
  backend:
```

### 18.2 Service options reference

| Key                                       | Purpose                                                                                       |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| `image`                                   | Image to use (or tag to give the built image)                                                 |
| `build`                                   | Build from Dockerfile (`context`, `dockerfile`, `target`, `args`, `secrets`, `cache_from`)    |
| `container_name`                          | Fixed name (prevents scaling)                                                                 |
| `command`                                 | Override CMD                                                                                  |
| `entrypoint`                              | Override ENTRYPOINT                                                                           |
| `ports`                                   | `"HOST:CONTAINER"` publish                                                                    |
| `expose`                                  | Expose to other services only                                                                 |
| `environment` / `env_file`                | Env vars                                                                                      |
| `volumes`                                 | Mounts (named, bind, tmpfs)                                                                   |
| `depends_on`                              | Start order + `condition: service_healthy / service_started / service_completed_successfully` |
| `restart`                                 | `no`, `always`, `on-failure`, `unless-stopped`                                                |
| `healthcheck`                             | Health test                                                                                   |
| `networks`                                | Which networks                                                                                |
| `profiles`                                | Only start with `--profile`                                                                   |
| `deploy.resources`                        | CPU / memory limits                                                                           |
| `deploy.replicas`                         | Number of instances                                                                           |
| `user`                                    | Run as user                                                                                   |
| `working_dir`                             | Working directory                                                                             |
| `stdin_open` / `tty`                      | Like `-i` / `-t`                                                                              |
| `extra_hosts`                             | `"host.docker.internal:host-gateway"`                                                         |
| `secrets` / `configs`                     | Mount secrets/configs as files                                                                |
| `develop.watch`                           | Compose Watch rules (dev)                                                                     |
| `logging`                                 | Log driver & rotation                                                                         |
| `init`                                    | Use an init process                                                                           |
| `read_only` / `cap_drop` / `security_opt` | Hardening                                                                                     |
| `platform`                                | `linux/amd64` etc.                                                                            |
| `extends`                                 | Reuse another service's config                                                                |

### 18.3 All Compose commands

```
# ── Start / stop ─────────────────────────────
docker compose up                       # start (foreground, logs)
docker compose up -d                    # background
docker compose up -d --build            # rebuild images then start
docker compose up -d api                # only one service (+ its depends_on)
docker compose up -d --no-deps api      # only that service, not dependencies
docker compose up -d --force-recreate   # recreate even if unchanged
docker compose up -d --remove-orphans   # remove containers of deleted services
docker compose up -d --wait             # wait until services are healthy
docker compose up --watch               # start + watch mode
docker compose up -d --scale api=3      # 3 instances (no container_name / fixed host port)
docker compose up --abort-on-container-exit   # stop all if one exits (tests)
docker compose up --exit-code-from tests      # return that service's exit code
docker compose create                   # create containers without starting
docker compose start
docker compose stop
docker compose stop api
docker compose restart
docker compose restart api
docker compose pause / unpause
docker compose kill
docker compose down                     # stop + remove containers & network
docker compose down -v                  # ⚠️ also delete named volumes (DATA LOSS)
docker compose down --rmi all           # also remove images
docker compose down --remove-orphans
docker compose rm -f                    # remove stopped service containers

# ── Build / images ──────────────────────────
docker compose build
docker compose build --no-cache
docker compose build --pull
docker compose build api
docker compose pull                     # pull latest images
docker compose push                     # push built images
docker compose images

# ── Inspect / debug ─────────────────────────
docker compose ps
docker compose ps -a
docker compose ls                       # all compose projects on this machine
docker compose logs
docker compose logs -f api
docker compose logs --tail 100 -t api
docker compose top
docker compose stats                    # live resource usage
docker compose events
docker compose port api 8080
docker compose config                   # validate + show final merged config
docker compose config --services
docker compose config --volumes

# ── Exec / run ──────────────────────────────
docker compose exec api sh              # shell into running service
docker compose exec -u root api sh
docker compose exec db psql -U admin -d appdb
docker compose run --rm api npm test    # one-off container
docker compose run --rm --service-ports api   # with ports
docker compose run --rm -e DEBUG=1 api node scripts/seed.js
docker compose cp api:/app/logs ./logs

# ── Files / projects ────────────────────────
docker compose -f compose.yaml -f compose.prod.yaml up -d   # merge files
docker compose -p myproject up -d                           # custom project name
docker compose --env-file .env.prod up -d
docker compose --profile debug up -d
docker compose watch
```

### 18.4 Multiple environments (override files)

```
compose.yaml              # base (shared)
compose.override.yaml     # auto-loaded in dev (bind mounts, debug ports)
compose.prod.yaml         # production overrides
```

**compose.override.yaml (dev, loaded automatically):**

```
services:
  api:
    build:
      target: dev
    command: npm run dev
    volumes:
      - ./:/app
      - /app/node_modules
    ports:
      - "9229:9229"
    environment:
      NODE_ENV: development
```

**compose.prod.yaml:**

```
services:
  api:
    image: ghcr.io/yourusername/my-node-app:${TAG}
    build: !reset null
    restart: always
    environment:
      NODE_ENV: production
```

```
docker compose up -d                                        # dev (base + override)
docker compose -f compose.yaml -f compose.prod.yaml up -d   # prod (override NOT loaded)
```

### 18.5 Profiles (optional services)

```
services:
  pgadmin:
    image: dpage/pgadmin4
    profiles: ["tools"]
    ports: ["5050:80"]
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: admin
```

```
docker compose up -d                    # pgadmin NOT started
docker compose --profile tools up -d    # pgadmin started
COMPOSE_PROFILES=tools docker compose up -d
```

### 18.6 Include & extends

```
include:
  - ./infra/compose.db.yaml             # pull in another compose file

services:
  worker:
    extends:
      file: common.yaml
      service: base-node
    command: node worker.js
```

### 18.7 Secrets in Compose

```
services:
  api:
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

```
const fs = require("fs");
const dbPassword = fs.readFileSync(process.env.DB_PASSWORD_FILE, "utf8").trim();
```

---

## 19\. Development Workflow

### 19.1 Dev Dockerfile stage

```
# syntax=docker/dockerfile:1
FROM node:24-alpine AS base
WORKDIR /app
COPY package*.json ./

FROM base AS dev
RUN npm ci
COPY . .
CMD ["npm", "run", "dev"]

FROM base AS runner
ENV NODE_ENV=production
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

### 19.2 Compose Watch (recommended live-sync) 🟡

```
services:
  api:
    build:
      context: .
      target: dev
    ports:
      - "8080:8080"
    develop:
      watch:
        - action: sync               # copy changed files into container
          path: ./src
          target: /app/src
          ignore:
            - node_modules/
        - action: sync+restart       # sync + restart container
          path: ./config
          target: /app/config
        - action: rebuild            # rebuild image
          path: package.json
```

```
docker compose watch
docker compose up --watch
```

| Action         | Kab use karein                                                |
| -------------- | ------------------------------------------------------------- |
| `sync`         | Source code (with nodemon / `node --watch` / Vite HMR inside) |
| `sync+restart` | Config files that need a restart                              |
| `rebuild`      | `package.json`, `Dockerfile`, lock files                      |

### 19.3 Bind mount + nodemon (classic)

```
services:
  api:
    build: { context: ., target: dev }
    command: npx nodemon --legacy-watch server.js     # --legacy-watch helps on Windows/WSL
    volumes:
      - ./:/app
      - /app/node_modules
    ports:
      - "8080:8080"
```

### 19.4 Debug Node.js inside a container

```
services:
  api:
    command: node --inspect=0.0.0.0:9229 server.js
    ports:
      - "8080:8080"
      - "9229:9229"
```

**VS Code `.vscode/launch.json`:**

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "attach",
      "name": "Docker: Attach to Node",
      "address": "localhost",
      "port": 9229,
      "localRoot": "${workspaceFolder}",
      "remoteRoot": "/app",
      "restart": true
    }
  ]
}
```

### 19.5 VS Code Dev Containers 🟡

Whole dev environment (Node, tools, extensions) inside a container — same for every teammate.
`.devcontainer/devcontainer.json`:

```
{
  "name": "my-node-app",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:24",
  "forwardPorts": [8080],
  "postCreateCommand": "npm install",
  "customizations": {
    "vscode": { "extensions": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode", "ms-azuretools.vscode-docker"] }
  }
}
```

VS Code → Command Palette → **Dev Containers: Reopen in Container**.

---

## 20\. Databases & Common Services \(Ready\-to\-use\)

### 20.1 Quick `docker run` one-liners

```
# PostgreSQL
docker run -d --name postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 -v pgdata:/var/lib/postgresql/data postgres:17-alpine
docker exec -it postgres psql -U postgres

# MySQL
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=appdb -p 3306:3306 -v mysqldata:/var/lib/mysql mysql:8.4
docker exec -it mysql mysql -uroot -psecret

# MariaDB
docker run -d --name mariadb -e MARIADB_ROOT_PASSWORD=secret -p 3306:3306 mariadb:11

# MongoDB
docker run -d --name mongo -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=secret -p 27017:27017 -v mongodata:/data/db mongo:8
docker exec -it mongo mongosh -u admin -p secret

# Redis
docker run -d --name redis -p 6379:6379 redis:7-alpine
docker exec -it redis redis-cli

# RabbitMQ (with management UI on :15672, guest/guest)
docker run -d --name rabbit -p 5672:5672 -p 15672:15672 rabbitmq:4-management

# Nginx (serve current folder)
docker run -d --name web -p 8081:80 -v "$(pwd)":/usr/share/nginx/html:ro nginx:alpine

# MinIO (S3-compatible storage, console on :9001)
docker run -d --name minio -p 9000:9000 -p 9001:9001 -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=secret123 minio/minio server /data --console-address ":9001"

# Mailpit (catch emails in dev, UI on :8025)
docker run -d --name mailpit -p 1025:1025 -p 8025:8025 axllent/mailpit

# Adminer (DB web UI)
docker run -d --name adminer -p 8082:8080 adminer
```

### 20.2 Compose snippets

```
services:
  mongo:
    image: mongo:8
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: secret
    volumes: [mongodata:/data/db]
    ports: ["27017:27017"]

  mongo-express:
    image: mongo-express
    profiles: ["tools"]
    ports: ["8083:8081"]
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://admin:secret@mongo:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on: [mongo]

  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: appdb
    volumes: [mysqldata:/var/lib/mysql]
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-psecret"]
      interval: 5s
      retries: 10

volumes:
  mongodata:
  mysqldata:
```

**Connection strings from your app container (service name = host):**

| DB       | URL                                                         |
| -------- | ----------------------------------------------------------- |
| Postgres | `postgresql://admin:secret@db:5432/appdb`                   |
| MySQL    | `mysql://root:secret@mysql:3306/appdb`                      |
| MongoDB  | `mongodb://admin:secret@mongo:27017/appdb?authSource=admin` |
| Redis    | `redis://redis:6379`                                        |

> 💡 From your **host machine** (e.g., a GUI client) use `localhost:<published-port>` instead of the service name.

---

## 21\. Dockerfiles for Popular Stacks

### 21.1 Node.js + TypeScript

```
# syntax=docker/dockerfile:1
FROM node:24-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM deps AS build
COPY . .
RUN npm run build                       # tsc → dist/

FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build --chown=node:node /app/dist ./dist
USER node
EXPOSE 8080
CMD ["node", "dist/server.js"]
```

### 21.2 Next.js (standalone output)

`next.config.js` → `output: 'standalone'`

```
FROM node:24-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:24-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
COPY --from=build /app/public ./public
COPY --from=build --chown=node:node /app/.next/standalone ./
COPY --from=build --chown=node:node /app/.next/static ./.next/static
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

### 21.3 React (Vite) / static site + Nginx

```
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**nginx.conf (SPA routing + caching):**

```
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }

  location ~* \.(js|css|png|jpg|svg|woff2)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
  }

  gzip on;
  gzip_types text/plain text/css application/javascript application/json image/svg+xml;
}
```

### 21.4 Python (FastAPI)

```
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -m appuser
USER appuser
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 21.5 Python (Django + Gunicorn)

```
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn
COPY . .
RUN python manage.py collectstatic --noinput
EXPOSE 8000
CMD ["gunicorn", "myproject.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]
```

### 21.6 Go (tiny static image)

```
FROM golang:1.25-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

### 21.7 Java (Spring Boot)

```
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
RUN addgroup -S app && adduser -S app -G app
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

### 21.8 PHP (Laravel, php-fpm + nginx in compose)

```
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist

FROM php:8.4-fpm-alpine
RUN docker-php-ext-install pdo_mysql opcache
WORKDIR /var/www/html
COPY --from=vendor /app/vendor ./vendor
COPY . .
RUN chown -R www-data:www-data storage bootstrap/cache
USER www-data
```

### 21.9 .NET

```
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /out .
USER app
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

> 💡 Version tags above are examples — check Docker Hub for the current LTS / stable tags of each image.

---

## 22\. Docker for React Native / Expo Projects

> Mobile apps don't run _inside_ Docker (they run on phones/emulators), but Docker is very useful **around** a React Native project.

| Use case                         | How                                                           |
| -------------------------------- | ------------------------------------------------------------- |
| Backend API for the app          | Node/Express + Postgres + Redis via Compose (sections 18, 20) |
| Expo **web** build deployment    | `npx expo export -p web` → Nginx image                        |
| Android builds in CI             | `reactnativecommunity/react-native-android` image             |
| Local services for the app       | Mailpit, MinIO (uploads), mock APIs                           |
| Same Node version for whole team | Dev Containers (§19.5)                                        |

### 22.1 Phone/emulator → API in Docker

```
Android emulator  → http://10.0.2.2:8080          (10.0.2.2 = host machine)
iOS simulator     → http://localhost:8080
Physical phone    → http://<your-PC-LAN-IP>:8080  (same WiFi; check firewall)
USB (Android)     → adb reverse tcp:8080 tcp:8080 → http://localhost:8080
```

```
ipconfig getifaddr en0       # 🍎 your LAN IP
ipconfig                     # 🪟
hostname -I                  # 🐧
```

`.env` in Expo app: `EXPO_PUBLIC_API_URL=http://192.168.1.20:8080`

### 22.2 Expo web → Nginx

```
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG EXPO_PUBLIC_API_URL
ENV EXPO_PUBLIC_API_URL=$EXPO_PUBLIC_API_URL
RUN npx expo export --platform web

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```
docker build --build-arg EXPO_PUBLIC_API_URL=https://api.nutritrack.app -t nutritrack-web .
docker run -d -p 8081:80 nutritrack-web
```

### 22.3 Android APK build inside Docker (CI) 🔴

```
docker run --rm -v "$(pwd)":/app -w /app reactnativecommunity/react-native-android \
  bash -c "npm ci && cd android && ./gradlew assembleRelease"
# Output: android/app/build/outputs/apk/release/app-release.apk
```

> ⚠️ iOS builds need macOS + Xcode — they can't run in Linux Docker. Use a Mac runner or EAS Build.

---

## 23\. Multi\-Stage Builds

Build with all tools, ship only what's needed → **smaller, faster, safer** images.

```
# syntax=docker/dockerfile:1

# ---------- Stage 1: dependencies ----------
FROM node:24-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# ---------- Stage 2: build ----------
FROM deps AS builder
COPY . .
RUN npm run build && npm test

# ---------- Stage 3: production ----------
FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=builder --chown=node:node /app/dist ./dist
USER node
EXPOSE 8080
CMD ["node", "dist/server.js"]
```

```
docker build -t my-node-app .                         # final stage (runner)
docker build --target builder -t my-node-app:build .  # stop at builder (e.g., run tests)
docker images my-node-app                             # compare sizes
```

**Typical size difference:**

| Image                                     | Approx size |
| ----------------------------------------- | ----------- |
| `node:24` + full source + devDependencies | \~1 GB+     |
| `node:24-alpine` single stage             | \~200 MB    |
| Multi-stage alpine (prod deps only)       | \~150 MB    |
| Go binary on distroless/static            | \~10–20 MB  |

---

## 24\. Testing with Docker

### 24.1 Run tests in a container

```
docker build --target builder -t my-node-app:test .
docker run --rm my-node-app:test npm test

docker compose run --rm api npm test
docker compose run --rm api npm run lint
```

### 24.2 Test stage in Dockerfile

```
FROM deps AS test
COPY . .
RUN npm run lint && npm test
```

```
docker build --target test .          # build fails if tests fail ✅
```

### 24.3 Integration tests with Compose

`compose.test.yaml`:

```
services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_PASSWORD: test
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 2s
      retries: 15
    tmpfs:
      - /var/lib/postgresql/data          # fast, throwaway DB

  tests:
    build:
      context: .
      target: deps
    command: npm run test:integration
    environment:
      DATABASE_URL: postgresql://postgres:test@db:5432/postgres
    volumes:
      - ./:/app
      - /app/node_modules
    depends_on:
      db:
        condition: service_healthy
```

```
docker compose -f compose.test.yaml up --build --abort-on-container-exit --exit-code-from tests
docker compose -f compose.test.yaml down -v
```

### 24.4 Testcontainers (real DB inside your test code) 🔴

```
npm i -D @testcontainers/postgresql
```

```
const { PostgreSqlContainer } = require("@testcontainers/postgresql");

let container;
beforeAll(async () => {
  container = await new PostgreSqlContainer("postgres:17-alpine").start();
  process.env.DATABASE_URL = container.getConnectionUri();
}, 60_000);

afterAll(async () => { await container.stop(); });
```

### 24.5 Lint & scan in testing stage

```
docker build --check .                                         # Dockerfile build checks
docker run --rm -i hadolint/hadolint < Dockerfile              # Dockerfile linter
docker scout cves my-node-app                                  # CVE scan
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image my-node-app
```

---

## 25\. Registries

### 25.1 Docker Hub

```
docker login                                  # or: docker login -u yourusername
docker tag my-node-app yourusername/my-node-app:1.0
docker push yourusername/my-node-app:1.0
docker push yourusername/my-node-app --all-tags
docker pull yourusername/my-node-app:1.0
docker logout
```

### 25.2 GitHub Container Registry (GHCR)

Create a Personal Access Token with `write:packages` (and `read:packages`) scope, then:

```
echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
docker tag my-node-app ghcr.io/your-github-username/my-node-app:1.0
docker push ghcr.io/your-github-username/my-node-app:1.0
```

```
# 🪟 PowerShell
$env:GITHUB_TOKEN | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

### 25.3 AWS ECR

```
aws ecr create-repository --repository-name my-node-app --region ap-south-1
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
docker tag my-node-app <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/my-node-app:1.0
docker push <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/my-node-app:1.0
```

### 25.4 Google Artifact Registry

```
gcloud artifacts repositories create my-repo --repository-format=docker --location=asia-south1
gcloud auth configure-docker asia-south1-docker.pkg.dev
docker tag my-node-app asia-south1-docker.pkg.dev/<PROJECT_ID>/my-repo/my-node-app:1.0
docker push asia-south1-docker.pkg.dev/<PROJECT_ID>/my-repo/my-node-app:1.0
```

### 25.5 Azure Container Registry

```
az acr create -n myregistry -g mygroup --sku Basic
az acr login --name myregistry
docker tag my-node-app myregistry.azurecr.io/my-node-app:1.0
docker push myregistry.azurecr.io/my-node-app:1.0
```

### 25.6 Self-hosted registry

```
docker run -d -p 5000:5000 --name registry --restart always -v registry:/var/lib/registry registry:2
docker tag my-node-app localhost:5000/my-node-app:1.0
docker push localhost:5000/my-node-app:1.0
curl http://localhost:5000/v2/_catalog
```

**Tag format:** `registry/namespace/repository:tag` → `ghcr.io/john/api:2.3.1`

---

## 26\. Image Tagging & Versioning Strategy

| Tag              | Example             | Use                                                |
| ---------------- | ------------------- | -------------------------------------------------- |
| Semantic version | `1.4.2`, `1.4`, `1` | Releases (immutable)                               |
| Git SHA          | `sha-a1b2c3d`       | Exact traceability to a commit                     |
| Branch           | `main`, `develop`   | Latest build of a branch                           |
| Environment      | `staging`, `prod`   | ⚠️ Moving pointer — avoid deploying by these alone |
| `latest`         | `latest`            | Convenience only — never deploy prod by `latest`   |

```
VERSION=1.4.2
SHA=$(git rev-parse --short HEAD)
docker build -t yourusername/my-node-app:$VERSION -t yourusername/my-node-app:sha-$SHA -t yourusername/my-node-app:latest .
docker push yourusername/my-node-app --all-tags
```

> ✅ Deploy by **version or SHA** (or digest `@sha256:...`) so rollbacks are exact.

---

## 27\. Production Deployment

### 27.1 Simple VPS deployment (Ubuntu + Compose)

```
# On your machine: build & push
docker build -t ghcr.io/yourusername/my-node-app:1.0.0 .
docker push ghcr.io/yourusername/my-node-app:1.0.0

# On the server
ssh user@your-server
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
mkdir -p ~/app && cd ~/app
# copy compose.prod.yaml + .env to server (scp / git clone)
echo $GITHUB_TOKEN | docker login ghcr.io -u yourusername --password-stdin
TAG=1.0.0 docker compose -f compose.prod.yaml up -d
docker compose -f compose.prod.yaml ps
```

```
scp compose.prod.yaml .env user@your-server:~/app/     # copy files
```

### 27.2 Production compose with HTTPS (Caddy — automatic Let's Encrypt)

`compose.prod.yaml`:

```
services:
  api:
    image: ghcr.io/yourusername/my-node-app:${TAG:?TAG required}
    restart: always
    env_file: .env
    expose:
      - "8080"                       # not published to the internet directly
    depends_on:
      db:
        condition: service_healthy
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "5" }

  db:
    image: postgres:17-alpine
    restart: always
    env_file: .env.db
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER}"]
      interval: 10s
      retries: 5

  caddy:
    image: caddy:2-alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    depends_on: [api]

volumes:
  pgdata:
  caddy_data:
  caddy_config:
```

`Caddyfile`:

```
api.example.com {
    reverse_proxy api:8080
    encode gzip
}
```

> Point your domain's DNS **A record** to the server IP → Caddy gets an SSL certificate automatically.

### 27.3 Nginx + Certbot alternative

```
server {
  listen 80;
  server_name api.example.com;
  location / {
    proxy_pass http://api:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

```
docker run --rm -v ./certbot/conf:/etc/letsencrypt -v ./certbot/www:/var/www/certbot \
  certbot/certbot certonly --webroot -w /var/www/certbot -d api.example.com --email you@example.com --agree-tos
```

### 27.4 Server firewall

```
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable
```

> ⚠️ Docker-published ports can **bypass UFW** rules. Don't publish DB ports (`5432`, `27017`) on servers; bind admin ports to localhost: `"127.0.0.1:5432:5432"`.

### 27.5 Logging

```
docker logs --tail 200 -f api
docker compose logs --since 1h api
```

`/etc/docker/daemon.json` (global log rotation):

```
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

```
sudo systemctl restart docker      # apply daemon.json (new containers only)
```

Other drivers: `local`, `syslog`, `journald`, `fluentd`, `awslogs`, `gcplogs`.

### 27.6 Monitoring

```
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports: ["127.0.0.1:8085:8080"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
  uptime-kuma:
    image: louislam/uptime-kuma:1
    ports: ["127.0.0.1:3001:3001"]
    volumes: [kuma:/app/data]
volumes:
  kuma:
```

Common stack: **cAdvisor + Prometheus + Grafana**, or **Uptime Kuma** for simple uptime alerts.

### 27.7 Automated DB backup (cron)

```
# crontab -e   → daily 2 AM backup, keep 7 days
0 2 * * * docker exec db pg_dump -U admin appdb | gzip > ~/backups/appdb-$(date +\%F).sql.gz && find ~/backups -mtime +7 -delete
```

### 27.8 Production checklist ✅

- [ ] Multi-stage build, small base image, pinned versions
- [ ] Runs as non-root user
- [ ] No secrets in image (`docker history` clean)
- [ ] Healthcheck + `restart: always`/`unless-stopped`
- [ ] Resource limits (memory/CPU)
- [ ] Log rotation configured
- [ ] Only 80/443 exposed; DB not public
- [ ] HTTPS via reverse proxy
- [ ] Images tagged by version/SHA (not `latest`)
- [ ] Image scanned (Scout / Trivy)
- [ ] Volume / DB backups automated and **restore tested**
- [ ] Monitoring + alerts
- [ ] Graceful shutdown (SIGTERM handled)

---

## 28\. Healthchecks\, Restart Policies & Resource Limits

### Healthcheck (Dockerfile)

```
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:8080/health || exit 1
```

```
docker ps                                                  # shows (healthy) / (unhealthy)
docker inspect --format '{{json .State.Health}}' my-container
docker run --health-cmd "curl -f http://localhost:8080/health || exit 1" --health-interval 30s my-node-app
docker run --no-healthcheck my-node-app
```

> Alpine has `wget`, not `curl` (install with `apk add --no-cache curl` if needed). Distroless has neither — write a tiny healthcheck script in your app language.

### Restart policies

| Policy           | Behavior                                     |
| ---------------- | -------------------------------------------- |
| `no`             | Never restart (default)                      |
| `on-failure[:N]` | Restart on non-zero exit, optionally N times |
| `always`         | Always restart (also after daemon restart)   |
| `unless-stopped` | Always, unless you stopped it manually       |

### Resource limits

```
docker run -d --memory=512m --memory-swap=512m --cpus=1.5 --pids-limit=200 my-node-app
docker update --memory=1g --cpus=2 my-container
docker stats
```

```
deploy:
  resources:
    limits:   { cpus: "1.0", memory: 512M }
    reservations: { cpus: "0.25", memory: 128M }
```

---

## 29\. Updates\, Rollbacks & Maintenance

### 29.1 Deploy a new version (zero/low downtime)

```
# Build & push new version
docker build -t ghcr.io/yourusername/my-node-app:1.1.0 .
docker push ghcr.io/yourusername/my-node-app:1.1.0

# On server
TAG=1.1.0 docker compose -f compose.prod.yaml pull api
TAG=1.1.0 docker compose -f compose.prod.yaml up -d --no-deps api   # only api recreated
docker compose -f compose.prod.yaml ps
docker image prune -f
```

> For true zero-downtime, run 2+ replicas behind a reverse proxy and update one at a time — or use Swarm/Kubernetes rolling updates.

### 29.2 Rollback

```
TAG=1.0.0 docker compose -f compose.prod.yaml up -d --no-deps api   # previous tag
```

> ✅ This only works if you **never overwrite** version tags — keep old images in the registry.

### 29.3 Update base images (security patches)

```
docker compose build --pull --no-cache
docker compose up -d
docker scout recommendations my-node-app        # suggests newer/safer base images
```

**Dependabot for Dockerfiles** (`.github/dependabot.yml`):

```
version: 2
updates:
  - package-ecosystem: "docker"
    directory: "/"
    schedule: { interval: "weekly" }
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule: { interval: "weekly" }
```

### 29.4 Update third-party service images

```
docker compose pull                    # postgres, redis, nginx...
docker compose up -d
```

> ⚠️ **Major DB versions** (e.g., Postgres 16 → 17) need a data migration (`pg_dump` → restore, or `pg_upgrade`). Don't just change the tag.

### 29.5 Database migrations during deploy

```
docker compose -f compose.prod.yaml run --rm api npm run migrate
TAG=1.1.0 docker compose -f compose.prod.yaml up -d --no-deps api
```

### 29.6 Update Docker itself

```
# Linux
sudo apt-get update && sudo apt-get install --only-upgrade docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
docker version
# Windows/Mac: Docker Desktop → Check for updates
```

---

## 30\. Debugging & Troubleshooting

```
docker ps -a                                       # check STATUS / exit code
docker logs my-container                           # read errors
docker logs --tail 50 my-container
docker run -it --rm --entrypoint sh my-node-app    # shell instead of the app
docker inspect my-container
docker inspect -f '{{.State.ExitCode}} {{.State.Error}} {{.State.OOMKilled}}' my-container
docker events                                      # live engine events
docker events --filter container=my-container
docker system df                                   # disk usage
docker system info
docker build --progress=plain --no-cache .         # see full build output
docker debug my-container                          # Docker Desktop debug shell
```

### Exit codes

| Code  | Meaning                                                                    |
| ----- | -------------------------------------------------------------------------- |
| `0`   | Finished normally (your CMD ended — maybe it's not a long-running process) |
| `1`   | Application error                                                          |
| `125` | `docker run` itself failed (bad flag, name conflict)                       |
| `126` | Command not executable (permissions)                                       |
| `127` | Command not found (e.g., `bash` on Alpine → use `sh`)                      |
| `137` | Killed — SIGKILL (out of memory or `docker kill`)                          |
| `139` | Segmentation fault                                                         |
| `143` | Stopped with SIGTERM (`docker stop`)                                       |

### Common problems

| Problem                                   | Fix                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| `port is already allocated`               | Use another host port `-p 3001:8080` or stop the other container                   |
| Browser can't reach app                   | App must listen on `0.0.0.0` (not `127.0.0.1`); check `-p` mapping                 |
| `permission denied ... docker.sock`       | `sudo usermod -aG docker $USER` then re-login                                      |
| `Cannot connect to the Docker daemon`     | Start Docker Desktop / `sudo systemctl start docker`                               |
| `no space left on device`                 | `docker system prune -a` · `docker builder prune`                                  |
| Code changes not showing                  | Rebuild: `docker compose up -d --build` · or use bind mount / watch                |
| `exec format error`                       | Wrong CPU arch (build with `--platform linux/amd64`) or CRLF line endings in `.sh` |
| `/bin/sh^M: bad interpreter`              | Windows CRLF → convert to LF (`dos2unix entrypoint.sh` / VS Code "LF")             |
| `npm ci` fails: no lock file              | Run `npm install` locally to create `package-lock.json` and commit it              |
| Container exits immediately (code 0)      | CMD finished — run a long-running process (server), not a script                   |
| OOMKilled / exit 137                      | Increase `--memory` or fix memory leak; Node: `--max-old-space-size`               |
| Service can't reach DB                    | Use service name (`db`) not `localhost`; same network; wait for healthcheck        |
| `depends_on` but DB not ready             | Use `condition: service_healthy` + DB healthcheck                                  |
| `pull access denied` / `manifest unknown` | Wrong image name/tag or not logged in (`docker login`)                             |
| `toomanyrequests` (Docker Hub rate limit) | `docker login` · use a mirror / GHCR / cache images                                |
| `node_modules` missing with bind mount    | Add anonymous volume `-v /app/node_modules`                                        |
| Files created by container owned by root  | Run with `-u $(id -u):$(id -g)` or `USER` in Dockerfile                            |
| Hot reload not working on Windows         | Keep project inside WSL filesystem (`~/project`) · use `--legacy-watch` / polling  |
| Slow builds                               | Order Dockerfile layers, `.dockerignore`, BuildKit cache mounts                    |
| `network ... not found`                   | `docker compose down --remove-orphans && docker compose up -d`                     |
| DNS fails inside container                | `--dns 8.8.8.8` or fix `/etc/docker/daemon.json` `"dns"`                           |
| Image too big                             | Multi-stage, alpine/slim/distroless, `npm ci --omit=dev`, clean caches             |
| Timezone wrong                            | `-e TZ=Asia/Kolkata` (+ `tzdata` package on alpine)                                |

---

## 31\. Cleanup & Disk Space

```
docker system df                    # what uses space
docker system df -v                 # detailed

docker container prune              # stopped containers
docker image prune                  # dangling images
docker image prune -a               # all unused images
docker volume prune                 # ⚠️ unused volumes (DATA)
docker volume prune -a              # ⚠️ also named unused volumes
docker network prune                # unused networks
docker builder prune                # build cache
docker builder prune -a             # all build cache
docker buildx prune -f
docker system prune                 # containers + networks + dangling images + build cache
docker system prune -a              # + all unused images
docker system prune -a --volumes    # ⚠️ EVERYTHING unused incl. volumes

# Filters
docker image prune -a --filter "until=720h"          # unused older than 30 days
docker container prune --filter "label=env=test"

# Remove all (bash / PowerShell)
docker rm -f $(docker ps -aq)       # ⚠️ all containers
docker rmi -f $(docker images -q)   # ⚠️ all images
```

> 🪟 Docker Desktop on Windows: after pruning, the WSL disk file may not shrink automatically. Docker Desktop → Troubleshoot → **Clean / Purge data**, or compact the VHDX.

---

## 32\. Security Best Practices

- ✅ Use small, official, **pinned** base images (`node:24-alpine`, not `latest`); consider digests
- ✅ Run as a **non-root** user (`USER node`)
- ✅ Keep secrets **out** of images: `.env` in `.dockerignore`, no `ENV`/`ARG` secrets
- ✅ Use **multi-stage** builds — no compilers/dev deps in production
- ✅ Scan images regularly:

```
docker scout quickview my-node-app
docker scout cves my-node-app
docker scout cves --only-severity critical,high my-node-app
docker scout recommendations my-node-app
trivy image my-node-app                      # Aqua Trivy
grype my-node-app                            # Anchore Grype
```

- ✅ Harden at runtime:

```
docker run --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 200 --memory 512m \
  -u 1000:1000 my-node-app
```

- ✅ Build secrets (not saved in any layer):

```
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```
docker build --secret id=npmrc,src=$HOME/.npmrc -t my-node-app .
```

- ✅ SBOM & provenance attestations:

```
docker buildx build --sbom=true --provenance=true -t yourusername/my-node-app:1.0 --push .
docker scout sbom yourusername/my-node-app:1.0
```

- ✅ Sign images (Sigstore cosign):

```
cosign sign yourusername/my-node-app@sha256:<digest>
cosign verify yourusername/my-node-app@sha256:<digest> --certificate-identity-regexp '.*' --certificate-oidc-issuer-regexp '.*'
```

- ✅ Never mount `/var/run/docker.sock` into untrusted containers (= root on host)
- ✅ Avoid `--privileged`; add only needed capabilities
- ✅ Don't publish DB/admin ports publicly; use private networks
- ✅ Consider **rootless Docker** or user namespaces on servers
- ✅ Keep Docker Engine/Desktop updated; rebuild images regularly for patches
- ✅ Use **distroless** or **Docker Hardened Images** for minimal attack surface

---

## 33\. Advanced Topics

### 33.1 BuildKit cache mounts (faster installs)

```
# syntax=docker/dockerfile:1
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
RUN --mount=type=cache,target=/go/pkg/mod go mod download
```

### 33.2 Bind mount during build (no COPY layer)

```
RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

### 33.3 SSH mount (private git repos during build)

```
RUN --mount=type=ssh git clone git@github.com:org/private-lib.git
```

```
docker build --ssh default -t my-node-app .
```

### 33.4 Multi-platform images (amd64 + arm64)

```
docker buildx ls
docker buildx create --use --name multi
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 \
  -t yourusername/my-node-app:1.0 --push .
docker buildx imagetools inspect yourusername/my-node-app:1.0
docker buildx rm multi
```

### 33.5 Remote build cache

```
docker buildx build \
  --cache-from type=registry,ref=yourusername/my-node-app:buildcache \
  --cache-to type=registry,ref=yourusername/my-node-app:buildcache,mode=max \
  -t yourusername/my-node-app:1.0 --push .
```

### 33.6 Buildx Bake (build many images from one file)

`docker-bake.hcl`:

```
group "default" { targets = ["api", "web"] }

target "api" {
  context = "./api"
  tags = ["yourusername/api:latest"]
  platforms = ["linux/amd64", "linux/arm64"]
}

target "web" {
  context = "./web"
  tags = ["yourusername/web:latest"]
}
```

```
docker buildx bake
docker buildx bake api --push
docker buildx bake --print
```

### 33.7 Remote Docker hosts (contexts)

```
docker context ls
docker context create remote --docker "host=ssh://user@server"
docker context use remote          # now every docker command runs on the server!
docker ps
docker context use default
DOCKER_HOST=ssh://user@server docker ps     # one-off
```

### 33.8 Docker Swarm (built-in orchestration)

```
docker swarm init
docker swarm join-token worker
docker node ls
docker stack deploy -c compose.yaml mystack
docker stack ls
docker stack services mystack
docker service ls
docker service ps mystack_api
docker service logs -f mystack_api
docker service scale mystack_api=5
docker service update --image yourusername/my-node-app:1.1 mystack_api   # rolling update
docker service rollback mystack_api
docker secret create db_pass ./db_pass.txt
docker stack rm mystack
docker swarm leave --force
```

### 33.9 Daemon configuration (`/etc/docker/daemon.json`)

```
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "registry-mirrors": ["https://mirror.gcr.io"],
  "dns": ["8.8.8.8", "1.1.1.1"],
  "default-address-pools": [{ "base": "172.30.0.0/16", "size": 24 }],
  "features": { "buildkit": true },
  "live-restore": true
}
```

```
sudo systemctl restart docker
docker info
```

### 33.10 Custom output formatting

```
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker ps --format '{{json .}}'
docker images --format "{{.Repository}}:{{.Tag}}  {{.Size}}"
docker inspect -f '{{json .Config.Env}}' my-container
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' my-container
```

### 33.11 GPU containers

```
# NVIDIA Container Toolkit installed on host
docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu24.04 nvidia-smi
```

---

## 34\. Next Step: Kubernetes Basics

When you need auto-scaling, self-healing and many servers → **Kubernetes**.

| Docker / Compose | Kubernetes            |
| ---------------- | --------------------- |
| Container        | Pod (1+ containers)   |
| `docker run`     | Deployment            |
| `ports:`         | Service               |
| Reverse proxy    | Ingress               |
| `.env`           | ConfigMap / Secret    |
| Volume           | PersistentVolumeClaim |
| `--scale`        | `replicas` / HPA      |

```
# Local cluster
kind create cluster            # or: minikube start  /  Docker Desktop → Enable Kubernetes

kubectl create deployment api --image=yourusername/my-node-app:1.0
kubectl expose deployment api --port=80 --target-port=8080 --type=LoadBalancer
kubectl get pods,svc,deploy
kubectl logs -f deploy/api
kubectl exec -it deploy/api -- sh
kubectl scale deploy/api --replicas=3
kubectl set image deploy/api my-node-app=yourusername/my-node-app:1.1
kubectl rollout status deploy/api
kubectl rollout undo deploy/api
kubectl apply -f k8s/
kubectl delete -f k8s/
kubectl port-forward svc/api 8080:80
```

> Convert compose → Kubernetes YAML: `kompose convert -f compose.yaml`

---

## 35\. CI/CD with GitHub Actions

### 35.1 Build, test, scan & push to GHCR

`.github/workflows/docker.yml`:

```
name: Build, Test & Push Docker Image

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-qemu-action@v3            # multi-arch
      - uses: docker/setup-buildx-action@v3

      - name: Run tests in Docker
        run: docker build --target test .

      - uses: docker/login-action@v3
        if: github.event_name != 'pull_request'
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha

      - uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          sbom: true
          provenance: true

      - name: Scan image
        if: github.event_name != 'pull_request'
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ghcr.io/${{ github.repository }}:${{ steps.meta.outputs.version }}
          severity: CRITICAL,HIGH
          exit-code: '0'
```

### 35.2 Deploy to a VPS over SSH

```
  deploy:
    needs: build
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    steps:
      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd ~/app
            echo ${{ secrets.GHCR_TOKEN }} | docker login ghcr.io -u ${{ github.actor }} --password-stdin
            export TAG=${GITHUB_REF_NAME#v}
            docker compose -f compose.prod.yaml pull
            docker compose -f compose.prod.yaml up -d --remove-orphans
            docker image prune -f
```

### 35.3 Push to Docker Hub instead

```
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      # images: yourusername/my-node-app
```

---

## 36\. Git & GitHub Commands

### First-time setup

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input        # Mac/Linux (keeps LF — important for Docker .sh files!)
git config --global core.autocrlf true         # Windows
git config --list
```

> 💡 Add a `.gitattributes` so shell scripts always have LF endings (prevents `exec format error`):
>
> ```
> *.sh text eol=lf
> Dockerfile text eol=lf
>
> ```

### Push this project to a new GitHub repo

```
git init
git add .
git commit -m "Initial commit: Dockerized Node app"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

### Everyday workflow

```
git status                 # what changed
git add <file>             # stage a file
git add .                  # stage everything
git commit -m "message"    # save a snapshot
git push                   # upload to GitHub
git pull                   # download + merge latest changes
git log --oneline --graph  # history
git diff                   # unstaged changes
git diff --staged          # staged changes
```

### Clone

```
git clone https://github.com/<username>/<repo>.git
git clone git@github.com:<username>/<repo>.git   # SSH
```

### Branches

```
git branch                           # list
git branch -a                        # incl. remote
git branch feature-x                 # create
git switch feature-x                 # switch (older: git checkout feature-x)
git switch -c feature-x              # create + switch
git merge feature-x                  # merge into current branch
git branch -d feature-x              # delete local branch
git push origin feature-x            # push branch
git push origin --delete feature-x   # delete remote branch
git fetch --prune                    # clean deleted remote branches
```

### Remotes

```
git remote -v
git remote add origin <url>
git remote set-url origin <new-url>
git fetch origin
```

### Undo & fix

```
git restore <file>             # discard local changes to a file
git restore --staged <file>    # unstage
git commit --amend             # edit last commit (before pushing)
git reset --soft HEAD~1        # undo last commit, keep changes staged
git reset --hard HEAD~1        # ⚠️ undo last commit and DELETE changes
git revert <commit>            # new commit that undoes a pushed commit (safe)
git reflog                     # find lost commits
```

### Stash

```
git stash          # save work temporarily
git stash -u       # include untracked
git stash list
git stash pop      # restore it
```

### Tags (releases → triggers Docker image build in CI)

```
git tag v1.0.0
git push origin v1.0.0
git push origin --tags
```

### Rebase

```
git pull --rebase origin main   # update branch with a linear history
git rebase main                 # replay your branch on top of main
git rebase --continue / --abort
```

### SSH key for GitHub

```
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub     # copy → GitHub → Settings → SSH and GPG keys
ssh -T git@github.com         # test
```

### GitHub CLI (gh)

```
gh auth login
gh repo create my-node-app --public --source=. --push
gh pr create --title "Add Docker support" --body "Dockerfile + compose"
gh pr list
gh pr checkout 12
gh pr merge 12 --squash
gh issue create --title "Bug" --body "Details"
gh issue list
gh run list            # GitHub Actions runs
gh run watch
gh secret set SERVER_HOST --body "1.2.3.4"     # Actions secrets
gh release create v1.0.0 --generate-notes
```

### Recommended `.gitignore`

```
node_modules/
.env
.env.*
!.env.example
dist/
coverage/
npm-debug.log*
.DS_Store
secrets/
backups/
```

---

## 37\. Windows & WSL 2 Tips 🪟

| Tip                                                                                      | Why                                           |
| ---------------------------------------------------------------------------------------- | --------------------------------------------- |
| Keep projects **inside WSL** (`\\wsl$\Ubuntu\home\you\project`, i.e. `~/project` in WSL) | Much faster file I/O & reliable file watching |
| Open with `code .` from the WSL terminal                                                 | VS Code Remote-WSL                            |
| Use LF line endings for `.sh` / Dockerfile                                               | Avoid `bad interpreter` / `exec format error` |
| Limit WSL RAM in `%UserProfile%\.wslconfig`                                              | Docker Desktop can eat all RAM                |
| `wsl --shutdown`                                                                         | Restart WSL when things get stuck             |
| PowerShell path: `${PWD}` · CMD: `%cd%`                                                  | For bind mounts                               |

`%UserProfile%\.wslconfig`:

```
[wsl2]
memory=6GB
processors=4
swap=2GB
```

```
wsl --shutdown
wsl -l -v
wsl --update
```

---

## 38\. Keyboard Shortcuts & Handy Tricks

| Where                                  | Shortcut / Trick                      | Action                    |
| -------------------------------------- | ------------------------------------- | ------------------------- |
| Attached container                     | `Ctrl + P`, `Ctrl + Q`                | Detach without stopping   |
| Foreground `docker run` / `compose up` | `Ctrl + C`                            | Stop                      |
| `docker compose up` (attached)         | `d`                                   | Detach (Compose menu)     |
| `docker compose up` (attached)         | `v`                                   | Open in Docker Desktop    |
| `docker compose up` (attached)         | `w`                                   | Enable watch              |
| Terminal                               | `docker ps -l`                        | Last created container    |
| Terminal                               | `docker exec -it $(docker ps -lq) sh` | Shell into last container |
| Terminal                               | `alias dc='docker compose'`           | Shorter commands          |

**Handy aliases (`~/.bashrc` / `~/.zshrc`):**

```
alias d='docker'
alias dc='docker compose'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dcu='docker compose up -d'
alias dcub='docker compose up -d --build'
alias dcd='docker compose down'
alias dcl='docker compose logs -f'
alias dce='docker compose exec'
alias dprune='docker system prune -f'
```

**PowerShell (`$PROFILE`):**

```
function dc { docker compose @args }
function dps { docker ps --format "table {{.Names}}`t{{.Status}}`t{{.Ports}}" }
```

---

## 39\. A → Z Command Index \(Cheat Sheet\)

| Letter | Command                              | Purpose                   |
| ------ | ------------------------------------ | ------------------------- |
| **A**  | `docker attach <c>`                  | Attach to main process    |
| **B**  | `docker build -t app .`              | Build image               |
|        | `docker buildx build --platform ...` | Multi-platform build      |
|        | `docker buildx bake`                 | Build many targets        |
|        | `docker builder prune`               | Clear build cache         |
| **C**  | `docker compose up -d --build`       | Start stack               |
|        | `docker compose down`                | Stop stack                |
|        | `docker compose watch`               | Live sync (dev)           |
|        | `docker cp c:/path ./`               | Copy files                |
|        | `docker commit c img`                | Container → image (debug) |
|        | `docker context use remote`          | Switch Docker host        |
|        | `docker create`                      | Create without start      |
| **D**  | `docker diff <c>`                    | Changed files             |
|        | `docker debug <c>`                   | Debug shell (Desktop)     |
| **E**  | `docker exec -it <c> sh`             | Shell inside              |
|        | `docker events`                      | Live events               |
|        | `docker export <c>`                  | Export filesystem         |
| **H**  | `docker history <img>`               | Image layers              |
| **I**  | `docker images`                      | List images               |
|        | `docker inspect <obj>`               | JSON details              |
|        | `docker info`                        | Engine info               |
|        | `docker init`                        | Generate Docker files     |
|        | `docker import`                      | Import filesystem         |
| **K**  | `docker kill <c>`                    | Force stop                |
| **L**  | `docker logs -f <c>`                 | Logs                      |
|        | `docker login` / `logout`            | Registry auth             |
|        | `docker load -i file.tar`            | Import image              |
| **M**  | `docker manifest inspect <img>`      | Platforms of a tag        |
| **N**  | `docker network create/ls/rm`        | Networks                  |
| **P**  | `docker ps -a`                       | List containers           |
|        | `docker pull` / `push`               | Registry download/upload  |
|        | `docker pause` / `unpause`           | Freeze                    |
|        | `docker port <c>`                    | Port mappings             |
| **R**  | `docker run -d -p 8080:8080 img`     | Run container             |
|        | `docker rm -f <c>`                   | Remove container          |
|        | `docker rmi <img>`                   | Remove image              |
|        | `docker restart <c>`                 | Restart                   |
|        | `docker rename`                      | Rename                    |
| **S**  | `docker start` / `stop`              | Start / stop              |
|        | `docker stats`                       | Live resources            |
|        | `docker save -o f.tar img`           | Export image              |
|        | `docker search nginx`                | Search Hub                |
|        | `docker scout cves img`              | Vulnerability scan        |
|        | `docker system df` / `prune`         | Disk / cleanup            |
|        | `docker swarm init` / `stack deploy` | Orchestration             |
| **T**  | `docker tag src dst`                 | Tag image                 |
|        | `docker top <c>`                     | Processes                 |
| **U**  | `docker update --memory 1g <c>`      | Change limits             |
| **V**  | `docker volume create/ls/rm/prune`   | Volumes                   |
|        | `docker version`                     | Versions                  |
| **W**  | `docker wait <c>`                    | Wait for exit             |

### Quick task table

| Task             | Command                                                      |
| ---------------- | ------------------------------------------------------------ |
| Build            | `docker build -t my-node-app .`                              |
| Run              | `docker run -d --name my-container -p 8080:8080 my-node-app` |
| List running     | `docker ps`                                                  |
| List all         | `docker ps -a`                                               |
| List images      | `docker images`                                              |
| Logs             | `docker logs -f my-container`                                |
| Shell inside     | `docker exec -it my-container sh`                            |
| Stop / Start     | `docker stop my-container` / `docker start my-container`     |
| Remove container | `docker rm -f my-container`                                  |
| Remove image     | `docker rmi my-node-app`                                     |
| Inspect          | `docker inspect my-container`                                |
| Stats            | `docker stats`                                               |
| Copy file        | `docker cp my-container:/app/file ./file`                    |
| Push             | `docker push user/my-node-app:1.0`                           |
| Compose up       | `docker compose up -d --build`                               |
| Compose logs     | `docker compose logs -f`                                     |
| Compose down     | `docker compose down`                                        |
| Clean all        | `docker system prune -a`                                     |

---

## 40\. 🎯 Interview Guidebook \(2–6 Years Experience\)

> For **Backend / Full-stack / DevOps / Mobile** developers who use Docker. Each question has a short, interview-ready **Answer**.

### 40.1 What interviewers expect at each level

| Area                 | 2–3 Years                                     | 4–5 Years                         | 5–6+ Years (Lead)                        |
| -------------------- | --------------------------------------------- | --------------------------------- | ---------------------------------------- |
| Basics               | Image vs container, Dockerfile, run/exec/logs | Layers, caching, multi-stage      | Image strategy across teams              |
| Compose              | Multi-service local setup                     | Overrides, profiles, healthchecks | Dev environment standards                |
| Networking & storage | Ports, volumes                                | Networks, DNS, bind vs volume     | Data strategy, backups                   |
| Security             | Don't put secrets in images                   | Non-root, scanning, secrets       | Supply chain (SBOM, signing), policies   |
| CI/CD                | Build & push image                            | Caching, tagging, multi-arch      | Release pipelines, promotion, rollback   |
| Production           | Run on a VM                                   | Reverse proxy, logs, limits       | Orchestration (Swarm/K8s), observability |

### 40.2 Basics 🟢

#### 1\. What is Docker and why use it?

**Answer:** A platform to package an app with its dependencies into containers that run the same everywhere. Benefits: consistent environments, fast startup, easy onboarding, isolation, simpler CI/CD and deployment.

#### 2\. Image vs container?

**Answer:** An image is a read-only template made of layers. A container is a running (or stopped) instance of an image with a thin writable layer on top. One image → many containers.

#### 3\. Container vs virtual machine?

**Answer:** Containers share the host kernel and isolate processes using namespaces and cgroups — lightweight, start in seconds. VMs virtualize hardware and run a full guest OS — heavier but stronger isolation.

#### 4\. What are namespaces and cgroups?

**Answer:** **Namespaces** isolate what a process can _see_ (PID, network, mount, UTS, IPC, user). **cgroups** limit what it can _use_ (CPU, memory, IO, PIDs). Together they make containers.

#### 5\. What is a Dockerfile? Name important instructions\.

**Answer:** A text file with build instructions: `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `ARG`, `EXPOSE`, `USER`, `CMD`, `ENTRYPOINT`, `HEALTHCHECK`.

#### 6\. CMD vs ENTRYPOINT?

**Answer:** `CMD` gives default command/args and is replaced by args to `docker run`. `ENTRYPOINT` is the fixed executable; `docker run` args are appended. Common pattern: `ENTRYPOINT ["node"]` + `CMD ["server.js"]`.

#### 7\. RUN vs CMD?

**Answer:** `RUN` executes at **build time** and creates a layer (installing packages). `CMD` runs at **container start**.

#### 8\. COPY vs ADD?

**Answer:** Both copy files. `ADD` can also extract local tar archives and fetch URLs. Prefer `COPY` for clarity; use `ADD` only for those special features.

#### 9\. ARG vs ENV?

**Answer:** `ARG` exists only during build (`--build-arg`). `ENV` is set in the image and available at runtime. Neither should hold secrets.

#### 10\. What does EXPOSE do?

**Answer:** Only documents the port the app listens on. It doesn't publish it — publishing is done with `-p HOST:CONTAINER` (or `-P`).

#### 11\. How do you see logs and get a shell in a running container?

**Answer:** `docker logs -f <c>` and `docker exec -it <c> sh` (or `bash`).

#### 12\. What is `.dockerignore`?

**Answer:** Excludes files from the build context — smaller context, faster builds, and prevents secrets / `node_modules` / `.git` from entering the image.

#### 13\. What happens to data when a container is removed?

**Answer:** The container's writable layer is deleted. Use volumes or bind mounts for anything that must persist.

#### 14\. Difference between `docker stop` and `docker kill`?

**Answer:** `stop` sends SIGTERM, waits (default 10s), then SIGKILL — allows graceful shutdown. `kill` sends SIGKILL immediately (or a chosen signal).

### 40.3 Images, layers & builds 🟡

#### 15\. How does layer caching work? How do you optimize it?

**Answer:** Each instruction produces a layer; if the instruction and its inputs are unchanged, Docker reuses the cached layer. Once one layer changes, all later layers rebuild. Optimize by copying dependency manifests (`package*.json`) and installing **before** copying source, and by using `.dockerignore`.

#### 16\. What is a multi\-stage build and why use it?

**Answer:** Multiple `FROM` stages in one Dockerfile; build tools live in early stages and only the final artifacts are copied (`COPY --from=builder`) into a small runtime image. Results: smaller, more secure images and one Dockerfile for build + runtime.

#### 17\. How do you reduce image size?

**Answer:** Smaller base (alpine/slim/distroless), multi-stage builds, production deps only (`npm ci --omit=dev`), combine & clean in the same `RUN` (`rm -rf` caches), `.dockerignore`, avoid unnecessary packages.

#### 18\. alpine vs slim vs distroless?

**Answer:** **alpine**: tiny, musl libc — some native modules break. **slim**: minimal Debian, glibc, best compatibility. **distroless**: no shell/package manager — smallest attack surface but harder to debug.

#### 19\. What is a dangling image?

**Answer:** An untagged image (`<none>:<none>`), usually left after rebuilding a tag. Remove with `docker image prune`.

#### 20\. What is BuildKit and what features does it add?

**Answer:** The modern builder (default). Parallel stages, better caching, cache mounts (`--mount=type=cache`), build secrets, SSH forwarding, multi-platform builds via buildx, heredocs, build checks.

#### 21\. How do you pass secrets during a build safely?

**Answer:** BuildKit secrets: `RUN --mount=type=secret,id=npmrc ...` + `docker build --secret id=npmrc,src=...`. The secret is mounted only for that step and never stored in a layer. Never use `ARG`/`ENV` for secrets — they appear in `docker history`.

#### 22\. How do you build images for ARM and x86?

**Answer:** `docker buildx build --platform linux/amd64,linux/arm64 --push .` — creates a multi-arch manifest list; each machine pulls its matching image. Uses QEMU emulation or native builders.

#### 23\. What is an image digest and why use it?

**Answer:** The content hash (`@sha256:...`) of an image. Tags can move; digests are immutable — guarantees exactly the same image in every environment.

### 40.4 Runtime, storage & networking 🟡

#### 24\. Volume vs bind mount vs tmpfs?

**Answer:** **Volume**: managed by Docker, best for persistent data (DBs). **Bind mount**: maps a host path — great for dev/live reload and config files. **tmpfs**: in-memory, for temporary or sensitive data.

#### 25\. How do containers communicate?

**Answer:** Put them on the same user-defined network; Docker's embedded DNS resolves service/container names (`db`, `redis`). Compose creates a default network per project automatically.

#### 26\. Why can't my app container reach `localhost:5432` for the database?

**Answer:** Inside a container, `localhost` is the container itself. Use the DB service name (`db:5432`) on a shared network, or `host.docker.internal` to reach the host.

#### 27\. Why is my app not reachable from the browser even with `-p`?

**Answer:** The app is probably listening on `127.0.0.1` inside the container. It must listen on `0.0.0.0`. Also check the port mapping and that the container is running.

#### 28\. Explain Docker network drivers\.

**Answer:** `bridge` (default, single host), `host` (share host network), `none`, `overlay` (multi-host/Swarm), `macvlan`/`ipvlan` (container gets LAN IP).

#### 29\. What are restart policies?

**Answer:** `no`, `on-failure[:N]`, `always`, `unless-stopped`. Production services usually use `unless-stopped` or `always`.

#### 30\. How do you limit container resources?

**Answer:** `--memory`, `--cpus`, `--pids-limit` (or `deploy.resources.limits` in Compose). Without limits a container can consume all host resources.

#### 31\. What does exit code 137 mean?

**Answer:** Killed by SIGKILL (128+9) — usually OOM (out of memory) or `docker kill`. Check `docker inspect -f '{{.State.OOMKilled}}'`.

#### 32\. What is PID 1 problem in containers?

**Answer:** The main process is PID 1, which doesn't get default signal handling and must reap zombie processes. Use exec-form CMD, handle SIGTERM in your app, or use `--init` / `tini`.

#### 33\. How do you do a healthcheck and why?

**Answer:** `HEALTHCHECK CMD wget -qO- http://localhost:8080/health || exit 1`. Docker marks the container healthy/unhealthy; Compose `depends_on: condition: service_healthy` waits for it; orchestrators restart/route based on it.

### 40.5 Docker Compose 🟡

#### 34\. What is Docker Compose and when do you use it?

**Answer:** A tool to define multi-container apps in YAML and manage them with one command. Used for local development, integration tests, and simple single-server deployments.

#### 35. `depends_on` — does it wait for the DB to be ready?

**Answer:** By default it only waits for the container to **start**. Use `condition: service_healthy` with a healthcheck on the DB to wait for readiness. The app should also retry connections.

#### 36\. How do you manage different environments with Compose?

**Answer:** Base `compose.yaml` + `compose.override.yaml` (auto-loaded for dev) + `compose.prod.yaml` merged with `-f`. Plus `.env` / `--env-file`, variable substitution and profiles.

#### 37. `docker compose up --build` vs `restart` vs `up --force-recreate`?

**Answer:** `--build` rebuilds images before starting. `restart` restarts existing containers with the **old** config. `--force-recreate` recreates containers even if config/image didn't change.

#### 38. `docker compose down` vs `down -v`?

**Answer:** `down` removes containers and networks; named volumes stay. `down -v` also deletes volumes — data loss.

#### 39\. How do you get hot reload in Docker?

**Answer:** Bind-mount source code + a watcher (nodemon / `node --watch` / Vite), or Compose Watch (`develop.watch` with `sync`/`rebuild` actions and `docker compose watch`).

#### 40\. What are Compose profiles?

**Answer:** Mark optional services (`profiles: ["tools"]`); they start only with `--profile tools` — e.g., pgAdmin, debug tools.

### 40.6 Security 🔴

#### 41\. Docker security best practices?

**Answer:** Minimal pinned base images, non-root user, multi-stage builds, no secrets in images, scan images (Scout/Trivy), read-only filesystem, drop capabilities, `no-new-privileges`, resource limits, don't expose DB ports, keep engine updated, sign images & generate SBOMs.

#### 42\. Why shouldn't containers run as root?

**Answer:** If an attacker escapes or exploits the app, root inside the container can more easily affect the host (especially with mounts or misconfigurations). Non-root limits blast radius.

#### 43\. Why is mounting `/var/run/docker.sock` dangerous?

**Answer:** It gives the container full control over the Docker daemon — effectively root on the host.

#### 44\. How do you handle secrets at runtime?

**Answer:** Environment variables from a secret manager/CI, Compose/Swarm secrets mounted as files (`/run/secrets/...`), Kubernetes Secrets, or cloud secret managers (AWS Secrets Manager, Vault). Never bake into images or commit `.env`.

#### 45\. What is an SBOM and image signing?

**Answer:** SBOM = list of all packages in an image (for vulnerability tracking). Signing (cosign/Notary) proves who built the image and that it wasn't tampered with — part of supply-chain security.

### 40.7 CI/CD & production 🔴

#### 46\. How do you tag images?

**Answer:** Immutable semantic versions and git SHAs (`1.4.2`, `sha-a1b2c3d`), optional moving tags (`latest`, `main`). Deploy by version/SHA/digest so rollbacks are exact.

#### 47\. Describe a Docker CI/CD pipeline\.

**Answer:** On PR: build with cache, run tests in a test stage, lint Dockerfile, scan image. On merge/tag: build multi-arch, tag (version + SHA), push to registry, generate SBOM/provenance, deploy (SSH + compose pull/up, or K8s rollout), run smoke tests, notify; rollback by redeploying previous tag.

#### 48\. How do you speed up Docker builds in CI?

**Answer:** Layer ordering, `.dockerignore`, BuildKit cache mounts, remote cache (`cache-from/to` with `type=gha` or registry), smaller contexts, parallel stages.

#### 49\. How do you achieve zero\-downtime deployments?

**Answer:** Multiple replicas behind a load balancer/reverse proxy, healthchecks, rolling updates (Swarm/K8s), graceful shutdown (SIGTERM handling + connection draining), backward-compatible DB migrations.

#### 50\. How do you handle logs in production?

**Answer:** Apps log to stdout/stderr; configure log rotation (`max-size`, `max-file`); ship logs to a central system (ELK/Loki/CloudWatch) using logging drivers or agents.

#### 51\. How do you persist and back up database data?

**Answer:** Named volumes (or managed DB service), scheduled `pg_dump`/`mysqldump` to off-server storage, test restores regularly. Avoid `down -v` in prod.

#### 52\. Docker Compose vs Swarm vs Kubernetes?

**Answer:** **Compose**: single host, simple. **Swarm**: built-in, easy multi-host orchestration. **Kubernetes**: industry standard for large-scale orchestration (auto-scaling, self-healing, rich ecosystem) but more complex.

#### 53\. How does a container image get from your laptop to production?

**Answer:** Dockerfile → `docker build` → tag → `docker push` to registry → server/orchestrator pulls the tag/digest → runs containers with env/secrets → reverse proxy routes traffic.

### 40.8 Scenario questions

| #   | Scenario                             | Strong answer outline                                                                                                                |
| --- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| 54  | Image is 1.5 GB                      | Multi-stage, slim/alpine base, prod deps only, `.dockerignore`, clean caches in same layer, check `docker history`                   |
| 55  | Build takes 10 minutes each time     | Fix layer order (deps before source), `.dockerignore`, cache mounts, CI remote cache                                                 |
| 56  | Container keeps restarting           | `docker logs`, exit code, healthcheck failing?, OOM?, missing env var, DB not ready → healthcheck + retries                          |
| 57  | Works locally, fails on server       | Architecture mismatch (arm64 vs amd64), missing env/secrets, different tag, file permissions, CRLF scripts                           |
| 58  | App can't connect to DB in Compose   | Use service name, same network, `depends_on` with `service_healthy`, correct credentials, DB init time                               |
| 59  | Secret was committed in an image     | Revoke/rotate secret immediately, rebuild without it, delete old tags from registry, add `.dockerignore`, use build secrets          |
| 60  | Disk full on server                  | `docker system df`, prune images/build cache, log rotation, remove old volumes carefully                                             |
| 61  | Need to debug a distroless container | `docker debug`, ephemeral debug container sharing namespaces (`--pid=container:<c> --network=container:<c>`), or build a debug stage |
| 62  | Hot reload doesn't work on Windows   | Move code into WSL filesystem, use polling / `--legacy-watch`, or Compose Watch                                                      |
| 63  | Critical CVE in base image           | Scout/Trivy to find affected images, bump base tag, rebuild with `--pull`, redeploy, add Dependabot + scheduled rebuilds             |

### 40.9 Practical tasks (live coding)

1. **Write a production Dockerfile** for a Node/TS API (multi-stage, non-root, healthcheck, `.dockerignore`).
2. **Write a compose file** for API + Postgres + Redis with healthchecks, volumes, env file.
3. **Fix a bad Dockerfile** (review exercise):

```
FROM node:latest
COPY . .
RUN npm install
ENV DB_PASSWORD=supersecret
EXPOSE 3000
CMD npm start
```

**Problems to point out:** `latest` tag (not reproducible) · no `WORKDIR` · copying source before deps breaks caching · `npm install` instead of `npm ci` · dev dependencies included · secret in `ENV` · no `.dockerignore` · runs as root · shell-form CMD (signals not forwarded) · no healthcheck · large base image.
**Fixed version:**

```
# syntax=docker/dockerfile:1
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node . .
ENV NODE_ENV=production
EXPOSE 3000
HEALTHCHECK CMD wget -qO- http://localhost:3000/health || exit 1
USER node
CMD ["node", "server.js"]
# DB_PASSWORD is passed at runtime: docker run -e DB_PASSWORD=... / secrets
```

4. **Write a GitHub Actions workflow** that builds, tests and pushes to GHCR on tag.
5. **Explain how you'd deploy** this stack on a VPS with HTTPS and backups.

### 40.10 Behavioral & tips

- Use the **STAR** method (Situation → Task → Action → Result) with **numbers**: _"Reduced image size from 1.2 GB to 140 MB and CI build time from 9 min to 2 min using multi-stage builds and cache mounts."_
- Prepare stories: a production incident you debugged, a pipeline you built, a security fix, a migration (VM → containers, Compose → K8s).
- Common mistakes: saying `EXPOSE` publishes ports, putting secrets in `ENV`, using `latest` in prod, not knowing `depends_on` doesn't wait for readiness.
- Questions to ask: How do you deploy (Compose/K8s/ECS)? How are images scanned and tagged? How are secrets managed? What does on-call look like?

---

## 41\. Useful Links

| Resource                       | URL                                                    |
| ------------------------------ | ------------------------------------------------------ |
| Docker Docs                    | https://docs.docker.com                                |
| Get Started                    | https://docs.docker.com/get-started/                   |
| Dockerfile Reference           | https://docs.docker.com/reference/dockerfile/          |
| Dockerfile Best Practices      | https://docs.docker.com/build/building/best-practices/ |
| Compose File Reference         | https://docs.docker.com/reference/compose-file/        |
| Compose Watch                  | https://docs.docker.com/compose/how-tos/file-watch/    |
| Docker CLI Reference           | https://docs.docker.com/reference/cli/docker/          |
| BuildKit / Buildx              | https://docs.docker.com/build/                         |
| Docker Scout                   | https://docs.docker.com/scout/                         |
| Docker Hub                     | https://hub.docker.com                                 |
| Play with Docker (browser lab) | https://labs.play-with-docker.com                      |
| Awesome Compose (examples)     | https://github.com/docker/awesome-compose              |
| Docker GitHub Actions          | https://docs.docker.com/build/ci/github-actions/       |
| Hadolint (Dockerfile linter)   | https://github.com/hadolint/hadolint                   |
| Trivy                          | https://trivy.dev                                      |
| Kubernetes Docs                | https://kubernetes.io/docs/                            |
| Git Documentation              | https://git-scm.com/doc                                |
| GitHub CLI Manual              | https://cli.github.com/manual/                         |

---

### ⭐ If this guide helped you, give the repo a star!

Contributions welcome — open a PR to add missing commands or fix outdated ones.
**MIT License** · Made for developers learning Docker 🐳
