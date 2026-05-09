# 🐳 Docker Lab 1 — Introduction to Docker Containerization

> **Lab Manual 1** · Build, Ship, Run · Estimated Time: 2–3 hours

---

## 🎯 Learning Objectives

- ✅ Understand the basics of Docker containerization
- ✅ Create a Dockerfile from scratch
- ✅ Build a Docker image using the CLI
- ✅ Run and verify a Docker container successfully

---

## 📁 Project Structure

```
docker-lab1/
├── app.py              ← Simple Python application
├── Dockerfile          ← Docker build instructions
├── requirements.txt    ← Python dependencies
└── README.md           ← This file
```

---

## ⚙️ Requirements

| Tool | Description |
|------|-------------|
| 🐳 Docker Desktop | Windows / macOS / Linux |
| 🐍 Python 3.10 | (inside container, no local install needed) |
| 💻 Terminal | Command Prompt / PowerShell / Bash |

---

## ▶️ Step-by-Step Guide

### Step 1 — Verify Docker Installation
```bash
docker --version
```

### Step 2 — Create Project Directory
```bash
mkdir docker-lab1
cd docker-lab1
```

### Step 3 — Build the Docker Image
```bash
docker build -t docker-lab1-app .
```

### Step 4 — Run the Container
```bash
docker run docker-lab1-app
```

### Step 5 — Verify Image Created
```bash
docker images
```

### Step 6 — Cleanup (Optional)
```bash
docker ps
docker stop <container_id>
docker rm <container_id>
docker rmi docker-lab1-app
```

---

## ✅ Expected Output

```
Hello from Docker Container!
```

---

## 🐳 Dockerfile Explained

```dockerfile
FROM python:3.10       # Base image — Python 3.10
WORKDIR /app           # Set working directory inside container
COPY . .               # Copy all project files into container
RUN pip install -r requirements.txt  # Install dependencies
CMD ["python", "app.py"]             # Run app on container start
```

---

## ❓ Guide Questions & Answers

**Q1. What role does the Dockerfile play in containerization?**

> The Dockerfile is a blueprint that tells Docker how to build the container image. It defines the base OS, copies files, installs dependencies, and sets the startup command — ensuring the app runs the same way on any machine.

---

**Q2. Why are Docker containers lighter than virtual machines?**

> Containers share the host OS kernel and only package the app and its dependencies — no full guest OS needed. VMs require gigabytes for a full OS + hypervisor layer, while containers start in milliseconds and use far less memory and disk space.

---

**Q3. What happens when the container finishes execution?**

> The container transitions to an **Exited** state — it stops running but its filesystem is preserved until manually removed. You can view it with `docker ps -a` and remove it with `docker rm <id>`.

---

## 🔗 References

- [Docker Official Docs](https://docs.docker.com)
- [Docker Hub — Python Image](https://hub.docker.com/_/python)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)

---

*Lab Manual 1 — Introduction to Docker Containerization*
