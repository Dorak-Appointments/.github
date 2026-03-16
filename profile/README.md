# 🗓️ Dorak Appointments Ecosystem

Welcome to the **Dorak Appointments** organization. We build high-performance, distributed, and event-driven appointment booking solutions.

## 🎯 Architecture Philosophy
Dorak is designed for scale and resilience using a **Service-per-Prefix** routing strategy and an **Event-Driven** asynchronous core. 

- **Messaging:** SNS/SQS Fan-out (Transactional Outbox).
- **Reactivity:** Server-Sent Events (SSE) for real-time UI updates.
- **Observability:** Full LGTM Stack (Loki, Grafana, Tempo, Prometheus).

## 🏗️ The Orchestrator
Everything starts with **`dorak-local-dev`**. It provides the Docker Compose environment, LocalStack (AWS emulation), and the Nginx Gateway that routes traffic to our polyglot services.

## 📡 Service Registry

| Path Prefix | Service | Language | Responsibility |
| :--- | :--- | :--- | :--- |
| `/api/v1/stores` | `dorak-stores` | Go | Admin/Booking Core, PostGIS + Redis |
| `/api/v1/auth` | `dorak-customers` | Go | Identity, Profile Sync & RBAC |
| `/api/v1/notifications`| `dorak-notifications`| Go | Messaging, Push Delivery & MongoDB |
| `/api/v1/analytics` | `dorak-analytics` | Go | Insights Engine, Redis Counters |
| `/api/v1/search` | `dorak-search` | Go | Geospatial & Full-text discovery |

## 🖥️ Frontend Layer
- **Dorak Mobile:** Flutter (Riverpod + GoRouter) with RTL support.
- **Dorak Web:** React 19 (Vite + Tailwind v4) administrative dashboard.

## 🛠️ Technology Stack
- **Languages:** Go, Dart (Flutter), TypeScript (React).
- **Databases:** PostGIS, MongoDB, Redis.
- **Infrastructure:** Docker, Nginx, LocalStack, OpenTelemetry.
- **Telemetry:** Grafana, Prometheus, Loki, Tempo.

---
*Built for speed, consistency, and reliability.*
