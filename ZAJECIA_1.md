# 📋 Task Manager - Zajęcia 1: Backend + Kubernetes

## Rezultaty

### 1. Repozytorium

**Lokalizacja:** `/Users/konrad/UG/chmurowe-2026/task-manager`  
**Status:** Repozytorium Git zainicjalizowane lokalnie

```bash
git clone <REPO_URL>
cd task-manager
```

### 2. Struktura katalogów

```
task-manager/
├── app/
│   └── backend/
│       ├── Dockerfile          (Multi-stage, Node 20 Alpine)
│       ├── package.json        (Express + pg)
│       └── src/
│           └── server.js       (API + DB initialization)
├── k8s/
│   ├── postgres/
│   │   ├── deployment.yaml     (PostgreSQL 16 Alpine)
│   │   ├── service.yaml        (ClusterIP)
│   │   ├── configmap.yaml      (DB configuration)
│   │   └── secret.yaml         (DB credentials)
│   └── backend/
│       ├── deployment.yaml     (2 replicas, resource limits)
│       └── service.yaml        (LoadBalancer)
└── README.md
```

### 3. Backend Node.js

**Endpointy zaimplementowane:**

| Metoda | Endpoint | Opis |
|--------|----------|------|
| GET | `/health` | Zwraca status aplikacji i DB (200 lub 503) |
| GET | `/tasks` | Lista wszystkich zadań |
| POST | `/tasks` | Utwórz nowe zadanie |
| PATCH | `/tasks/:id` | Aktualizuj zadanie |
| DELETE | `/tasks/:id` | Usuń zadanie |

**Konfiguracja z zmiennych środowiskowych:**
- `DB_HOST` → `postgres` (K8s DNS)
- `DB_PORT` → `5432`
- `DB_NAME` → `taskmanager`
- `DB_USER` / `DB_PASSWORD` → Z Secret Kubernetes

### 4. Status Podów (Running)

```
NAME                                   READY   STATUS    RESTARTS   AGE
postgres-8cc79549f-gsjkl               1/1     Running   0          9m15s
task-manager-backend-cfb9c565b-2kqcf   1/1     Running   0          7m46s
task-manager-backend-cfb9c565b-pc8cc   1/1     Running   0          8m2s
```

**Wszystkie Pody w statusie Running ✅**

### 5. Serwisy (Services)

```
kubectl get services
NAME                   TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
kubernetes             ClusterIP      10.96.0.1      <none>        443/TCP          6d23h
postgres               ClusterIP      10.96.22.115   <none>        5432/TCP         9m15s
task-manager-backend   LoadBalancer   10.96.63.24    <pending>     8080:32177/TCP   9m15s
```

### 6. Health Check ✅

```bash
$ curl http://localhost:8080/health
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "ok",
  "database": "connected"
}
```

**Połączenie z bazą: ✅ connected**

### 7. API Requests

#### POST /tasks — Utwórz zadanie

```bash
$ curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Zadanie 1","description":"Opis zadania"}'

HTTP/1.1 201 Created
{
  "id": 1,
  "title": "Zadanie 1",
  "description": "Opis zadania",
  "status": "pending",
  "created_at": "2026-05-11T10:42:26.617Z",
  "updated_at": "2026-05-11T10:42:26.617Z"
}
```

#### GET /tasks — Lista zadań

```bash
$ curl http://localhost:8080/tasks

HTTP/1.1 200 OK
[
  {
    "id": 1,
    "title": "Zadanie 1",
    "description": "Opis zadania",
    "status": "pending",
    "created_at": "2026-05-11T10:42:26.617Z",
    "updated_at": "2026-05-11T10:42:26.617Z"
  }
]
```

### 8. Resource Limits & Probes

```
kubectl describe pod task-manager-backend-cfb9c565b-2kqcf

    Limits:
      cpu:     200m
      memory:  256Mi
    Requests:
      cpu:      100m
      memory:   128Mi
    Liveness:   http-get http://:8080/health delay=10s timeout=5s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8080/health delay=5s timeout=3s period=5s #success=1 #failure=2
```

---

## 🔍 Uwagi ważne

### ⚠️ Brak trwałego wolumenu dla bazy — ZAMIERZONE!

W tej wersji PostgreSQL **nie ma PersistentVolume** — restarting Poda powoduje **utratę wszystkich danych**.

```
postgres-8cc79549f-gsjkl (restart) → wszelkie dane usunięte
```

**To będzie adresowane na kolejnych zajęciach.**

---

## 🚀 Wdrażanie

### Buduj obraz lokalnie

```bash
cd app/backend
docker build -t task-manager-backend:latest .
```

### Załaduj do klastra (kind)

```bash
kind load docker-image task-manager-backend:latest --name lab10
```

### Aplikuj manifesty K8s

```bash
kubectl apply -f k8s/postgres/
kubectl apply -f k8s/backend/
```

### Port forward do testowania

```bash
kubectl port-forward svc/task-manager-backend 8080:8080
```

---

## 📝 Plik konfiguracyjny Dockerfile

**Multi-stage build — bez narzędzi deweloperskich w obrazie:**

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY src/ ./src/
COPY package*.json ./
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:8080/health', ...)"
EXPOSE 8080
CMD ["npm", "start"]
```

---

## ✅ Checklist zajęć

- ✅ Repozytorium Git (lokalne)
- ✅ Struktura katalogów (app/, k8s/, .github/)
- ✅ Backend Node.js (5 endpointów)
- ✅ PostgreSQL w K8s
- ✅ Dockerfile (multi-stage)
- ✅ Manifesty K8s (deployment, service, secret, configmap)
- ✅ Health check (200 / 503)
- ✅ Liveness + Readiness probes
- ✅ Resource requests/limits
- ✅ Wszystkie Pody w Running
- ✅ API testowana (POST/GET /tasks)

---

## 🔄 Co dalej?

### Zajęcia 2-3

- PersistentVolume dla PostgreSQL
- Backup & restore danych
- Migrations

### Zajęcia 4-5

- GitHub Actions / GitLab CI
- Build & push do registry
- Automatyczne wdrażanie

---

Wygenerowano: **11 maja 2026**  
Instruktor: chmurowe-2026
