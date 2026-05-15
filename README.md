# API Rate Limiting Gateway

## Overview
A distributed API Gateway built using Spring Boot that provides API key-based authentication and scalable rate limiting using Redis. The system supports per-client and per-endpoint throttling to prevent abuse and ensure fair usage across services.

## 🚀 Features:

- API Key based client authentication
  
- Distributed rate limiting using Redis

- Token Bucket and Fixed Window algorithms

- Per-client and per-endpoint rate limit policies

- Centralized API Gateway architecture

- Request tracking and usage metrics

- High-performance caching using Redis

- PostgreSQL for persistent client data

- Docker support for containerized setup

---
## 🧠 System Architecture

### Core Responsibilities
The gateway sits between clients and backend services and performs:

- Validates API key
  
- Identifies client configuration
  
- Checks rate limit in Redis
  
- Applies rate limiting algorithm
  
- Allows or blocks request
  
- Logs metrics for monitoring

  ---
  
### Request Flow
Client Request
↓
API Gateway
↓
Authentication Filter
↓
Redis Rate Limit Check
↓
Decision Layer
↓
Backend Service



### ⚙️ Rate Limiting Algorithms
### Fixed Window
- Time is divided into fixed intervals (e.g., 1 minute)
  
- Each request increments counter in current window
  
- Simple but allows burst traffic at boundary
  
### Token Bucket
- Each client has a bucket of tokens
  
- Tokens refill at fixed rate
  
- Each request consumes a token
  
- Allows controlled bursts and smoother traffic flow

---
## 🏗️ Tech Stack

### Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA

### Database
- PostgreSQL
- Redis

### Tools
- Maven
- Docker

  
## Authentication
- Each client is assigned a unique API key
  
- API key is validated on every request
  
- Unauthorized requests are rejected at filter level


### 📊 Metrics

The system tracks:

- Total requests per client
  
- Allowed vs blocked requests
  
- Rate limit violations
  
- Request frequency trends

This helps in monitoring abuse and system load.

### Key Design Decisions
- Redis used for distributed rate limiting due to atomic operations and low latency
  
- PostgreSQL used for persistent client storage
  
- Filter-based authentication ensures early request rejection
  
- Stateless gateway design for horizontal scalability

## 📈 Future Improvements
- Sliding window rate limiting
  
- Circuit breaker integration
  
- Kafka-based logging pipeline
  
- Admin dashboard for rate limit control
  
- Kubernetes deployment support


📌 Note
This project focuses on building a scalable API Gateway with distributed rate limiting concepts used in real-world backend systems.

