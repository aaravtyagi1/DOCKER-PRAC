# Docker Check — Multi-Language Containerization & Jenkins CI/CD

A hands-on repository demonstrating how to containerize three different applications — **Java**, **Node.js**, and **Python (Flask)** — using Docker, along with automated CI/CD and DevSecOps pipelines using **Jenkins**.

---

## 📁 Repository Structure

```text
docker-check/
├── simple-java-docker/          # Java console app (compiled with javac)
│   ├── src/Main.java
│   ├── Dockerfile
│   └── README.md
├── node-todo-cicd/              # Node.js / Express Todo web app + Jenkins CI/CD
│   ├── app.js
│   ├── test.js
│   ├── package.json
│   ├── Dockerfile
│   ├── docker-compose.yaml
│   ├── Jenkinsfile              # Standard CI/CD pipeline
│   ├── DevSecOps/Jenkinsfile    # CI/CD + SonarQube, OWASP & Trivy
│   ├── views/
│   ├── k8s/
│   ├── kustomize/
│   └── terraform/
├── flask-app-ecs/               # Python / Flask web app
│   ├── app.py
│   ├── run.py
│   ├── requirements.txt
│   ├── templates/index.html
│   ├── Dockerfile
│   └── .github/workflows/
└── two-tier-flask-app/          # 2-Tier Flask + MySQL app (custom network + volume)
    ├── app.py
    ├── message.sql
    ├── requirements.txt
    ├── templates/
    ├── Dockerfile
    └── docker-compose.yml
```

---

## 🚀 Core Docker Workflow: Image → Container

Every project in this repo follows the same two-step Docker lifecycle:

1. **Build an Image** from a `Dockerfile` using `docker build`:
   ```bash
   docker build -t <image-name>:<tag> <path-to-build-context>
   ```
   - `-t`: Tags the image with a readable name (and optional version/tag like `:latest`).
   - `.` (dot): Sets the **build context** to the current folder so Docker can locate the `Dockerfile` and application files.

2. **Run a Container** from that image using `docker run`:
   ```bash
   docker run [options] <image-name>:<tag>
   ```
   Common flags:
   - `-d`: Run in **detached** mode (in the background).
   - `-p <host-port>:<container-port>`: Map a port on your machine to the port inside the container.
   - `--name <container-name>`: Give the container a custom name.
   - `--rm`: Automatically remove the container once it stops (handy for one-off CLI apps like the Java example).

### Quick Reference for Useful Docker Commands

| Command | Purpose |
| :--- | :--- |
| `docker images` | List locally built/pulled images |
| `docker ps` | List running containers (`-a` to include stopped ones) |
| `docker logs <container>` | View logs/output from a container |
| `docker stop <container>` | Stop a running container |
| `docker rm <container>` | Remove a stopped container |
| `docker rmi <image>` | Remove an image |

---

## 🛠️ What Was Done in Each Project's Dockerfile

### 1. Java — [`simple-java-docker/Dockerfile`](simple-java-docker/Dockerfile)

```dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY src/Main.java /app/Main.java
RUN javac Main.java
CMD ["java", "Main"]
```

- **`FROM eclipse-temurin:17-jdk`**: Uses the Eclipse Temurin JDK 17 base image. A **JDK** (not just a JRE) is required because the app is compiled inside the image.
- **`WORKDIR /app`**: Creates and switches to `/app` inside the container.
- **`COPY src/Main.java /app/Main.java`**: Copies **only the single Java source file** needed rather than the whole directory.
- **`RUN javac Main.java`**: **Compiles** `Main.java` into bytecode (`Main.class`) during the image build.
- **`CMD ["java", "Main"]`**: Runs the compiled class with the JVM. The app prints the current date and exits (a short-lived CLI process, so no port mapping is needed).

**Build & Run:**
```bash
cd simple-java-docker
docker build -t simple-java-app .
docker run --rm simple-java-app
```

---

### 2. Node.js — [`node-todo-cicd/Dockerfile`](node-todo-cicd/Dockerfile)

```dockerfile
FROM node:12.2.0-alpine
WORKDIR /node
COPY . .
RUN npm install
RUN npm run test
EXPOSE 8000
CMD ["node","app.js"]
```

