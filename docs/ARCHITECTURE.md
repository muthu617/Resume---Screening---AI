# Architecture Overview

A comprehensive overview of the Resume Screening AI system architecture, component interactions, and data flow.

## System Architecture Diagram

```mermaid
graph TB
    subgraph Client["🖥️ Client Layer"]
        WEB[Web Portal]
        MOBILE[Mobile App]
        ADMIN[Admin Dashboard]
    end

    subgraph Gateway["🚪 API Gateway & Load Balancing"]
        APIGW[API Gateway]
        LB[Load Balancer]
        CACHE_LAYER[Request Cache]
    end

    subgraph Services["⚙️ Microservices"]
        AUTH[Authentication Service]
        USER[User Service]
        RESUME[Resume Processing Service]
        AI[AI Screening Engine]
        MATCH[Matching Service]
        REPORT[Reporting Service]
    end

    subgraph Data["💾 Data Layer"]
        MAINDB[(PostgreSQL<br/>Primary DB)]
        CACHE[(Redis<br/>Cache)]
        QUEUE[Message Queue<br/>RabbitMQ]
        STORAGE[(Document Storage<br/>MinIO/S3)]
    end

    subgraph ML["🤖 ML & AI Services"]
        NLP[NLP Model<br/>Resume Parsing]
        SCORING[Scoring Engine<br/>ML Model]
        EMBEDDING[Embedding Service<br/>Vector DB]
    end

    subgraph External["🌐 External Services"]
        EMAIL[Email Service<br/>SendGrid]
        SMS[SMS Service]
        EXPORT[Report Export<br/>PDF Generator]
    end

    subgraph Monitoring["📊 Monitoring & Logging"]
        LOGS[Log Aggregation<br/>ELK Stack]
        METRICS[Metrics<br/>Prometheus]
        TRACE[Distributed Tracing<br/>Jaeger]
        ALERTS[Alert Manager]
    end

    subgraph Security["🔐 Security Layer"]
        JWT[JWT Auth]
        CORS[CORS Policy]
        WAF[Web Application<br/>Firewall]
    end

    %% Client to Gateway
    WEB --> WAF
    MOBILE --> WAF
    ADMIN --> WAF
    WAF --> CORS
    CORS --> APIGW
    
    %% Gateway to Services
    APIGW --> JWT
    JWT --> LB
    CACHE_LAYER --> LB
    LB --> AUTH
    LB --> USER
    LB --> RESUME
    LB --> AI
    LB --> MATCH
    LB --> REPORT

    %% Services to Data
    AUTH --> MAINDB
    USER --> MAINDB
    RESUME --> MAINDB
    MATCH --> MAINDB
    REPORT --> MAINDB

    AUTH --> CACHE
    USER --> CACHE
    RESUME --> CACHE
    MATCH --> CACHE

    RESUME --> STORAGE
    RESUME --> QUEUE

    %% AI Services
    RESUME --> NLP
    RESUME --> EMBEDDING
    AI --> SCORING
    AI --> EMBEDDING
    MATCH --> EMBEDDING
    SCORING --> CACHE

    %% Queue Processing
    QUEUE --> AI
    QUEUE --> MATCH
    QUEUE --> REPORT

    %% External Services
    REPORT --> EMAIL
    REPORT --> SMS
    REPORT --> EXPORT

    %% Monitoring
    AUTH -.->|Logs| LOGS
    USER -.->|Logs| LOGS
    RESUME -.->|Logs| LOGS
    AI -.->|Logs| LOGS
    MATCH -.->|Logs| LOGS
    REPORT -.->|Logs| LOGS

    AUTH -.->|Metrics| METRICS
    RESUME -.->|Metrics| METRICS
    AI -.->|Metrics| METRICS
    MATCH -.->|Metrics| METRICS

    AI -.->|Traces| TRACE
    MATCH -.->|Traces| TRACE

    METRICS --> ALERTS
    LOGS --> ALERTS

    %% Styling
    style Client fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Gateway fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Services fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Data fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style ML fill:#ffe0b2,stroke:#e65100,stroke-width:2px
    style External fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style Monitoring fill:#f1f8e9,stroke:#689f38,stroke-width:2px
    style Security fill:#ede7f6,stroke:#512da8,stroke-width:2px
```

---

## Component Details

### 🖥️ Client Layer
Provides multiple interfaces for recruiters, candidates, and administrators to interact with the system.

| Component | Description | Users |
|-----------|-------------|-------|
| **Web Portal** | Responsive web interface for resume uploads and job applications | Candidates, Recruiters |
| **Mobile App** | Native mobile app for job search and resume management | Candidates |
| **Admin Dashboard** | Administrative interface for system management and analytics | HR Managers, Admins |

