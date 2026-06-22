# Real-time Chat App — Microservices Architecture

A WhatsApp-style group chat application built with a **microservices architecture**. Three independent Node.js services communicate via Redis Pub/Sub for real-time messaging.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                    CLIENT (React)                │
└──────────────────────┬──────────────────────────┘
                       │ HTTP / WebSocket
                  ┌────▼────┐
                  │  NGINX  │  (Reverse Proxy)
                  └────┬────┘
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
 ┌─────────────┐ ┌──────────┐ ┌────────────────┐
 │ auth-service│ │chat-serv.│ │notif-service   │
 │  :3001      │ │  :3002   │ │  :3003         │
 └──────┬──────┘ └────┬─────┘ └───────┬────────┘
        │              │               │
        └──────────────▼───────────────┘
                  ┌─────────┐
                  │  REDIS  │  (Pub/Sub + Cache)
                  └────┬────┘
                  ┌────▼────┐
                  │ MONGODB │
                  └─────────┘
```

## Services

| Service | Port | Responsibility |
|---------|------|---------------|
| `auth-service` | 3001 | User registration, login, JWT issuance & validation |
| `chat-service` | 3002 | WebSocket connections, message storage, room management |
| `notification-service` | 3003 | Real-time notifications via Redis Pub/Sub |
| `client` | 3000 | React frontend |

## Tech Stack

- **Backend:** Node.js + Express.js (×3 microservices)
- **Real-time:** Socket.io + Redis Pub/Sub
- **Database:** MongoDB (messages & users)
- **Cache/Queue:** Redis
- **Auth:** JWT (access + refresh tokens)
- **Containerisation:** Docker + Docker Compose
- **CI/CD:** GitHub Actions → AWS EC2
- **Proxy:** Nginx

## Quick Start

```bash
# Clone and start all services
git clone https://github.com/Shakti2273/realtime-chat-microservices
cd realtime-chat-microservices

# Copy env files
cp auth-service/.env.example auth-service/.env
cp chat-service/.env.example chat-service/.env
cp notification-service/.env.example notification-service/.env

# Start everything with Docker Compose
docker-compose up --build
```

Open http://localhost:3000

## Environment Variables

**auth-service/.env**
```
PORT=3001
MONGO_URI=mongodb://mongo:27017/chatauth
JWT_SECRET=your_jwt_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
REDIS_URL=redis://redis:6379
```

**chat-service/.env**
```
PORT=3002
MONGO_URI=mongodb://mongo:27017/chatmessages
JWT_SECRET=your_jwt_secret_here
REDIS_URL=redis://redis:6379
```

## Key Features

- JWT authentication with access + refresh token rotation
- Real-time messaging via Socket.io
- Redis Pub/Sub syncs messages across chat-service instances (<10ms latency)
- Group room creation and management
- Message read receipts
- Online/offline presence indicators
- Dockerised — each service is independently scalable
- GitHub Actions CI/CD pipeline

## Outcomes

- **3 independent microservices** — scale bottlenecks independently
- **Redis Pub/Sub** syncs messages across instances in <10ms
- **Full CI/CD pipeline** deploys to AWS EC2 on push to `main`
- **Docker Compose** orchestrates 5 containers (3 services + Redis + MongoDB)

---

**Shakti Swarup Dash** · [GitHub](https://github.com/Shakti2273) · [LinkedIn](https://linkedin.com/in/shakti-swarup-dash-753b48316)
