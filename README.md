# Gateway Guard

**Gateway Guard** is a security and orchestration layer built on **Spring Cloud Gateway**.  
It provides dynamic filtering, request validation, and observability for enterprise microservices.  
Includes a minimal **Next.js admin panel** to configure rules at runtime.

---

## 🚀 Tech Stack

- **Backend Framework**: Spring Boot 3.x + Spring Cloud Gateway
- **Language**: Java 21
- **Database / Config Store**: PostgreSQL (or Redis for fast lookups)
- **Auth**: JWT validation, role/claim based access
- **Filters**:
  - Referer allow/deny list
  - JWT claims validation
  - Rate limiting (Redis)
  - CORS & header manipulation
- **Observability**: Micrometer, Prometheus, Grafana
- **Admin Panel**: Next.js + Tailwind (optional, separate package)
- **Containerization**: Docker / Docker Compose
- **Testing**: JUnit 5 + Testcontainers

---

## 📂 Project Structure

```
gateway-guard/
├─ gateway/                         # Spring Cloud Gateway app
│  ├─ src/main/java/com/tonisilvan/gateway/
│  └─ src/test/java/com/tonisilvan/gateway/
├─ admin-panel/                     # (optional) Next.js UI for rule management
├─ docker-compose.yml                # PostgreSQL + Redis + Grafana/Prometheus
├─ pom.xml
└─ README.md
```

---

## 🔐 Features

- JWT validation filter (access/refresh tokens, claims, expiry)
- Referer filter (allow/deny based on config)
- Rate limiting filter (Redis)
- CORS + header rewriting
- Dynamic configuration (DB or config service)
- Observability: metrics, traces, dashboards
- API docs with Swagger/OpenAPI
- Admin Panel (Next.js) to manage rules and view metrics

---

## 🧪 Testing

- Unit tests with JUnit & Mockito
- Integration tests with Testcontainers (Postgres, Redis)
- Contract tests for filters
- CI: GitHub Actions

Run tests:
```bash
mvn test
```

---

## ⚙️ Getting Started

### Prerequisites
- Java 21+
- Maven 3.9+
- Docker & Docker Compose

### Clone and build
```bash
git clone https://github.com/tonisilvan/gateway-guard.git
cd gateway-guard
mvn clean install
```

### Run locally
```bash
mvn spring-boot:run -pl gateway
# Gateway available at http://localhost:8080
```

### Run with Docker Compose
```bash
docker-compose up --build
# Gateway → http://localhost:8080
# Prometheus → http://localhost:9090
# Grafana → http://localhost:3000
```

---

## 🔗 Example Endpoints

- `POST /auth/validate` → validate JWT token via filter
- `GET /metrics` → Prometheus metrics
- `GET /actuator/health` → health check

---

## 📜 Roadmap

- [ ] Extend admin panel with CRUD for filter rules
- [ ] Add distributed tracing (OpenTelemetry + Jaeger)
- [ ] Add more filters (IP allow/deny, body size limits)
- [ ] Kubernetes manifests (Helm)

---

## 📄 License

MIT © Toni Silván