- **`FROM node:12.2.0-alpine`**: Uses a lightweight **Alpine Linux** Node.js image to keep image size small.
- **`WORKDIR /node`**: Sets `/node` as the working directory inside the container.
- **`COPY . .`**: Copies the entire project directory (source code, `package.json`, `views/`, `test.js`, etc.) into `/node`.
- **`RUN npm install`**: Installs dependencies (`express`, `ejs`, `body-parser`, `method-override`, `sanitizer`) and dev dependencies (`mocha`, `chai`, `nyc`, `supertest`) defined in `package.json`.
- **`RUN npm run test`**: Executes the Mocha test suite **at build time** so broken builds fail before an image is produced.
- **`EXPOSE 8000`**: Documents that the Express server listens on port `8000` (see `app.js`).
- **`CMD ["node","app.js"]`**: Starts the long-running Express web server on `http://0.0.0.0:8000`.

**Build & Run:**
```bash
cd node-todo-cicd
docker build -t node-app .
docker run -d -p 8000:8000 --name node-todo node-app
```
Then open `http://localhost:8000/todo`.

*(Or run via Docker Compose using [`node-todo-cicd/docker-compose.yaml`](node-todo-cicd/docker-compose.yaml):)*
```bash
cd node-todo-cicd
docker compose up -d
```

---

### 3. Python (Flask) — [`flask-app-ecs/Dockerfile`](flask-app-ecs/Dockerfile)

```dockerfile
FROM python:3.7
WORKDIR /app
COPY  . .
RUN pip install -r requirements.txt
ENTRYPOINT ["python", "run.py"]
```

- **`FROM python:3.7`**: Uses the standard Debian-based Python 3.7 base image (heavier than Alpine, with broader prebuilt wheel compatibility).
- **`WORKDIR /app`**: Creates and sets `/app` as the working directory.
- **`COPY  . .`**: Copies the entire project (`app.py`, `run.py`, `requirements.txt`, `templates/`, etc.) into `/app`.
- **`RUN pip install -r requirements.txt`**: Installs Python dependencies (`flask==3.1.1`, `Werkzeug==3.1.3`) listed in `requirements.txt`.
- **`ENTRYPOINT ["python", "run.py"]`**: Configures `python run.py` as the fixed executable for the container. `run.py` binds Flask to `host='0.0.0.0'` and `port=80` (with `/` rendering `templates/index.html` and `/health` returning a status string).

**Build & Run:**
```bash
cd flask-app-ecs
docker build -t flask-app .
docker run -d -p 80:80 --name flask-web flask-app
```
*(Note: If port `80` is already in use or restricted on your host, map another host port such as `-p 5000:80` and visit `http://localhost:5000`.)*

> **⚠️ Compatibility Note:** `flask-app-ecs/Dockerfile` currently specifies `FROM python:3.7`, while `flask-app-ecs/requirements.txt` pins `flask==3.1.1` and `Werkzeug==3.1.3`, which require Python 3.9+. If the build fails during `pip install`, update the base image to `python:3.11-slim` (or similar 3.9+ image).

---

## ⚖️ Key Differences: Java vs. Node.js vs. Python Dockerfiles

| Aspect | Java (`simple-java-docker`) | Node.js (`node-todo-cicd`) | Python (`flask-app-ecs`) |
| :--- | :--- | :--- | :--- |
| **Base Image** | `eclipse-temurin:17-jdk` (full JDK) | `node:12.2.0-alpine` (lightweight Alpine) | `python:3.7` (full Debian-based) |
| **Working Directory** | `/app` | `/node` | `/app` |
| **Files Copied** | Single file (`src/Main.java`) | Whole directory (`. .`) | Whole directory (`. .`) |
| **Dependency Manager** | None (uses standard JDK) | `npm` (`package.json`) | `pip` (`requirements.txt`) |
| **Compilation Step** | **Yes** — `RUN javac Main.java` produces `.class` bytecode | **No** — interpreted JS runtime | **No** — interpreted Python runtime |
| **Build-Time Tests** | None | **Yes** — `RUN npm run test` (Mocha) | None |
| **Port Configuration** | None (console app, exits after printing) | `EXPOSE 8000` (listens on `8000`) | No `EXPOSE` in Dockerfile (app listens on `80`) |
| **Startup Instruction** | `CMD ["java", "Main"]` | `CMD ["node","app.js"]` | `ENTRYPOINT ["python", "run.py"]` |
| **Container Lifecycle** | Short-lived one-shot task | Long-running HTTP server | Long-running HTTP server |

