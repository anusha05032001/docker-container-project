
# Dockerized Static HTML App

A beginner DevOps project that demonstrates how to containerize a simple static HTML website using Docker and Nginx.

---

# Project Overview

This project shows how to:

- Create a simple HTML application
- Write a Dockerfile
- Build a Docker image
- Run the application inside a Docker container
- Expose the application using port mapping

The application is served using the lightweight Nginx web server.

---

# Technologies Used

- Docker
- Nginx
- HTML
  
---

# Project Structure

```text
docker-html-app/
│
├── index.html
└── Dockerfile
```

# Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
```

---

# How to Run the Project

## Step 1 — Clone Repository

```bash
git clone <your-github-repo-link>
cd docker-html-app
```

---

## Step 2 — Build Docker Image

```bash
docker build -t my-html-app .
```

---

## Step 3 — Run Docker Container

```bash
docker run -d -p 8080:80 --name html-container my-html-app
```

---

# Access Application

Open browser and visit:

```bash
http://localhost:8080
```

---

# Docker Commands Used

## View Running Containers

```bash
docker ps
```

## Stop Container

```bash
docker stop html-container
```

## Start Container

```bash
docker start html-container
```

## Remove Container

```bash
docker rm -f html-container
```

## View Docker Images

```bash
docker images
```

---

# Concepts Learned

Through this project, I learned:

- Docker basics
- Docker images and containers
- Dockerfile instructions
- Port mapping
- Container lifecycle management
- Static web hosting using Nginx
- Basic DevOps workflow

---

# Future Improvements

- Add CSS and JavaScript files
- Dockerize a Node.js or Flask application
- Use Docker Compose
- Deploy on AWS EC2
- Add CI/CD pipeline using GitHub Actions
- Learn Kubernetes basics

---
