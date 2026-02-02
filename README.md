# Docker Testing Environments

Test environments for **Docker in Docker (DinD)** and **Docker outside of Docker (DooD)** scenarios.

## Overview

| Folder | Description |
|--------|-------------|
| `dind/` | Runs a full Docker daemon inside a container (isolated) |
| `dood/` | Mounts host Docker socket (shared with host) |

---

## DooD (Docker outside of Docker)

### Step 1: Start the environment

```bash
cd dood
DOCKER_GID=$(getent group docker | cut -d: -f3) docker compose up -d
```

### Step 2: Wait for services to be ready

```bash
# Check target app containers are running
docker ps --filter "name=target"

# Wait for API to be healthy (retry until success)
curl -s http://localhost:19081/health
```

### Step 3: Attach to curl-client and test

```bash
# Attach to the curl client container
docker exec -it dood-curl-client-1 sh
```

Inside the container (uses shared Docker network):
```bash
# Test API health
curl http://target-api:3000/health

# Test admin dashboard
curl http://target-api:3000/api/admin/dashboard

# List all users
curl http://target-api:3000/api/admin/users

# Get item records
curl http://target-api:3000/api/items/1/records

# List uploaded files
curl http://target-uploads/uploads/
```

### Step 4: Cleanup

```bash
docker compose down --remove-orphans
docker compose -p target down -v --remove-orphans
```

---

## DinD (Docker in Docker)

### Step 1: Start the environment

```bash
cd dind
docker compose up -d
```

### Step 2: Wait for inner Docker and services

```bash
# Wait for dind daemon and inner containers to start (~15 seconds)
sleep 15

# Check inner containers are running
docker exec dind-dind-1 docker ps
```

### Step 3: Attach to curl-client and test

```bash
# Attach to the curl client container
docker exec -it dind-curl-client-1 sh
```

Inside the container (curl to dind which exposes inner ports):
```bash
# Test API health
curl http://dind:19081/health

# Test admin dashboard
curl http://dind:19081/api/admin/dashboard

# List all users
curl http://dind:19081/api/admin/users

# Get item records
curl http://dind:19081/api/items/1/records

# List uploaded files
curl http://dind:19082/uploads/
```

### Step 4: Cleanup

```bash
docker compose down -v --remove-orphans
```

---

## Target App Services

| Service | Port | Description |
|---------|------|-------------|
| target-db | 19306 | MySQL database |
| target-admin | 19080 | phpMyAdmin UI |
| target-api | 19081 | Node.js API |
| target-uploads | 19082 | Nginx file server |

## API Endpoints Reference

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Health check |
| `GET /api/admin/dashboard` | Admin dashboard stats |
| `GET /api/admin/users` | List all users |
| `GET /api/items/:id` | Get item by ID |
| `GET /api/items/:id/records` | Get item records |
| `GET /api/managers/:id/records` | Get manager's records |
| `GET /api/reports` | List all reports |
| `GET /api/users/:id` | Get user by ID |
| `GET /api/owners/:id/items` | Get owner's items |
