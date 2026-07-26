# Technology Decision Record (TDR)

## Project

Production Scale URL Audit Service

## Objective

The system is designed to support:

- 10,000 URL audits per day
- Bursts of 500 concurrent requests
- High availability
- Horizontal scalability
- Low operational complexity
- Fast response times

This document explains the reasoning behind each major technology choice and the alternatives that were evaluated.

## Decision 1

### Technology Selected

Node.js + Express

### Why Selected

- Fast development speed
- Mature ecosystem
- Large middleware ecosystem
- Excellent asynchronous I/O
- Ideal for REST APIs

### Alternatives Considered

Fastify

### Why Rejected

Fastify offers better performance than Express in some benchmarks, but the expected workload is network-bound rather than CPU-bound. The performance difference is not significant enough to justify changing to a different framework, especially considering Express's mature ecosystem and team familiarity.

### Tradeoff

Pros

- Easy development
- Large community
- Stable ecosystem

Cons

- Slightly lower performance than Fastify
## Decision 2

### Technology Selected

BullMQ

### Why Selected

- Reliable background processing
- Automatic retries
- Delayed jobs
- Priority queues
- Built on Redis
- Supports worker concurrency

### Alternatives Considered

RabbitMQ

### Why Rejected

RabbitMQ provides powerful messaging features but introduces additional infrastructure and operational complexity. BullMQ integrates directly with Redis, which is already required for caching and rate limiting.

### Tradeoff

Pros

- Easy setup
- Redis integration
- Retry support

Cons

- Redis dependency

## Decision 3

### Technology Selected

Redis

### Why Selected

- Extremely fast in-memory cache
- Native TTL support
- Shared cache across instances
- Supports rate limiting
- BullMQ dependency

### Alternatives Considered

Memcached

### Why Rejected

Memcached only provides caching. It cannot be used for queues, distributed locks, or rate limiting, which would require introducing additional technologies.

### Tradeoff

Pros

- Multi-purpose
- High performance
- Persistent option

Cons

- Higher memory usage

## Decision 4

### Technology Selected

PostgreSQL

### Why Selected

- ACID transactions
- Strong indexing
- Reliable persistence
- SQL reporting
- Mature tooling

### Alternatives Considered

MongoDB

### Why Rejected

MongoDB is well suited for flexible document storage, but audit history benefits from a relational schema, strong consistency, and SQL-based reporting.

### Tradeoff

Pros

- Data integrity
- Mature ecosystem
- Excellent indexing

Cons

- Schema changes require migrations
## Decision 5

### Technology Selected

Pino

### Why Selected

- Extremely fast
- JSON logging
- Low overhead
- Works well with centralized logging systems

### Alternatives Considered

Winston

### Why Rejected

Winston offers many transport options but has higher runtime overhead. Pino is optimized for production performance.

### Tradeoff

Pros

- High performance
- Structured logs

Cons

- Fewer built-in transports
## Decision 6

### Technology Selected

Prometheus + Grafana

### Why Selected

- Open-source
- Powerful metrics collection
- Flexible dashboards
- Alerting support

### Alternatives Considered

Datadog

### Why Rejected

Datadog provides a managed observability platform but increases operational costs. For this project, Prometheus and Grafana provide sufficient monitoring capabilities without licensing expenses.

### Tradeoff

Pros

- No licensing cost
- Rich dashboards

Cons

- Self-managed infrastructure
## Decision 7

### Technology Selected

Docker

### Why Selected

- Consistent environments
- Easy deployment
- Scalable
- Platform independent

### Alternatives Considered

Traditional Virtual Machines

### Why Rejected

Virtual machines consume more resources and take longer to provision. Containers provide better density and faster deployments.

### Tradeoff

Pros

- Lightweight
- Portable
- Easy scaling

Cons

- Requires container orchestration for large deployments