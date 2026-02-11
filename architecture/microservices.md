# Microservices Architecture

## 1. Overview

This project follows a polyglot microservices architecture to ensure:

- Clear separation of concerns
- Independent scalability
- Technology specialization per service
- Improved learning across multiple ecosystems
- Production-ready distributed system design

Each service owns its domain logic and database responsibilities.

The system is accessed through a central API Gateway.

---

## 2. High-Level Architecture

Frontend (Web + Mobile)
        |
        v
API Gateway (Node.js)
        |
--------------------------------------------------------
| Auth | Task | Collaboration | Location | Analytics |
--------------------------------------------------------

Services communicate via REST or gRPC.
Authentication is handled via JWT propagated across services.

---

## 3. Services Breakdown

---

### 3.1 API Gateway (Node.js)

**Purpose**
- Single entry point
- Request routing
- Authentication validation
- Rate limiting
- Aggregation layer (BFF)

**Tech Stack**
- Node.js
- NestJS
- Redis (caching)
- JWT Authentication

**Responsibilities**
- Validate tokens
- Forward requests to services
- WebSocket handling
- API composition

---

### 3.2 Authentication & User Service (Node)

**Purpose**
Manages identity and role-based access control.

**Tech Stack**
- Node
- PostgreSQL
- Redis

**Responsibilities**
- User registration/login
- Role assignment (Head, Lead, Volunteer)
- Permission enforcement
- Profile management

**Owns Database Tables**
- users
- roles
- permissions
- departments

---

### 3.3 Task / Issue Service (Node)

**Purpose**
Core business logic for task management.

**Tech Stack**
- Node
- PostgreSQL
- Celery (background jobs)

**Responsibilities**
- Issue CRUD
- Subtasks
- Status workflows
- Priority & complexity
- Department transfers
- Scheduled tasks

**Owns Database Tables**
- issues
- subtasks
- issue_status_history
- assignments

---

### 3.4 Collaboration Service (Node.js)

**Purpose**
Handles communication and real-time updates.

**Tech Stack**
- Node.js
- Socket.IO
- MongoDB
- Redis (pub/sub)

**Responsibilities**
- Task comments
- Mentions
- Group chats
- Direct messaging
- Real-time updates

---

### 3.5 Location Service (Go)

**Purpose**
High-performance real-time location tracking.

**Tech Stack**
- Go (Gin/Fiber)
- Redis (in-memory geo storage)
- PostgreSQL (history)

**Responsibilities**
- Store latest GPS coordinates
- Geo queries (nearby users)
- Location history storage
- Leader map view data

---

### 3.6 Analytics & Reporting Service (Java)

**Purpose**
Compute productivity metrics and reports.

**Tech Stack**
- Java
- Spring Boot
- PostgreSQL

**Responsibilities**
- Weekly productivity stats
- Complexity breakdown
- Department performance
- Aggregated dashboards

---

### 3.7 Notification Service (Go or Node.js)

**Purpose**
Asynchronous notifications and reminders.

**Tech Stack**
- Go / Node.js
- Redis
- BullMQ / custom worker

**Responsibilities**
- Email alerts
- Push notifications
- Deadline reminders
- Event-based notifications

---

## 4. Communication Strategy

### Internal Communication
- REST (initial phase)
- gRPC (advanced phase)
- JWT token propagation

### Event-Driven (Future Enhancement)
- Kafka or RabbitMQ
- Domain events (TaskCreated, TaskCompleted, etc.)

---

## 5. Data Ownership Principle

Each service:
- Owns its database
- Does NOT directly query other service databases
- Communicates via APIs only

This prevents tight coupling.

---

## 6. Scalability Strategy

Services can scale independently:

- Task service scales with task volume
- Location service scales with active users
- Analytics scales during reporting spikes

Horizontal scaling via containers.

---

## 7. Deployment Model

Each service runs as a separate container:

- Dockerized services
- Orchestrated via Kubernetes (future)
- Deployed via CI/CD pipeline

---

## 8. Design Goals

- High cohesion within services
- Loose coupling between services
- Clear domain ownership
- Cloud-native deployment
- Polyglot learning architecture

---

## 9. Summary

This microservices architecture enables:

- Real-time collaboration
- Scalable task management
- Location-aware coordination
- Analytical insight generation
- Distributed system learning experience
