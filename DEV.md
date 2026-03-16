# Development Guide

Personal step-by-step guide for building this project from scratch. Each stage documents what was done, which files were created, and how to verify it works.

---

## Quick Navigation

| Stage | Description | Status |
|-------|-------------|--------|
| [Stage 1](#stage-1--nodejs-rest-api) | Node.js REST API | ✅ Done |
| [Stage 2](#stage-2--dockerization) | Dockerfile + Docker Compose | ✅ Done |
| [Stage 3](#stage-3--remote-server-aws-ec2) | Terraform + Ansible on AWS | 🔲 Pending |
| [Stage 4](#stage-4--cicd-pipeline-github-actions) | CI/CD with GitHub Actions | 🔲 Pending |
| [Stage 5](#stage-5--nginx-reverse-proxy) | Nginx reverse proxy | 🔲 Pending |

---

## ✅ Stage 1 — Node.js REST API

### Goal
Build a REST API for a Todo List using Express and Mongoose. The API must expose 5 CRUD endpoints and connect to a MongoDB database.

### Files created
```
src/
├── server.js
├── controllers/todo.controller.js
├── models/todo.model.js
└── routes/todo.routes.js
package.json
.env
.env.example
.gitignore
```

### Steps

**1. Initialize the project**
```bash
mkdir multi-container-service && cd multi-container-service
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

**2. Configure npm scripts in `package.json`**
```json
"scripts": {
  "start": "node src/server.js",
  "dev": "nodemon src/server.js"
}
```

**3. Create the folder structure**
```bash
mkdir -p src/controllers src/models src/routes
```

**4. Create the Mongoose model (`src/models/todo.model.js`)**
```js
const mongoose = require('mongoose');

const todoSchema = new mongoose.Schema(
  {
    title:       { type: String, required: [true, 'Title is required'], trim: true },
    description: { type: String, trim: true, default: '' },
    completed:   { type: Boolean, default: false },
  },
  { timestamps: true }
);

module.exports = mongoose.model('Todo', todoSchema);
```

**5. Create the controller (`src/controllers/todo.controller.js`)**
```js
const Todo = require('../models/todo.model');

const getAllTodos  = async (req, res) => { ... };
const createTodo  = async (req, res) => { ... };
const getTodoById = async (req, res) => { ... };
const updateTodo  = async (req, res) => { ... };
const deleteTodo  = async (req, res) => { ... };

module.exports = { getAllTodos, createTodo, getTodoById, updateTodo, deleteTodo };
```

**6. Create the routes (`src/routes/todo.routes.js`)**
```js
const { Router } = require('express');
const { getAllTodos, createTodo, getTodoById, updateTodo, deleteTodo } = require('../controllers/todo.controller');

const router = Router();
router.get('/',      getAllTodos);
router.post('/',     createTodo);
router.get('/:id',   getTodoById);
router.put('/:id',   updateTodo);
router.delete('/:id', deleteTodo);

module.exports = router;
```

**7. Create the entry point (`src/server.js`)**
```js
require('dotenv').config();
const express  = require('express');
const mongoose = require('mongoose');
const todoRoutes = require('./routes/todo.routes');

const app      = express();
const PORT     = process.env.PORT     || 3000;
const MONGO_URI = process.env.MONGO_URI || 'mongodb://localhost:27017/todos';

app.use(express.json());
app.use('/todos', todoRoutes);
app.get('/health', (req, res) => res.status(200).json({ status: 'ok' }));

mongoose.connect(MONGO_URI)
  .then(() => app.listen(PORT, () => console.log(`Server running on port ${PORT}`)))
  .catch((err) => { console.error(err.message); process.exit(1); });
```

**8. Create `.env`**
```
PORT=3000
MONGO_URI=mongodb://localhost:27017/todos
```

### Verify

Start a local MongoDB (or use Docker for just the DB):
```bash
docker run -d -p 27017:27017 mongo:7
npm run dev
```

```bash
# Health check
curl http://localhost:3000/health
# Expected: {"status":"ok"}

# Create a todo
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Test todo"}'
# Expected: {"_id":"...","title":"Test todo","completed":false,...}

# List all todos
curl http://localhost:3000/todos
# Expected: [{"_id":"...","title":"Test todo",...}]
```

---

## ✅ Stage 2 — Dockerization

### Goal
Containerize the API and run both the API and MongoDB as Docker containers using Docker Compose. Data must persist after containers are stopped and restarted.

### Files created
```
Dockerfile
docker-compose.yml
.dockerignore
```

### Steps

**1. Create `.dockerignore`**
```
node_modules
npm-debug.log
.env
.git
.gitignore
```

> Prevents `node_modules` from being copied into the image (they will be installed inside the container).

**2. Create `Dockerfile`**
```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000
CMD ["node", "src/server.js"]
```

> `CMD` uses `node` (production). Docker Compose overrides this with `nodemon` for local development via the `command` key.

**3. Create `docker-compose.yml`**
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - MONGO_URI=mongodb://mongodb:27017/todos
    volumes:
      - ./src:/app/src       # hot-reload: local src mirrors container src
    command: npm run dev      # overrides CMD to use nodemon
    depends_on:
      - mongodb
    restart: unless-stopped

  mongodb:
    image: mongo:7
    volumes:
      - mongo_data:/data/db  # named volume = data survives docker compose down
    restart: unless-stopped

volumes:
  mongo_data:
```

**4. Build and start**
```bash
# From the project root (inside WSL)
docker compose up --build
```

> Note: use `docker compose` (with a space), not `docker-compose` (hyphen).
> The hyphenated version is the deprecated v1 standalone binary.

### Verify

**Functional test:**
```bash
# In a second WSL terminal while containers are running

curl http://localhost:3000/health
# Expected: {"status":"ok"}

curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Persistent todo"}'
# Note the _id returned

curl http://localhost:3000/todos
# Expected: array with the todo created above
```

**Persistence test (most important for this stage):**
```bash
# Stop and remove containers
docker compose down

# Start again (no --build needed)
docker compose up

# Data must still be there
curl http://localhost:3000/todos
# Expected: same todos as before — data survived the restart
```

**Inspect the volume:**
```bash
docker volume ls
# Expected: multi-container-service_mongo_data

docker volume inspect multi-container-service_mongo_data
```

---

## 🔲 Stage 3 — Remote Server (AWS EC2)

### Goal
Provision an EC2 instance on AWS using Terraform, then configure it with Ansible (install Docker, copy the docker-compose file, pull the image, run the containers).

### Prerequisites

Install inside WSL:
```bash
# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install && rm -rf awscliv2.zip aws/

# Configure AWS credentials (needs Access Key ID + Secret Access Key from IAM)
aws configure

# Terraform
sudo snap install terraform --classic

# Ansible
sudo apt update && sudo apt install ansible -y
```

**AWS setup before starting:**
1. Log into AWS Console → IAM → Create user with `AdministratorAccess` (or scoped EC2 permissions)
2. Generate Access Keys for that user
3. Run `aws configure` with those keys and your preferred region (e.g. `us-east-1`)
4. Generate an SSH key pair: `ssh-keygen -t ed25519 -f ~/.ssh/multi-container-key`

### Files to create
```
infra/
├── terraform/
│   ├── main.tf          # EC2 instance, security group, key pair
│   ├── variables.tf     # region, instance type, key path
│   └── outputs.tf       # public IP
└── ansible/
    ├── playbook.yml     # install Docker, run containers
    └── inventory.ini    # generated after terraform apply
```

### Steps

**1. Create `infra/terraform/variables.tf`**
```hcl
variable "aws_region"     { default = "us-east-1" }
variable "instance_type"  { default = "t2.micro" }
variable "public_key_path" { default = "~/.ssh/multi-container-key.pub" }
```

**2. Create `infra/terraform/main.tf`**
```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_key_pair" "deployer" {
  key_name   = "multi-container-key"
  public_key = file(var.public_key_path)
}

resource "aws_security_group" "api_sg" {
  name = "multi-container-sg"

  ingress { from_port = 22   to_port = 22   protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 80   to_port = 80   protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 3000 to_port = 3000 protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
  egress  { from_port = 0    to_port = 0    protocol = "-1"  cidr_blocks = ["0.0.0.0/0"] }
}

resource "aws_instance" "api_server" {
  ami                    = "ami-0c02fb55956c7d316"  # Amazon Linux 2 us-east-1
  instance_type          = var.instance_type
  key_name               = aws_key_pair.deployer.key_name
  vpc_security_group_ids = [aws_security_group.api_sg.id]

  tags = { Name = "multi-container-server" }
}
```

**3. Create `infra/terraform/outputs.tf`**
```hcl
output "server_ip" {
  value = aws_instance.api_server.public_ip
}
```

**4. Provision the server**
```bash
cd infra/terraform
terraform init
terraform plan
terraform apply
# Note the server_ip from the output
```

**5. Create `infra/ansible/inventory.ini`** (replace with the actual IP)
```ini
[api_server]
<SERVER_IP> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/multi-container-key
```

**6. Create `infra/ansible/playbook.yml`**
```yaml
- hosts: api_server
  become: true
  tasks:
    - name: Install Docker
      yum: name=docker state=present

    - name: Start Docker
      service: name=docker state=started enabled=true

    - name: Install Docker Compose plugin
      shell: |
        mkdir -p /usr/local/lib/docker/cli-plugins
        curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
          -o /usr/local/lib/docker/cli-plugins/docker-compose
        chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

    - name: Add ec2-user to docker group
      user: name=ec2-user groups=docker append=true

    - name: Copy docker-compose.yml
      copy: src=../../docker-compose.yml dest=/home/ec2-user/docker-compose.yml

    - name: Pull and start containers
      shell: docker compose up -d
      args: { chdir: /home/ec2-user }
```

**7. Run the playbook**
```bash
cd infra/ansible
ansible-playbook -i inventory.ini playbook.yml
```

### Verify

```bash
# SSH into the server
ssh -i ~/.ssh/multi-container-key ec2-user@<SERVER_IP>
docker ps   # api and mongodb containers should be running

# From your local machine
curl http://<SERVER_IP>:3000/health
# Expected: {"status":"ok"}

curl -X POST http://<SERVER_IP>:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Remote todo"}'
```

**Teardown (to avoid AWS charges):**
```bash
cd infra/terraform
terraform destroy
```

---

## 🔲 Stage 4 — CI/CD Pipeline (GitHub Actions)

### Goal
Automate the full deployment pipeline: on every push to `main`, build the Docker image, push it to Docker Hub, then SSH into the remote server and run `docker compose up`.

### Prerequisites

**Docker Hub:**
1. Create account at [hub.docker.com](https://hub.docker.com)
2. Create a repository named `multi-container-service`
3. Generate an Access Token: Account → Security → New Access Token

**GitHub Secrets** (Settings → Secrets → Actions):

| Secret | Value |
|--------|-------|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `SSH_HOST` | Public IP of the EC2 server |
| `SSH_USER` | `ec2-user` |
| `SSH_PRIVATE_KEY` | Contents of `~/.ssh/multi-container-key` |

### Files to create
```
.github/
└── workflows/
    └── deploy.yml
```

### Steps

**1. Push the project to GitHub**
```bash
git init  # if not done yet
git remote add origin https://github.com/<your-user>/multi-container-service.git
git add .
git commit -m "feat: add multi-container todo api"
git push -u origin main
```

**2. Create `.github/workflows/deploy.yml`**
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/multi-container-service:latest

  deploy:
    runs-on: ubuntu-latest
    needs: build-and-push
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /home/ec2-user
            docker compose pull
            docker compose up -d --remove-orphans
```

**3. Update `docker-compose.yml` to pull the image instead of building**

For the remote server, swap `build: .` for the published image:
```yaml
services:
  api:
    image: <your-dockerhub-username>/multi-container-service:latest
    # remove the 'build: .' line
```

> Keep a `docker-compose.dev.yml` locally with `build: .` for local development.

### Verify

```bash
# Push any change to main
git add . && git commit -m "test: trigger pipeline" && git push

# Watch the pipeline in GitHub → Actions tab
# After it completes (~2 min), verify on the server:
curl http://<SERVER_IP>:3000/health
```

---

## 🔲 Stage 5 — Nginx Reverse Proxy

### Goal
Add an Nginx container as a reverse proxy so the API is accessible on port 80 (standard HTTP) instead of port 3000. Required for domain-based access (`http://your_domain.com`).

### Files to create / modify
```
nginx/
└── nginx.conf          # new
docker-compose.yml      # add nginx service, remove api port exposure
```

### Steps

**1. Create `nginx/nginx.conf`**
```nginx
events {}

http {
  server {
    listen 80;

    location / {
      proxy_pass         http://api:3000;
      proxy_http_version 1.1;
      proxy_set_header   Host              $host;
      proxy_set_header   X-Real-IP         $remote_addr;
      proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    }
  }
}
```

**2. Update `docker-compose.yml`**

Add the `nginx` service and remove the direct port exposure from `api`:
```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
    restart: unless-stopped

  api:
    build: .
    # ports: remove the "3000:3000" line — api is no longer exposed directly
    environment:
      - PORT=3000
      - MONGO_URI=mongodb://mongodb:27017/todos
    depends_on:
      - mongodb
    restart: unless-stopped

  mongodb:
    image: mongo:7
    volumes:
      - mongo_data:/data/db
    restart: unless-stopped

volumes:
  mongo_data:
```

**3. Restart the stack**
```bash
docker compose down
docker compose up --build
```

### Verify

```bash
# API now accessible on port 80 (no port number needed)
curl http://localhost/health
# Expected: {"status":"ok"}

curl -X POST http://localhost/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Via nginx"}'

# Port 3000 should no longer be directly accessible
curl http://localhost:3000/health
# Expected: connection refused
```

**With a domain (production):**
```
# Point your domain's A record to the server's public IP
# Then access:
curl http://your_domain.com/health
```
