# Docker Networks Project - Two-Tier Flask Application

A simple two-tier application demonstrating Docker containerization and Docker networking.

The project consists of:

- Flask Backend
- MySQL Database
- Docker Bridge Network

Both services run in separate Docker containers and communicate using a custom Docker network.

---

# Tech Stack

- Python
- Flask
- MySQL
- Docker
- Docker Networking
- Linux

---

# Project Structure

```
two-tier-flask-app/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── templates/
├── static/
└── README.md
```

---

# Architecture

```
                +----------------------+
                |      Browser         |
                +----------+-----------+
                           |
                           |
                      Port 5000
                           |
                           |
                  +--------v--------+
                  | Flask Container |
                  |     Backend      |
                  +--------+--------+
                           |
                    Docker Network
                           |
                  MYSQL_HOST=mysql
                           |
                  +--------v--------+
                  | MySQL Container |
                  +-----------------+
```

---

# Prerequisites

Before running this project, make sure you have:

- Docker installed
- Git installed
- Internet connection

Verify Docker installation

```bash
docker --version
```

Verify Docker is running

```bash
docker ps
```

---

# Clone Repository

```bash
git clone https://github.com/deepak2k03/docker_networks_project.git
```

Go inside project

```bash
cd docker_networks_project
```

---

# Build Docker Image

Build the backend image

```bash
docker build -t two-tier-backend .
```

Verify image

```bash
docker images
```

---

# Create Docker Network

Create a custom bridge network

```bash
docker network create two-tier
```

Verify

```bash
docker network ls
```

---

# Run MySQL Container

```bash
docker run -d \
--name mysql \
--network two-tier \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=devops \
mysql
```

Verify container

```bash
docker ps
```

---

# Verify Database Creation

Enter MySQL container

```bash
docker exec -it mysql bash
```

Login

```bash
mysql -u root -p
```

Password

```
root
```

Show databases

```sql
SHOW DATABASES;
```

You should see

```
devops
```

Exit MySQL

```sql
exit;
```

Exit container

```bash
exit
```

---

# Run Backend Container

```bash
docker run -d \
--name backend \
--network two-tier \
-p 5000:5000 \
-e MYSQL_HOST=mysql \
-e MYSQL_USER=root \
-e MYSQL_PASSWORD=root \
-e MYSQL_DB=devops \
two-tier-backend
```

---

# Verify Running Containers

```bash
docker ps
```

Expected

```
mysql
backend
```

---

# Verify Docker Network

```bash
docker network inspect two-tier
```

You should see both

- mysql
- backend

connected to the network.

---

# Access Application

Open browser

```
http://localhost:5000
```

If deployed on a cloud VM

```
http://<PUBLIC_IP>:5000
```

---

# Useful Docker Commands

List containers

```bash
docker ps
```

List all containers

```bash
docker ps -a
```

View logs

```bash
docker logs backend
```

```bash
docker logs mysql
```

Enter backend container

```bash
docker exec -it backend bash
```

Enter MySQL container

```bash
docker exec -it mysql bash
```

Stop containers

```bash
docker stop backend mysql
```

Start containers

```bash
docker start backend mysql
```

Remove containers

```bash
docker rm backend mysql
```

Remove network

```bash
docker network rm two-tier
```

List Docker images

```bash
docker images
```

Remove image

```bash
docker rmi two-tier-backend
```

---

# Environment Variables

Backend container uses:

| Variable | Description |
|----------|-------------|
| MYSQL_HOST | MySQL container name |
| MYSQL_USER | Database username |
| MYSQL_PASSWORD | Database password |
| MYSQL_DB | Database name |

---

# What I Learned

- Building Docker images
- Running Docker containers
- Docker bridge networks
- Environment variables
- Container-to-container communication
- Docker DNS
- Port mapping
- Debugging Docker networking issues
- Connecting Flask with MySQL

---

# Future Improvements

- Docker Compose
- Jenkins CI/CD
- GitHub Actions
- Nginx Reverse Proxy
- Docker Volumes
- Kubernetes Deployment

---

# Author

Deepak Singh