# Post-Mortem: RDS Connection Exhaustion

**Date:** 2023-11-05
**Author:** Backend Architecture Guild
**Topic:** Database Scaling, Connection Pooling, Serverless

## Incident Summary
During the Black Friday sale, our new highly-scalable Serverless Inventory Service experienced a complete outage. While the AWS Lambda functions scaled horizontally to handle the influx of 10,000 concurrent requests, each Lambda function opened a new direct TCP connection to our single PostgreSQL RDS instance. 

The RDS instance had a hard limit of 2,000 connections. It quickly became exhausted, completely locking up the database and causing cascading failures across all downstream services.

## Root Cause
- Lambda functions scaled indiscriminately.
- No central connection pooling mechanism was present between the ephemeral serverless compute layer and the persistent database layer.

## The Learning & New Standard
1. **Never allow Serverless functions to connect directly to a relational database.**
2. **Mandatory Proxy Layer:** All Serverless to RDBMS communication MUST go through a connection proxy (e.g., AWS RDS Proxy, PgBouncer) to multiplex connections.
3. Whenever a new TDR proposes AWS Lambda + PostgreSQL/MySQL, the reviewer MUST verify the existence of a connection proxy layer. If missing, the TDR must be BLOCKED.
