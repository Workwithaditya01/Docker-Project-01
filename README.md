
# 🐳 Dockerized MERN Memories Application

A production-ready **Dockerized MERN (MongoDB, Express.js, React, Node.js)** application demonstrating how to containerize a full-stack web application using **Docker**, **Docker Compose**, **Multi-Stage Docker Builds**, and **Nginx**.

This project showcases how multiple containers communicate using Docker networking while maintaining persistent database storage through Docker volumes. It follows production-ready practices such as optimized images, health checks, restart policies, and container orchestration.

---

## 📖 Project Overview

This application consists of three independent services managed by Docker Compose:

- 🌐 **Client** – React application served by Nginx
- ⚙️ **Server** – Express.js REST API
- 🍃 **Database** – MongoDB with persistent storage

All services are connected through a custom Docker bridge network, allowing seamless communication between containers.

---

# 🏗️ Architecture

```text
                        +----------------------+
                        |      Web Browser     |
                        +----------+-----------+
                                   |
                        http://localhost:3000
                                   |
                                   ▼
                    +-------------------------------+
                    |      React + Nginx            |
                    |      Client Container         |
                    +---------------+---------------+
                                    |
                           Docker Bridge Network
                                    |
                    +---------------+---------------+
                    |                               |
                    ▼                               ▼
          +----------------------+      +----------------------+
          | Express API Server   | ---> |     MongoDB          |
          | memories-server      |      |   memories-mongo     |
          +----------------------+      +----------------------+
```

---

# 🚀 Features

- ✅ Dockerized MERN Stack
- ✅ Multi-Stage Docker Builds
- ✅ Docker Compose Orchestration
- ✅ Nginx Production Server
- ✅ MongoDB Persistent Storage
- ✅ Custom Docker Network
- ✅ Health Checks
- ✅ Restart Policies
- ✅ Lightweight Production Images
- ✅ Environment Variable Support

---

# 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Frontend | React |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Web Server | Nginx |
| Containerization | Docker |
| Orchestration | Docker Compose |

---

# 📁 Project Structure

```text
dockerized-mern-app/
│
├── client/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── ...
│
├── server/
│   ├── Dockerfile
│   ├── package.json
│   └── ...
│
├── docker-compose.yml
├── .dockerignore
├── .env
└── README.md
```

---

# 📄 Configuration Files

| File | Description |
|------|-------------|
| `docker-compose.yml` | Defines all application services, networking, volumes, environment variables, and container orchestration. |
| `client/Dockerfile` | Multi-stage Dockerfile that builds the React application and serves it using Nginx. |
| `client/nginx.conf` | Custom Nginx configuration for serving the React application and handling client-side routing. |
| `server/Dockerfile` | Multi-stage Dockerfile for the Express.js backend with production optimization and health checks. |
| `.dockerignore` | Excludes unnecessary files from the Docker build context. |
| `.env` | Stores environment variables used by the application. |

---

# 🐳 Docker Compose Services

Docker Compose creates and manages the following services:

| Service | Build/Image | Description |
|----------|-------------|-------------|
| **client** | `client/Dockerfile` | React frontend served by Nginx |
| **server** | `server/Dockerfile` | Express.js backend API |
| **mongo** | `mongo:7` | MongoDB database |

---

# 🏗️ Dockerfiles Overview

## 📦 Client Dockerfile

The frontend uses a **multi-stage Docker build**.

### Build Stage

- Uses the official Node.js Alpine image
- Installs dependencies
- Builds the React application
- Generates an optimized production build

### Production Stage

- Uses the lightweight Nginx Alpine image
- Copies only the production build
- Serves static files
- Includes a custom Nginx configuration

---

## ⚙️ Server Dockerfile

The backend also uses a **multi-stage Docker build**.

### Build Stage

- Installs dependencies using `npm ci`
- Builds the application
- Optimizes dependency caching

### Production Stage

- Copies only production dependencies
- Runs as a non-root user
- Includes Docker Health Checks
- Exposes port **5000**

---

## 📝 docker-compose.yml

The Compose file is responsible for:

- Building Docker images
- Creating containers
- Pulling the MongoDB image
- Creating a custom Docker bridge network
- Creating persistent Docker volumes
- Managing environment variables
- Defining service dependencies
- Mapping ports
- Automatically restarting failed containers

---

# 🌐 Docker Networking

Docker Compose creates a custom bridge network.

```
Client
   │
   ▼
Server
   │
   ▼
MongoDB
```

Instead of using `localhost`, the backend connects to MongoDB using:

```text
mongodb://root:password@mongo:27017/memories
```

Docker automatically resolves the hostname `mongo` to the MongoDB container.

---

# 💾 Persistent Storage

MongoDB stores its data inside a named Docker volume.

```yaml
volumes:
  mongo-data:
```

This ensures database data remains safe even if the MongoDB container is deleted.

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/your-username/dockerized-mern-app.git

cd dockerized-mern-app
```

---

## Build Docker Images

```bash
docker compose build
```

---

## Start Containers

```bash
docker compose up
```

Run in detached mode:

```bash
docker compose up -d
```

---

## View Running Containers

```bash
docker compose ps
```

---

## View Logs

```bash
docker compose logs
```

View logs of a specific service:

```bash
docker compose logs server

docker compose logs client

docker compose logs mongo
```

---

## Stop Containers

```bash
docker compose down
```

---

## Remove Containers, Networks and Volumes

```bash
docker compose down -v
```

---

## Rebuild Images

```bash
docker compose up --build
```

---

# 🌐 Application URLs

| Service | URL |
|----------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000 |

> **Note:** Visiting `http://localhost:5000` may display **Cannot GET /** if no root (`/`) route is defined. This is expected behavior for many Express APIs.

---

# 📚 Docker Concepts Demonstrated

- Docker Images
- Docker Containers
- Docker Compose
- Multi-Stage Docker Builds
- Docker Networks
- Docker Volumes
- Port Mapping
- Environment Variables
- Restart Policies
- Health Checks
- Production Image Optimization
- Nginx Reverse Proxy
- Container Orchestration

---

# 📸 Screenshots

Add screenshots of your application here.

```text
screenshots/
├── homepage.png
├── docker-compose-up.png
├── docker-ps.png
├── frontend.png
└── backend.png
```

---

# 🎯 Learning Outcomes

This project helped me gain hands-on experience with:

- Containerizing full-stack MERN applications
- Writing production-ready Dockerfiles
- Creating optimized multi-stage builds
- Docker Compose orchestration
- Managing multiple containers
- Working with Docker networking
- Using Docker volumes for persistent storage
- Serving React applications with Nginx
- Using health checks
- Managing environment variables
- Troubleshooting Docker containers

---

# 🚀 Future Improvements

- CI/CD using GitHub Actions
- Push images to Docker Hub
- Deploy on AWS EC2
- Reverse Proxy using Nginx
- HTTPS with Let's Encrypt
- Kubernetes Deployment
- Monitoring with Prometheus & Grafana
- Logging with Grafana Loki

---

# 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Aditya Sondekar**

📌 This project was built as part of my **90 Days of DevOps Challenge** to gain practical experience with Docker, containerization, and production-ready deployment practices.

If you found this project helpful, consider giving it a ⭐ on GitHub!
=======
