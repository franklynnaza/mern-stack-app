# MERN Stack Docker Compose Setup

This project containerizes a full MERN (MongoDB, Express, React, Node.js) application using Docker and Docker Compose. It enables easy development, deployment, and orchestration of a scalable microservice-style architecture.

## Project Structure
<pre>
MERN-docker-compose/
├── backend/ # Node.js + Express backend
│ ├── Dockerfile
│ ├── package.json
│ ├── package-lock.json
│ ├── server.js
│ ├── routes/
│ ├── models/
│ └── config/db.js
├── frontend/ # React + Vite frontend
│ ├── Dockerfile
│ ├── package.json
│ ├── package-lock.json
│ ├── vite.config.js
│ ├── public/
│ └── src/
│ ├── main.jsx
│ ├── App.jsx
│ ├── components/
│ ├── pages/
│ └── styles/
├── docker-compose.yml # Multi-container orchestration
├── .gitignore
└── README.md
</pre>


## Containers Overview

- **MongoDB**: Official `mongo` image, exposed on port `27017`, used as the backend's database.
- **Backend**: Custom Node.js + Express app. Depends on MongoDB.
- **Frontend**: Custom React + Vite app. Depends on the backend.

Each service is connected using a shared Docker bridge network defined in the Compose file.

## Prerequisites

- Docker Engine
- Docker Compose (v2+)
- Internet connectivity for pulling base images

## Infrastructure Design

This setup uses Docker Compose for local orchestration. Containers are loosely coupled and stateless, with MongoDB using a named volume (`mongo-data`) to persist data across restarts.

Docker networks are used to ensure proper inter-container communication:
- `mern-network` is a user-defined bridge network connecting all services.

No external cloud infrastructure or orchestration tools (like Kubernetes) are involved in this setup. This is a standalone, local environment suitable for dev/test pipelines.

## Networking and Port Mapping

| Service   | Container Port | Host Port | Notes                  |
|-----------|----------------|-----------|------------------------|
| MongoDB   | 27017          | 27017     | Database access        |
| Backend   | 5000           | 5000      | Express server         |
| Frontend  | 5173           | 5173      | React/Vite development |

## Volumes

- **mongo-data**: Named volume mounted at `/data/db` inside the MongoDB container.

## Build and Deployment

To initialize and deploy the stack:

1. Clone the repository
2. Navigate to the root directory
3. Run `docker compose up --build` (not shown here as this is a DevOps-focused README)

Services will be automatically built from their respective Dockerfiles and launched within a shared network.

## Environment Variables

Environment variables like `MONGO_URI` are configured directly in `docker-compose.yml` for simplicity. In production, a `.env` file or secret manager should be used for secure and dynamic configuration.

## Logging and Monitoring

Logs can be accessed via Docker Compose logs per service. No centralized logging solution is included. For production, integration with ELK/EFK stacks or third-party tools like Datadog or Prometheus is recommended.

## Persistence

- MongoDB persists data using a named volume.
- Backend and frontend containers are stateless and disposable.

## Scaling Strategy

This setup is optimized for single-node local development. For scaling in production:
- Use Kubernetes or ECS for orchestration
- Replace Docker volumes with cloud-native persistent storage
- Use a reverse proxy like Nginx or Traefik
- Integrate with CI/CD pipelines

## Security Considerations

- No TLS or auth is enabled for MongoDB (intended for local use only)
- Containers run as root (can be hardened with non-root users and Docker security profiles)
- No external secrets manager is integrated

## Author Note

This setup is prepared and maintained by a DevOps/Cloud Engineer to support development and testing of containerized microservices. The focus is on clean infrastructure, reproducibility, and future portability to cloud-native platforms.

trigger test
