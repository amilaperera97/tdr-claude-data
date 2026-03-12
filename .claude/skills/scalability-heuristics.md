---
name: Scalability Heuristics
description: A set of mental models and heuristics for evaluating the scalability of distributed systems.
---

# Scalability & Database Scaling Heuristics

When evaluating the scalability of a design in a TDR, apply these standard heuristics to find bottlenecks:

## 1. Database Bottlenecks
- **Read-Heavy systems:** Are they using Read Replicas? Have they implemented an in-memory cache (Redis/Memcached) for frequently accessed data?
- **Write-Heavy systems:** Is the database properly sharded? Are they using asynchronous background processing (e.g., Kafka/RabbitMQ) to absorb write spikes?
- **Connection Pools:** Does the service handle database connection pooling gracefully, especially in Serverless (AWS Lambda) environments?

## 2. API & Compute Bottlenecks
- **Statelessness:** Are the API servers completely stateless, allowing for horizontal auto-scaling?
- **Rate-Limiting:** Are strict API rate limits enforced at the Gateway/Load Balancer level?

## 3. Asynchronous vs Synchronous
- Ensure that long-running operations (>500ms) are explicitly shifted to asynchronous message queues rather than keeping HTTP connections open.

## Application in TDRs:
- If a TDR mentions "PostgreSQL" and high traffic, ask explicitly about read/write ratios and connection limits.
- If a TDR mentions a synchronous dependency on a flaky 3rd party API, flag it as a cascading failure risk.
