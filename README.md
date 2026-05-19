# ggj-pro-social: Professional Social Media Application

A highly scalable professional social media platform designed for billions of users.

## Architecture

This project follows a microservices architecture to ensure horizontal scalability and fault tolerance.

### Core Services
- **[User Service](./ggj-user-service)**: Manages authentication (JWT) and user profiles.
- **[Connection Service](./ggj-connection-service)**: Manages professional connections and follower graphs.
- **[Content Service](./ggj-content-service)**: Manages posts, comments, and media.
- **[Feed Service](./ggj-feed-service)**: Generates personalized timelines using a fan-out-on-write strategy.
- **[Infrastructure](./ggj-pro-social-infra)**: Shared Kubernetes manifests, Helm charts, and global configurations.

### Tech Stack
- **Backend**: Node.js, TypeScript
- **Database**: PostgreSQL (Core), Redis (Cache), Kafka (Messaging)
- **Containerization**: Docker
- **Orchestration**: Kubernetes (K8s)

## Roadmap
1. [x] Phase 1: Repository Setup & Planning
2. [ ] Phase 2: Core Service Implementation (Current)
3. [ ] Phase 3: Event-Driven Scaling (Kafka/Redis)
4. [ ] Phase 4: K8s Deployment & Helm Charts

## Development
Each service is developed in its own repository with the `ggj-` prefix. Jules AI agents are currently initializing the core services.
