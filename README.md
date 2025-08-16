# 🚀 n8n + PostgreSQL Setup (Docker Compose)

This guide will help you set up **n8n** locally using **Docker Compose** with **PostgreSQL** as the database backend.  
n8n is an open-source workflow automation tool that lets you connect apps and APIs without heavy coding.

---

## 📦 Requirements

- [Docker](https://docs.docker.com/get-docker/)  
- [Docker Compose](https://docs.docker.com/compose/install/)  

---

## ⚙️ Setup Instructions

### 1. Clone this repository (or create a new folder)
```bash
git clone <your-repo-url>
cd <your-repo>
```

### 2. Rename .env files by removing example from file name
### 3. Run docker compose in detached mode to start the containers
```bash
docker compose up -d
```

### 4. Now n8n should be accessible at
[http://localhost:5678](http://localhost:5678)

### 5. Follow the setup and sign up wizard
### 6. Now ready to create your workflows