### Main Takeaways

1. **Compiled vs. Interpreted:** Java requires a **build/compilation step** (`javac Main.java`) inside the Dockerfile (or a multi-stage build to shrink the final image). Node.js and Python skip compilation and go straight from installing dependencies to running the source files.
2. **Dependency Installation:** Node.js uses `npm install` with `package.json`, Python uses `pip install -r requirements.txt`, and this standalone Java sample has no external dependencies (larger Java apps typically use Maven or Gradle).
3. **`CMD` vs. `ENTRYPOINT`:**
   - Java and Node.js use `CMD`, which defines the default command and can be easily overridden when running `docker run <image> <override-cmd>`.
   - Python uses `ENTRYPOINT`, which locks in `python run.py` as the container's main executable.
4. **Testing Inside the Build:** Only the Node.js Dockerfile runs automated tests (`RUN npm run test`) during `docker build`, ensuring the image is only created if tests pass.
5. **Base Image Size:** The Node.js project uses an `-alpine` tag for a smaller footprint, while the Java and Python Dockerfiles use full standard images.
6. **Port Handling:** Only `node-todo-cicd` explicitly declares `EXPOSE 8000`. The Flask app listens on port `80` in `run.py` without an `EXPOSE` line (so `-p` mapping at `docker run` is still required to reach it from the host). The Java app has no network server at all.

---

## 🔄 Jenkins CI/CD Integration (`node-todo-cicd`)

The `node-todo-cicd` project uses **Jenkins** declarative pipelines to automate cloning, building, testing, security scanning, pushing to Docker Hub, and deploying with Docker Compose. There are two Jenkinsfiles:

### 1. Standard CI/CD Pipeline — [`node-todo-cicd/Jenkinsfile`](node-todo-cicd/Jenkinsfile)

Runs on an agent labeled `dev-server` with 4 stages:

1. **Code Clone:** Checks out the `master` branch from GitHub.
2. **Code Build & Test:** Runs `docker build -t node-app .` (which also executes `npm run test` inside the Dockerfile).
3. **Push To DockerHub:** Authenticates securely using Jenkins credentials (`dockerHubCreds`) and `--password-stdin`, tags `node-app:latest` as `${dockerHubUser}/node-app:latest`, and pushes it to Docker Hub.
4. **Deploy:** Restarts the stack with `docker compose down && docker compose up -d --build`.

### 2. DevSecOps Pipeline — [`node-todo-cicd/DevSecOps/Jenkinsfile`](node-todo-cicd/DevSecOps/Jenkinsfile)

Extends the standard pipeline with automated static analysis and vulnerability scanning before pushing and deploying:

1. **Code:** Clones the repository.
2. **SonarQube Analysis:** Runs `sonar-scanner` (tool `Sonar`) for static code analysis.
3. **SonarQube Quality Gates:** Waits up to 1 minute for the quality gate status (`abortPipeline: false`).
4. **OWASP:** Runs OWASP Dependency-Check (`--scan ./`) and publishes `dependency-check-report.xml`.
5. **Build & Test:** Builds the Docker image (`docker build -t node-app-batch-6:latest .`).
6. **Trivy:** Scans the built container image for OS/library vulnerabilities (`trivy image node-app-batch-6`).
7. **Push to Private Docker Hub Repo:** Logs in with Jenkins credentials (`DockerHubCreds`), tags, and pushes `${dockerUser}/node-app-batch-6:latest`.
8. **Deploy:** Deploys with `docker-compose down && docker-compose up -d`.

> **Pipeline Tip:** Notice that `node-todo-cicd/Jenkinsfile` uses `dockerHubCreds` and `--password-stdin` (safer), whereas `DevSecOps/Jenkinsfile` uses `DockerHubCreds` and `-p`. Make sure the matching Credential ID is configured in Jenkins before running either pipeline.

---

## 🌐 Docker Networking

By default, containers run in isolation. **Docker networking** allows containers to talk to each other safely and reliably. When you attach multiple containers to the same **user-defined bridge network**, Docker provides built-in DNS so containers can reach one another by **container name** instead of hard-coding IP addresses (which can change every time a container restarts).