### 🚪 API Gateway & Load Balancing
Central entry point that routes requests to appropriate services and manages traffic distribution.

| Component | Description | Purpose |
|-----------|-------------|---------|
| **API Gateway** | Single entry point for all client requests | Request routing, protocol translation, rate limiting |
| **Load Balancer** | Distributes traffic across service instances | High availability, scalability |
| **Request Cache** | Caches frequent requests | Performance optimization, reduced latency |

### ⚙️ Microservices
Independent, loosely-coupled services handling specific business domains.

| Service | Responsibility | Key Features |
|---------|-----------------|--------------|
| **Authentication Service** | User login, registration, token generation | OAuth 2.0, JWT, MFA, Social login |
| **User Service** | User profiles, preferences, job saved/applied | Profile management, preferences |
| **Resume Processing Service** | Resume upload, parsing, validation | File validation, format conversion, OCR |
| **AI Screening Engine** | Resume analysis and candidate scoring | ML-based evaluation, skill extraction |
| **Matching Service** | Job-candidate matching, recommendations | Semantic matching, relevance scoring |
| **Reporting Service** | Generate screening reports, analytics | Export to PDF, Email reports, Analytics |

### 💾 Data Layer
Persistent and ephemeral data storage for the system.

| Component | Type | Use Case |
|-----------|------|----------|
| **PostgreSQL** | Relational Database | User data, resume metadata, job postings |
| **Redis** | In-Memory Cache | Session storage, scoring cache, hot data |
| **RabbitMQ** | Message Queue | Async resume processing, screening jobs |
| **MinIO/S3** | Document Storage | Resume PDFs, documents, extracted data |

### 🤖 ML & AI Services
Machine learning and artificial intelligence components for resume screening.

| Component | Technology | Purpose |
|-----------|------------|---------|
| **NLP Model** | spaCy, BERT | Resume parsing, skill extraction, text analysis |
| **Scoring Engine** | XGBoost, TensorFlow | Candidate scoring, ranking, predictions |
| **Embedding Service** | Word2Vec, Sentence-BERT | Semantic similarity, vector search |

### 🌐 External Services
Third-party integrations for specialized functionality.

| Service | Provider | Purpose |
|---------|----------|---------|
| **Email Delivery** | SendGrid | Notification emails, reports |
| **SMS Delivery** | Twilio | OTP, alerts, notifications |
| **Report Export** | ReportLab, Weasyprint | PDF generation, formatted reports |

### 📊 Monitoring & Logging
Comprehensive observability and system health tracking.

| Component | Stack | Purpose |
|-----------|-------|---------|
| **Log Aggregation** | ELK (Elasticsearch, Logstash, Kibana) | Centralized logging, debugging |
| **Metrics** | Prometheus | Performance metrics, resource monitoring |
| **Distributed Tracing** | Jaeger | Request tracing, performance analysis |
| **Alerting** | AlertManager | Incident detection, notifications |

### 🔐 Security Layer
Multiple layers of security protection for sensitive resume data.

| Component | Function |
|-----------|----------|
| **Web Application Firewall** | DDoS protection, malicious request filtering |
| **CORS Policy** | Cross-origin request validation |
| **JWT Authentication** | Stateless token-based authentication |

---

## Data Flow Examples

### Resume Upload & Processing Flow
```
1. Candidate uploads resume (Web Portal/Mobile)
   ↓
2. Request hits WAF → CORS → API Gateway
   ↓
3. Authentication Service validates user
   ↓
4. Resume Processing Service receives file
   ↓
5. Resume stored in MinIO/S3 storage
   ↓
6. Processing job queued in RabbitMQ
   ↓
7. NLP Model parses resume (skills, experience, education)
   ↓
8. Extracted data stored in PostgreSQL
   ↓
9. Embeddings generated and cached in Redis
   ↓
10. Response returned to candidate
```

### AI Screening & Matching Flow
```
1. Recruiter posts job opening
   ↓
2. Job stored in database with requirements
   ↓
3. Matching job triggered for all resumes
   ↓
4. For each resume:
   - Retrieve resume embeddings from Redis
   - Scoring Engine evaluates candidate
   - Matching Service calculates relevance
   ↓
5. Scores and rankings stored in database
   ↓
6. Top candidates displayed in Admin Dashboard
   ↓
7. Recruiter receives candidate list
```

### Report Generation & Export Flow
```
1. Recruiter requests screening report (Admin Dashboard)
   ↓
2. Request routed to Reporting Service
   ↓
3. Data aggregated from database
   ↓
4. PDF generated using Report Export service
   ↓
5. Email sent with report attachment
   ↓
6. Download link provided to recruiter
```

