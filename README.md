<img width="1275" height="715" alt="image" src="https://github.com/user-attachments/assets/27f27e09-e3b2-4b85-811b-f0dcc1d2967b" />

<br/>

# Event-Driven RAG Platform

> Production-oriented Retrieval-Augmented Generation (RAG) backend built with **FastAPI, Kafka, Milvus, MongoDB**, following **CQRS** and **Event-Driven Architecture** principles for scalable document ingestion and low-latency semantic retrieval.

---

## Overview

This project implements a production-oriented RAG backend rather than a simple demo.

The primary goal is to build a system that can evolve from a single-node deployment into a distributed Kubernetes environment without requiring architectural changes.

### Design Goals

* Decouple document ingestion from query serving
* Asynchronous document processing using Kafka
* Independent horizontal scaling for read/write workloads
* Low-latency semantic search
* Streaming LLM responses via SSE
* Deterministic testing without external AI dependencies
* Production-ready deployment with Docker Compose and Kubernetes compatibility

---

# Architecture

```
                    +----------------------+
                    |      API Gateway     |
                    | RBAC / Rate Limit    |
                    | Auth / Monitoring    |
                    +----------+-----------+
                               |
               +---------------+---------------+
               |                               |
               ▼                               ▼

        Query API                     Ingest API
      (Read Service)               (Write Service)
               │                               │
               │                               │
        Question Embed                  PDF Parsing
               │                               │
               ▼                               ▼
          Vector Search                 Chunking
            (Milvus)                         │
               │                             │
               │                      Publish Event
               │                             │
               ▼                             ▼
              LLM -----------------------> Kafka
               │                             │
               ▼                             ▼
         SSE Streaming               Embedding Worker
                                            │
                                            ▼
                                       Store Vector
                                          Milvus
```

The system separates ingestion and query workloads following CQRS principles.

Document uploads return immediately while embedding and indexing continue asynchronously through Kafka.

This prevents long-running embedding jobs from impacting user-facing latency.

---

# Technology Stack

| Layer           | Technology                        |
| --------------- | --------------------------------- |
| API             | FastAPI                           |
| Message Broker  | Kafka (KRaft)                     |
| Vector Database | Milvus                            |
| Metadata        | MongoDB                           |
| Embedding       | BGE-M3                            |
| LLM             | MiniMax / vLLM                    |
| Streaming       | Server-Sent Events                |
| Deployment      | Docker Compose / Kubernetes Ready |

---

# Core Design Decisions

## CQRS

Separate read and write responsibilities.

* Query API → Read Only
* Ingest Worker → Write Only

Benefits

* Independent scaling
* Reduced coupling
* Better fault isolation

---

## Event-Driven Ingestion

Uploading a document should never wait for embedding.

Flow

```
Upload
    ↓
Store Metadata
    ↓
Publish Kafka Event
    ↓
Return HTTP 202
    ↓
Background Embedding
    ↓
Milvus Indexing
```

Benefits

* No request timeout
* Retry capability
* Backpressure handling
* Horizontal worker scaling

---

## Semantic Retrieval

Pipeline

```
Question
      ↓
Embedding
      ↓
Vector Search
      ↓
Prompt Construction
      ↓
LLM
      ↓
Streaming Response
```

Future improvements

* Hybrid Search (BM25 + Vector)
* Cross Encoder Re-ranking
* Query Expansion
* Metadata Filtering

---

## Streaming Response

Responses are streamed through SSE.

Advantages

* Reduced perceived latency
* Progressive token rendering
* Better user experience

---

## Deterministic Testing

When no LLM API key exists,

```
LLM Request
        ↓
Mock Response
        ↓
Deterministic Embedding
```

This guarantees reproducible vector generation and stable unit tests.

---

# Reliability

The architecture is designed assuming external AI services may fail.

Possible strategy

```
Question

↓

Vector Search

↓

LLM Available?
      │
 ┌────┴────┐
 │         │
Yes       No
 │         │
 ▼         ▼
Answer   Return Retrieved Context
```

Potential improvements

* Circuit Breaker
* Retry
* Timeout
* Fallback Responses
* Dead Letter Queue
* Kafka Retry Topics

---

# Scalability Roadmap

### Phase 1

Single Docker Compose

* FastAPI
* Kafka
* MongoDB
* Milvus

---

### Phase 2

Independent worker replicas

```
3 Query APIs

↓

Kafka

↓

5 Embedding Workers
```

---

### Phase 3

Kubernetes

* HPA
* Separate Deployments
* Gateway
* RBAC
* Rate Limiting
* Observability
* Distributed Tracing

---

# Future Work

Retrieval

* Hybrid Search
* Cross Encoder
* Parent Document Retrieval
* Chunk Overlap Optimization

Embedding

* Ordered Kafka Processing
* Idempotent Consumer
* Partition Key Strategy

Serving

* vLLM Cluster
* Circuit Breaker
* Multi-LLM Routing
* Graceful Degradation

Infrastructure

* API Gateway
* Prometheus
* Grafana
* OpenTelemetry
* Jaeger

---

# Project Structure

```
apps/
    query_api/
    ingest_worker/

libs/
    ai/
    config/
    database/

tests/

docker-compose.yml
```

The repository is organized as a monorepo, allowing shared libraries while keeping each service independently deployable.