### Essential Networking Commands

```bash
# 1. List all existing Docker networks
docker network ls

# 2. Create a custom user-defined bridge network
docker network create twotier

# 3. Run a container attached to that network
docker run -d --name mysql --network twotier mysql:8.4

# 4. Connect an already-running container to a network
docker network connect twotier my-existing-container

# 5. Inspect a network (subnet, gateway, and connected containers/IPs)
docker network inspect twotier

# 6. Disconnect a container from a network
docker network disconnect twotier my-existing-container

# 7. Remove a network (no containers can be attached to it)
docker network rm twotier

# 8. Clean up all unused networks
docker network prune
```

| Command | Explanation |
| :--- | :--- |
| `docker network ls` | Lists all networks (`bridge`, `host`, `none`, and any custom networks). |
| `docker network create <name>` | Creates a user-defined bridge network with automatic DNS resolution by container name. |
| `--network <name>` | Flag used with `docker run` to attach a new container to the specified network. |
| `docker network connect <net> <container>` | Attaches an already-running container to a network without recreating it. |
| `docker network inspect <net>` | Shows JSON details including connected containers, IP addresses, and subnet. |
| `docker network disconnect <net> <container>` | Detaches a running container from a network. |
| `docker network rm <net>` | Deletes a custom network (must have no active containers attached). |
| `docker network prune` | Deletes all unused custom networks in one step. |

> **Why use a custom bridge network instead of the default `bridge`?**
> On the default `bridge` network, containers can only reach each other by IP address. On a **user-defined bridge network** (like `twotier`), Docker's embedded DNS automatically resolves `mysql` → the MySQL container's IP.

---

## 💾 Docker Volumes (Persistent Data)

A container's writable filesystem is **ephemeral** — when you delete a container (`docker rm`), all data created inside it is lost. **Docker volumes** solve this by storing data outside the container's lifecycle, managed directly by Docker on the host machine.

### Essential Volume Commands

```bash
# 1. List all Docker volumes
docker volume ls

# 2. Create a named volume
docker volume create mysql-data

# 3. Mount a named volume into a container at a target path
docker run -d --name mysql -v mysql-data:/var/lib/mysql mysql:8.4

# 4. Inspect a volume (shows its Mountpoint on the host and driver)
docker volume inspect mysql-data

# 5. Remove a specific volume (cannot be in use by a container)
docker volume rm mysql-data

# 6. Remove all unused volumes (⚠️ permanently deletes unattached data)
docker volume prune
```

| Command / Flag | Explanation |
| :--- | :--- |
| `docker volume ls` | Lists all named volumes managed by Docker. |
| `docker volume create <name>` | Creates a persistent named volume (e.g., `mysql-data`). |
| `-v <volume>:<container-path>` | Mounts a named volume into a container directory (e.g., `/var/lib/mysql` for MySQL data files). |
| `-v <host-path>:<container-path>` | **Bind mount** — mounts a specific host file/folder into the container (e.g., `./message.sql:/docker-entrypoint-initdb.d/message.sql`). |
| `docker volume inspect <name>` | Displays metadata such as the host `Mountpoint`, driver, and creation time. |
| `docker volume rm <name>` | Deletes the named volume (stop and remove any container using it first). |
| `docker volume prune` | Removes all volumes not currently mounted by any container. |

---

## 🏗️ 2-Tier Project: Flask + MySQL (`two-tier-flask-app`)

The [`two-tier-flask-app`](two-tier-flask-app/) project demonstrates a **2-tier architecture** where a **Flask web application** (application tier) connects to a **MySQL 8.4 database** (data tier) over a shared Docker network, while keeping database data safe using a Docker volume.

```mermaid
flowchart LR
    User["Browser (localhost:5000)"] --> Flask["flask-app container\n(Python / Gunicorn :5000)"]
    subgraph twotier["Docker Network: twotier (bridge)"]
        Flask -- "MYSQL_HOST=mysql:3306" --> MySQL["mysql container\n(mysql:8.4 :3306)"]
    end
    MySQL --- Vol[("Named Volume:\nmysql-data\n(/var/lib/mysql)")]
    Init["Bind Mount:\n./message.sql"] --> MySQL
```

### How It Works