### Candidate Recommendation Flow
```
1. Candidate searches jobs (Web Portal)
   ↓
2. Search query sent to Matching Service
   ↓
3. Query embedded using Embedding Service
   ↓
4. Semantic search performed in vector database
   ↓
5. Job postings ranked by relevance
   ↓
6. Top matches returned to candidate
   ↓
7. Candidate can apply to recommended jobs
```

---

## Key Architectural Principles

### 1. **Microservices Architecture**
- Each service manages a specific responsibility
- Independent deployment and scaling
- Technology flexibility per service

### 2. **Asynchronous Processing**
- Message queue for CPU-intensive resume processing
- Non-blocking operations improve user experience
- Scalable background job processing

### 3. **AI/ML Integration**
- NLP for intelligent resume parsing
- ML-based candidate scoring
- Vector embeddings for semantic matching
- Continuous model improvement

### 4. **Caching Strategy**
- API Gateway caching for frequent requests
- Redis caching for embeddings and scores
- Reduced database load and latency

### 5. **Security & Privacy**
- End-to-end encryption for sensitive data
- Secure file storage with access controls
- GDPR-compliant data handling
- JWT-based authentication

### 6. **Observability**
- Comprehensive logging across all services
- ML model performance tracking
- Request tracing for debugging
- Real-time alerting

### 7. **Scalability**
- Horizontal scaling of microservices
- Async processing for peak load handling
- Database replication for high availability
- Distributed caching layer

### 8. **Resilience**
- Graceful degradation when ML services are slow
- Retry mechanisms for failed jobs
- Circuit breakers for external services
- Health checks and auto-recovery

---

## Deployment Architecture

### Development Environment
- Local microservices using Docker Compose
- Mock ML models for testing
- SQLite or local PostgreSQL
- MinIO for local file storage

### Staging Environment
- Kubernetes cluster with 2 replicas per service
- Real ML models with sample data
- PostgreSQL staging database
- S3 staging bucket
- Full monitoring stack enabled

### Production Environment
- Multi-region Kubernetes deployment
- Auto-scaling based on queue length and metrics
- PostgreSQL with replication and backups
- S3 with encryption and versioning
- CDN for static assets
- Load balancing with health checks
- Auto-scaling for AI processing workers

---

## Technology Stack Summary

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React, Vue.js, TypeScript, Material-UI |
| **Backend** | Python (FastAPI/Django), Node.js, Java |
| **API** | REST, GraphQL |
| **Database** | PostgreSQL, Redis |
| **Document Storage** | AWS S3, MinIO |
| **Message Queue** | RabbitMQ, Apache Kafka |
| **ML/AI** | TensorFlow, PyTorch, scikit-learn, spaCy, BERT |
| **Vector DB** | Faiss, Pinecone, Milvus |
| **Container** | Docker, Kubernetes |
| **CI/CD** | GitHub Actions, Jenkins, GitLab CI |
| **Monitoring** | Prometheus, ELK, Jaeger |
| **Cloud** | AWS, GCP, Azure |

---

## Key Metrics & KPIs

### System Performance
- **Resume Processing Time**: Target < 30 seconds
- **API Response Time**: Target < 500ms (p95)
- **Matching Accuracy**: Target > 85%
- **System Availability**: Target > 99.9%

### ML Model Metrics
- **Precision**: Ratio of correctly identified qualified candidates
- **Recall**: Coverage of qualified candidates
- **F1-Score**: Balance between precision and recall
- **Model Inference Time**: Target < 2 seconds per resume

### User Metrics
- **Resume Upload Success Rate**: Target > 98%
- **Job Matching Quality**: User satisfaction score
- **Report Generation Time**: Target < 5 minutes for 1000 resumes

---

## Future Enhancements

- [ ] Video interview screening with ML analysis
- [ ] Interview question generation based on resume
- [ ] Skill assessment and certification validation
- [ ] Diversity & inclusion analytics
- [ ] Predictive hiring success scoring
- [ ] Real-time job-candidate notifications
- [ ] Integration with ATS (Applicant Tracking Systems)
- [ ] Multi-language resume support
- [ ] Automated salary recommendations
- [ ] Candidate pipeline management

---

## Related Documentation

- [API Documentation](./API.md)
- [ML Models Guide](./ML_MODELS.md)
- [Database Schema](./DATABASE.md)
- [Deployment Guide](./DEPLOYMENT.md)
- [Security Policy](./SECURITY.md)
- [Performance Tuning](./PERFORMANCE.md)

---

**Last Updated**: 2026-06-06  
**Version**: 1.0.0  
**Maintainers**: Resume Screening AI Team
