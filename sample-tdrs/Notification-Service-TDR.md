# Technical Design Review: Real-Time Notification Service

**Author:** Jane Doe
**Date:** 2024-03-12
**Status:** PROPOSED

## 1. Executive Summary
This TDR proposes a new Real-Time Notification Service to replace our legacy batch-email processor. The goal is to deliver push notifications, SMS, and emails to out users within 5 seconds of a target event occurring (e.g., successful payment, friend request).

## 2. Architecture & Data Flow
1. **Event Ingestion:** Microservices publish domain events (e.g., `PaymentCompleted`) to our existing Kafka cluster.
2. **Processing Layer:** An auto-scaling fleet of Dockerized Node.js workers will subscribe to the Kafka topics.
3. **User Preferences:** The workers will query our User Preferences PostgreSQL database to determine if the user has opted-in to Push, SMS, or Email.
4. **Third-Party Dispatch:** 
   - SMS: Twilio API
   - Email: SendGrid API
   - Push: Firebase Cloud Messaging (FCM)

## 3. Scalability & Performance
- We expect an average of 500 events per second, with peak spikes of 5,000 events per second during marketing campaigns.
- The Node.js workers will scale horizontally based on Kafka consumer group lag.
- The PostgreSQL database can comfortably handle 5,000 read queries per second.

## 4. Security & Compliance
- Kafka traffic is encrypted via TLS.
- API keys for Twilio, SendGrid, and FCM will be stored in AWS Secrets Manager.
- We will store a timestamped log of all sent notifications in an unencrypted S3 bucket for debugging purposes. PII (Email addresses and phone numbers) will be present in these logs.

## 5. Resilience & Fault Tolerance
- If a Third-Party API (e.g., Twilio) goes down, the Node.js worker will throw an error and move on to the next message. The message will effectively be lost, but it prevents the queue from backing up.
- The PostgreSQL User Preferences database is a single AWS RDS instance (db.m5.large).

## 6. Alternatives Considered
- Direct API calls: We rejected having microservices call Twilio/SendGrid directly because it tightly coupled domains and increased latency for the originating services.
