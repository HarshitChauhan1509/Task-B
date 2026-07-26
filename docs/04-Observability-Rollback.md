# Observability and Rollback Plan

## Objective

The objective of this plan is to ensure that the URL Audit Service remains reliable, observable, and recoverable under production workloads.

The system should quickly detect failures, notify engineers, and safely recover from faulty deployments while maintaining the customer SLA.

# Monitoring Strategy

The monitoring system collects infrastructure metrics, application metrics, business metrics, logs, and health checks.

The monitoring stack consists of:

- Prometheus
- Grafana
- Centralized Logging
- Health Check APIs

flowchart LR

API[API Servers]

Worker[Workers]

Redis[(Redis)]

DB[(PostgreSQL)]

Logs[Structured Logs]

Prometheus[Prometheus]

Grafana[Grafana Dashboard]

Alert[Alert Manager]

API --> Logs
Worker --> Logs
Redis --> Logs
DB --> Logs

Logs --> Prometheus

Prometheus --> Grafana

Prometheus --> Alert


Infrastructure Metrics

| Metric         | Threshold | Severity |
| -------------- | --------- | -------- |
| CPU Usage      | >80%      | Warning  |
| Memory Usage   | >85%      | Warning  |
| Disk Usage     | >90%      | Critical |
| Network Errors | >5/min    | Warning  |


API Metrics

| Metric             | Threshold    | Action      |
| ------------------ | ------------ | ----------- |
| Response Time      | >2 sec       | Alert       |
| Error Rate         | >5%          | Critical    |
| Request Rate       | Sudden Spike | Investigate |
| Active Connections | High         | Scale API   |


Queue Metrics

| Metric       | Threshold  | Action        |
| ------------ | ---------- | ------------- |
| Queue Length | >1000 Jobs | Scale Workers |
| Retry Count  | >50        | Investigate   |
| Failed Jobs  | >20        | Alert         |
| Oldest Job   | >5 minutes | Critical      |


Database Metrics

| Metric             | Threshold | Action   |
| ------------------ | --------- | -------- |
| Active Connections | >80%      | Scale    |
| Slow Queries       | >2 sec    | Optimize |
| Failed Queries     | Any spike | Alert    |


Cache Metrics

| Metric         | Threshold | Action      |
| -------------- | --------- | ----------- |
| Cache Hit Rate | <80%      | Investigate |
| Redis Memory   | >90%      | Scale       |
| Redis Latency  | >50ms     | Alert       |


Every request receives a unique Request ID.

The Request ID is propagated through:

- API
- Queue
- Worker
- Database

This enables complete request tracing.

{
  "requestId": "REQ-8921",
  "service": "audit-worker",
  "jobId": "JOB-1021",
  "status": "Completed",
  "duration": 1420,
  "url": "https://example.com"
}

4. Alerting Policy
| Event            | Notification             |
| ---------------- | ------------------------ |
| API Down         | PagerDuty + Slack        |
| Redis Down       | Immediate Critical Alert |
| Queue Backlog    | Slack                    |
| Database Failure | PagerDuty                |
| Worker Offline   | Slack                    |
| High Error Rate  | Email + Slack            |


5. Health Checks

Health endpoints

GET /health

GET /ready

GET /metrics

6. Deployment Strategy - Blue-Green Deployment

flowchart TD

Current[Blue Environment]

Deploy[Deploy New Version]

Green[Green Environment]

Traffic{Health Checks Passed?}

Live[Switch Traffic]

Rollback[Rollback]

Current --> Deploy

Deploy --> Green

Green --> Traffic

Traffic -->|Yes| Live

Traffic -->|No| Rollback

7. Rollback Strategy
Rollback is automatically triggered if any of the following occur:

- Error rate exceeds 5%
- Response time exceeds SLA
- Health checks fail
- Deployment validation fails

1. Stop Traffic

↓

2. Route Users

↓

Previous Stable Version

↓

3. Verify Health

↓

4. Resume Traffic



8. Recovery Procedure
Incident

↓

Detect

↓

Alert

↓

Engineer Investigation

↓

Fix

↓

Deploy

↓

Health Checks

↓

Recovered


9. Disaster Recovery
Component	Recovery Strategy
PostgreSQL	Daily Backup + PITR
Redis	Replica + Failover
Queue	Retry + Dead Letter Queue
Logs	Central Storage
Containers	Auto Restart


10. SLA Targets
Metric	Target
Availability	99.9%
API Response	<2 sec
Cache Response	<100 ms
Queue Delay	<1 minute
Rollback Time	<5 minutes