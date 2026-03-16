# Multi-Container Service

A Todo List REST API built with Node.js, orchestrated with Docker Compose for multi-container production deployments.

> Project from [roadmap.sh](https://roadmap.sh/projects/multi-container-service) — practice Docker Compose, CI/CD pipelines, and multi-container orchestration in production.

---

## Stack

| Technology | Role | Why |
|---|---|---|
| **Node.js** | Runtime | Non-blocking I/O model handles concurrent HTTP requests efficiently; large npm ecosystem; JavaScript across the full stack |
| **Express** | Web framework | Minimal and unopinionated; clean routing and middleware with almost no boilerplate; industry standard for Node.js APIs |
| **Mongoose** | ODM for MongoDB | Schema definition, type casting, and validation on top of the native MongoDB driver; makes working with documents safe and predictable |
| **nodemon** | Dev tool | Watches for file changes and auto-restarts the server; eliminates the manual restart loop during development |
| **MongoDB** | Database | Document-oriented NoSQL; stores JSON natively; flexible schema fits a todo model well; pairs naturally with Node.js |
| **Docker Compose** | Orchestration | Declarative multi-container setup; reproducible environments; single command to spin up the full stack |
| **Terraform** | Infrastructure provisioning | Infrastructure as code for AWS EC2; version-controlled, reproducible server creation |
| **Ansible** | Configuration management | Automates server setup (Docker install, container deployment) after the server is provisioned |
| **GitHub Actions** | CI/CD | Automates build, push to Docker Hub, and remote deployment on every push to main |
| **Nginx** | Reverse proxy | Routes external HTTP traffic to the API container; single entry point on port 80 |

---

## Architecture

```
                        Production
┌────────────────────────────────────────────────────────┐
│                    docker-compose                      │
│                                                        │
│  ┌───────────┐    ┌──────────────┐   ┌─────────────┐  │
│  │   nginx   │    │     api      │   │   mongodb   │  │
│  │  :80      │───▶│  (Node.js)   │──▶│  (mongo:7)  │  │
│  │  reverse  │    │  :3000       │   │  :27017     │  │
│  │  proxy    │    └──────────────┘   └──────┬──────┘  │
│  └───────────┘                             │          │
│                                      mongo_data       │
│                                        (volume)       │
└────────────────────────────────────────────────────────┘
             ▲
             │ deploy via SSH
┌────────────┴───────────────┐
│     GitHub Actions         │
│  push → build → push Hub  │
│  → ssh → docker compose up │
└────────────────────────────┘
```

---

## Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| Docker | Container runtime | [docs.docker.com](https://docs.docker.com/engine/install/) |
| Docker Compose | Multi-container orchestration | Included with Docker v2 |
| AWS CLI | Manage AWS resources | `sudo snap install aws-cli --classic` |
| Terraform | Provision EC2 instance | `sudo snap install terraform --classic` |
| Ansible | Configure remote server | `sudo apt install ansible` |

> On Windows: all tools must be installed inside **WSL 2 (Ubuntu)**, not on Windows itself.

---

## Quick Start

```bash
# Clone the repository
git clone <repo-url>
cd multi-container-service

# Start all containers
docker compose up --build

# API available at http://localhost:3000
```

```bash
# Run in background
docker compose up -d --build

# View logs
docker compose logs -f api

# Stop (data is preserved in volume)
docker compose down

# Stop and wipe all data
docker compose down -v
```

---

## API Reference

Base URL: `http://localhost:3000`

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| `GET` | `/todos` | List all todos | — |
| `POST` | `/todos` | Create a todo | `{ "title": "string", "description": "string" }` |
| `GET` | `/todos/:id` | Get todo by ID | — |
| `PUT` | `/todos/:id` | Update todo by ID | `{ "title": "string", "description": "string", "completed": boolean }` |
| `DELETE` | `/todos/:id` | Delete todo by ID | — |
| `GET` | `/health` | Health check | — |

### Response shape

```json
// GET /todos
[
  {
    "_id": "665f1a...",
    "title": "Learn Docker Compose",
    "description": "Build a multi-container app",
    "completed": false,
    "createdAt": "2024-06-04T10:00:00.000Z",
    "updatedAt": "2024-06-04T10:00:00.000Z"
  }
]
```

### curl examples

```bash
# Create
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Docker Compose", "description": "Multi-container app"}'

# List all
curl http://localhost:3000/todos

# Get by ID
curl http://localhost:3000/todos/<id>

# Mark as completed
curl -X PUT http://localhost:3000/todos/<id> \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete
curl -X DELETE http://localhost:3000/todos/<id>
```

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Port the API listens on |
| `MONGO_URI` | `mongodb://mongodb:27017/todos` | MongoDB connection string |

Copy `.env.example` to `.env` for local development outside Docker.

---

## Project Structure

```
multi-container-service/
├── src/
│   ├── server.js                    # Entry point
│   ├── controllers/
│   │   └── todo.controller.js       # Request handlers (CRUD logic)
│   ├── models/
│   │   └── todo.model.js            # Mongoose schema
│   └── routes/
│       └── todo.routes.js           # Route definitions
├── infra/
│   ├── terraform/
│   │   ├── main.tf                  # EC2, security group, key pair
│   │   ├── variables.tf             # Input variables
│   │   └── outputs.tf               # Public IP output
│   └── ansible/
│       ├── playbook.yml             # Install Docker, run containers
│       └── inventory.ini            # Server IP (generated after terraform apply)
├── nginx/
│   └── nginx.conf                   # Reverse proxy configuration
├── .github/
│   └── workflows/
│       └── deploy.yml               # CI/CD pipeline
├── Dockerfile                       # API container image
├── docker-compose.yml               # Multi-container orchestration
├── .dockerignore
├── .env.example
└── package.json
```