1. **Same Network (`twotier`):** Both `flask-app` and `mysql` join the `twotier` network. In `app.py`, the app reads `MYSQL_HOST` from the environment — setting `MYSQL_HOST=mysql` lets Flask connect to the MySQL container by name on port `3306` without exposing MySQL's port to the host.
2. **Persistent Storage (`mysql-data`):** The named volume `mysql-data` is mounted at `/var/lib/mysql` inside the MySQL container. Even if the container is stopped, deleted, and recreated, all saved messages stay intact.
3. **Database Initialization (`message.sql`):** Mounting `./message.sql` into `/docker-entrypoint-initdb.d/message.sql` automatically creates the `messages` table on first startup (and `app.py`'s `ensure_db()` also ensures the table exists idempotently).

---

### Option A: Run Manually with Docker CLI

Use these commands to set up the network, volume, MySQL container, and Flask app step by step:

```bash
cd two-tier-flask-app

# 1. Create a shared bridge network
docker network create twotier

# 2. Create a named volume for MySQL data persistence
docker volume create mysql-data

# 3. Start the MySQL 8.4 container attached to the network and volume
docker run -d \
  --name mysql \
  --network twotier \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=devops \
  -e MYSQL_USER=admin \
  -e MYSQL_PASSWORD=admin \
  -v mysql-data:/var/lib/mysql \
  -v "$(pwd)/message.sql:/docker-entrypoint-initdb.d/message.sql" \
  mysql:8.4

# 4. Build the Flask application image
docker build -t two-tier-flask-app .

# 5. Start the Flask container on the same network
docker run -d \
  --name flask-app \
  --network twotier \
  -p 5000:5000 \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=admin \
  -e MYSQL_PASSWORD=admin \
  -e MYSQL_DB=devops \
  two-tier-flask-app
```

> **Windows PowerShell tip:** Replace `"$(pwd)/message.sql:..."` with `"${PWD}\message.sql:/docker-entrypoint-initdb.d/message.sql"` (or use forward slashes) and put the command on one line (or use backtick `` ` `` instead of `\`).

**What each key flag does:**
- `--name mysql` / `--name flask-app`: Assigns predictable hostnames on the `twotier` network.
- `--network twotier`: Places both containers on the same network so `flask-app` can resolve `mysql`.
- `-v mysql-data:/var/lib/mysql`: Persists all MySQL tables and rows in the `mysql-data` volume.
- `-v "$(pwd)/message.sql:/docker-entrypoint-initdb.d/message.sql"`: Runs `message.sql` automatically when the database is initialized for the first time.
- `-e MYSQL_HOST=mysql`: Tells `app.py` to connect to the `mysql` container instead of `localhost`.
- `-p 5000:5000`: Publishes only the Flask app to `http://localhost:5000` (MySQL stays private inside the Docker network).

---

### Option B: Run with Docker Compose (Recommended)

[`two-tier-flask-app/docker-compose.yml`](two-tier-flask-app/docker-compose.yml) automates the exact same network, volume, health checks, and startup order:

```bash
cd two-tier-flask-app

# Build and start both services in the background
docker compose up -d --build

# Check container status and health checks
docker compose ps

# View logs from both containers (or add `mysql` / `flask-app`)
docker compose logs -f
```

Key parts of `docker-compose.yml`:
- **`networks: [twotier]`**: Creates the `twotier` bridge network and attaches both services to it.
- **`volumes: mysql-data:/var/lib/mysql`**: Declares and mounts the named volume so MySQL data survives container restarts/removal.
- **`depends_on: mysql: condition: service_healthy`**: Waits until MySQL passes its `mysqladmin ping` health check before starting `flask-app`.
- **`healthcheck` on `flask-app`**: Verifies `http://localhost:5000/health` returns OK.

---

### Verify Data Persistence & Cleanup

```bash
# 1. Open http://localhost:5000 and submit a message.

# 2. Remove the containers (keep the volume!)
docker compose down

# 3. Inspect that the volume still exists
docker volume ls

# 4. Recreate and start the stack
docker compose up -d

# 5. Reopen http://localhost:5000 — your submitted message is still there!
```

To completely tear down **including** all stored MySQL data:
```bash
# Stops & removes containers, network, AND deletes the mysql-data volume
docker compose down -v
```

![alt text](image.png) 
