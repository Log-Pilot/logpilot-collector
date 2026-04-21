# logpilot-collector — Log Collection Agent

> **Lightweight agent deployed on customer infrastructure to collect and ship logs to LogPilot.**

---

## 📋 Service Overview

| Property | Value |
|----------|-------|
| **Service Name** | `logpilot-collector` |
| **Technology** | Spring Boot 3.x, Java 21 |
| **Type** | Lightweight agent (JAR / Docker container) |
| **Communication** | HTTP/REST → logpilot-ingest-service |
| **Team Owner** | Backend Engineer #1 |
| **Build Priority** | Month 1, Week 3–4 |

---

## 🎯 Responsibilities

1. **Docker Log Collection** — Tail Docker container logs in real-time via Docker API
2. **Kubernetes Pod Logs** — Read pod logs using Kubernetes client library
3. **CloudWatch Integration** — Pull logs from AWS CloudWatch Log Groups
4. **File-based Collection** — Watch local log files (e.g., `/var/log/app.log`)
5. **Batching & Buffering** — Buffer log lines locally, send in batches to reduce network overhead
6. **Retry & Resilience** — Exponential backoff retry if ingest-service is unavailable
7. **Lightweight Footprint** — Must consume < 50MB RAM and < 1% CPU on customer infra

---

## 📦 Codebase Structure

```
logpilot-collector/
├── src/
│   └── main/
│       ├── java/com/logpilot/collector/
│       │   ├── CollectorApplication.java          # Spring Boot entry point
│       │   ├── config/
│       │   │   ├── CollectorConfig.java            # YAML-driven configuration
│       │   │   └── RetryConfig.java                # Retry/backoff settings
│       │   ├── source/
│       │   │   ├── LogSource.java                  # Interface for log sources
│       │   │   ├── DockerLogSource.java             # Docker API log reader
│       │   │   ├── KubernetesLogSource.java         # K8s client log reader
│       │   │   ├── CloudWatchLogSource.java          # AWS CloudWatch reader
│       │   │   └── FileLogSource.java                # Local file tail reader
│       │   ├── pipeline/
│       │   │   ├── LogBuffer.java                  # In-memory log buffer
│       │   │   ├── BatchSender.java                # Batched HTTP sender
│       │   │   └── LogEnricher.java                # Add host/env metadata
│       │   ├── model/
│       │   │   └── LogEvent.java                   # Log event DTO
│       │   └── health/
│       │       └── CollectorHealthIndicator.java   # Health check endpoint
│       └── resources/
│           ├── application.yml                     # Configuration
│           └── logback-spring.xml                  # Logging config
├── src/test/java/                                  # Unit & integration tests
├── Dockerfile                                      # Multi-stage Docker build
├── pom.xml                                         # Maven dependencies
└── README.md                                       # This file
```

---

## 🔗 Dependencies

| Dependency | Purpose |
|------------|---------|
| Spring Boot Starter Web | Minimal HTTP client capabilities |
| Spring Boot Starter Actuator | Health check `/actuator/health` |
| Docker Java API (`com.github.docker-java`) | Read Docker container logs |
| Kubernetes Client (`io.fabric8`) | Read K8s pod logs |
| AWS SDK CloudWatch Logs | Pull from CloudWatch |
| Jackson | JSON serialization of log events |
| Resilience4j | Retry and circuit breaker for HTTP calls |

---

## 🔌 Key Configuration (`application.yml`)

```yaml
logpilot:
  collector:
    ingest-url: http://logpilot-ingest:8080/api/v1/logs/ingest
    batch-size: 100
    flush-interval-ms: 5000
    buffer-max-size: 10000
    org-id: ${ORG_ID}
    collector-key: ${COLLECTOR_KEY}
  sources:
    docker:
      enabled: true
      container-labels: ["com.logpilot.monitor=true"]
    kubernetes:
      enabled: false
      namespace: default
    file:
      enabled: false
      paths: ["/var/log/app.log"]
```

---

## 📡 Outbound API Call

**Sends to:** `logpilot-ingest-service`

```json
POST /api/v1/logs/ingest

{
  "org_id": "acme-corp",
  "service": "payment-service",
  "level": "ERROR",
  "timestamp": "2026-04-14T10:35:22Z",
  "message": "DB connection timeout after 5000ms",
  "trace_id": "abc-123-xyz",
  "metadata": { "host": "pod-payment-7d9f", "env": "prod" }
}
```

---

## ✅ Testing Checklist

- [ ] Unit tests for each LogSource implementation
- [ ] Unit tests for BatchSender (batch size, flush interval)
- [ ] Integration test: fake logs → collector → mock ingest endpoint
- [ ] Retry test: ingest endpoint down → logs buffered → retry succeeds
- [ ] Performance test: 10,000 logs/second throughput
- [ ] Memory test: stays under 50MB RAM
