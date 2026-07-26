# Production Scale Architecture
## URL Audit Service

Author: Harshit Chauhan

Version: 1.0

# Problem Statement

The existing Page Pulse service was originally designed as a synchronous URL auditing API suitable for demonstration purposes.

The new business requirements require the platform to support:

- 10,000 URL audits per day
- Traffic bursts of up to 500 concurrent requests
- Customer-facing SLA for response time
- High availability
- Fault tolerance
- Horizontal scalability
- Production-grade observability

The objective of this design is to create an architecture that remains responsive under heavy traffic while maintaining reliability, correctness, and operational simplicity.

# Functional Requirements

The system must:

- Accept a URL from the client
- Validate the request
- Prevent abuse through rate limiting
- Perform URL audit
- Extract required metadata
- Cache repeated audits
- Store audit history
- Return audit results
- Support asynchronous processing
- Expose audit status endpoint

# Non Functional Requirements

Availability
- 99.9% uptime

Performance
- Support 500 concurrent requests
- Average response under 2 seconds (cached)
- New audit acknowledgement under 300ms

Scalability
- Horizontal scaling
- Stateless API

Reliability
- Retry failed jobs
- Dead Letter Queue

Security
- Rate limiting
- Input validation
- HTTPS

Maintainability
- Modular architecture
- Automated deployment
- Structured logging

Observability
- Metrics
- Logging
- Tracing

# Assumptions

- URLs are publicly accessible.
- Maximum request payload is one URL.
- Cached audits remain valid for a configurable TTL.
- Audit execution is asynchronous.
- Authentication is optional for this version.
- Redis is available as shared infrastructure.

# High Level Architecture

The architecture separates request handling from audit execution.

Client requests are accepted immediately by the API layer.

Heavy processing is delegated to background workers through a queue.

Shared state is stored in Redis and PostgreSQL.

The entire system is horizontally scalable because API servers remain stateless.


Section 7
Component Overview

Component	Responsibility
Load Balancer	Distribute traffic
API Service	Validation, authentication, enqueue jobs
Redis	Cache, queue backend, rate limiting
BullMQ	Background job management
Worker	Execute URL audit
PostgreSQL	Persistent storage
Logging Service	Structured logs
Monitoring Stack	Metrics & alerts


# Data Flow

See Data Flow Diagram in diagrams folder.

# Queue Strategy

Incoming audit requests are immediately placed onto a BullMQ queue.

Workers consume jobs independently.

Advantages:

- Smooth traffic spikes
- Retry failed jobs
- Horizontal worker scaling
- Backpressure handling
- Dead Letter Queue support

# Data Storage

Redis

Purpose:

- Cache
- Rate limiting
- Queue backend

TTL:
Configurable

PostgreSQL

Stores:

- Audit history
- Metadata
- Job status
- Errors
- Timestamps


# Scalability Strategy

API Layer

- Stateless
- Multiple instances
- Behind load balancer

Workers

- Horizontal autoscaling

Redis

- Shared cache

Database

- Connection pooling
- Read replicas (future)

Containerization

- Docker

# Security

- HTTPS only
- Request validation
- Helmet
- Rate limiting
- Timeout protection
- Secret management using environment variables
- Input sanitization

# Future Improvements

- Kubernetes deployment
- Distributed tracing
- Multi-region deployment
- Event-driven architecture
- WebSocket notifications
- User authentication