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
└── flask-app-ecs/               # Python / Flask web app
    ├── app.py
    ├── run.py
    ├── requirements.txt
    ├── templates/index.html
    ├── Dockerfile
    └── .github/workflows/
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
