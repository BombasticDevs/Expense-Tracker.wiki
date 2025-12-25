# Transaction Service Architecture Design

## 1. Service Overview

### 1.1 Service Identity

- **Service Name**: Transaction Service
- **Version**: v1.0
- **Owner/Team**: @bombasticdevs
- **Last Updated**: 2025-12-25

### 1.2 Business Context

- **Business Capability**: Manage income and expense transactions with categorization, and recurrence handling.
- **Service Boundary**:
  - **In scope**: transaction CRUD, validation, categories/tags, recurring patterns, attachments metadata, search/filtering.
  - **Out of scope**: user authentication, wallet creation/balances, budgets/goals, analytics report generation, notification delivery.
- **Key Stakeholders**: Product Owner, Finance Domain Lead, Backend Team, QA Lead, Security Engineer.

### 1.3 Service Responsibilities

- Own income and expense transaction lifecycles with validation, audit trail, and soft deletion.
- Manage categories (including subcategories), tags, attachments, and recurring patterns.
- Publish transaction events and provide high-performance query/search APIs for downstream services.

## 2. Domain Model

### 2.1 Domain Identification

**Bounded Context**: Transactions

**Core Domains**:

1. **Transaction Processing**: Create, update, delete, and validate income/expense records.
2. **Categorization & Tagging**: Categories (including nested subcategories) and tags for organization and analytics.
3. **Recurrence & Attachments**: Recurring patterns and receipt metadata handling.

**Domain Entities**:
| Entity | Description | Lifecycle Owner |
|--------|-------------|-----------------|
| IncomeTransaction | Income entry with positive amount, wallet, date, metadata | Transaction Service |
| ExpenseTransaction | Expense entry with positive amount, wallet, date, metadata | Transaction Service |
| TransactionView | Read-only union of income and expense records for search/reporting with derived type (income|expense) | Transaction Service |
| Category | System defaults plus user-owned (private) categories shared across income and expense; subcategories via parent_id; system categories immutable; user categories soft-deletable | Transaction Service |
| Tag | User-owned (private) labels; soft-deletable to preserve reporting history | Transaction Service |
| TransactionAttachment | Receipt/attachment metadata and storage reference | Transaction Service |
| RecurringPattern | Recurrence definition for scheduled transactions; referenced by transactions via recurring_pattern_id | Transaction Service |
| TransactionAudit | Immutable history of edits and deletions | Transaction Service |

### 2.2 Entity Relationship Diagram (ERD)

```
---
config:
  layout: elk
  theme: redux-color
  look: neo
---
erDiagram
    CATEGORY ||--o{ CATEGORY : parent
    CATEGORY ||--o{ INCOME_TRANSACTION : categorizes
    CATEGORY ||--o{ EXPENSE_TRANSACTION : categorizes
    TAG ||--o{ TRANSACTION_TAG : tags
    INCOME_TRANSACTION ||--o{ TRANSACTION_TAG : tag_link
    EXPENSE_TRANSACTION ||--o{ TRANSACTION_TAG : tag_link
    INCOME_TRANSACTION ||--o{ TRANSACTION_ATTACHMENT : has
    EXPENSE_TRANSACTION ||--o{ TRANSACTION_ATTACHMENT : has
    INCOME_TRANSACTION ||--o{ TRANSACTION_AUDIT : audited
    EXPENSE_TRANSACTION ||--o{ TRANSACTION_AUDIT : audited
    RECURRING_PATTERN ||--o{ INCOME_TRANSACTION : generates
    RECURRING_PATTERN ||--o{ EXPENSE_TRANSACTION : generates

    CATEGORY {
        uuid id
        uuid user_id
        uuid parent_id
        string name
        bool is_system
        bool is_deleted
        timestamp created_at
        timestamp updated_at
    }

    TAG {
        uuid id
        uuid user_id
        string name
        bool is_deleted
        timestamp created_at
        timestamp updated_at
    }

    INCOME_TRANSACTION {
        uuid id
        uuid user_id
        uuid wallet_id
        decimal amount
        uuid category_id
        string description
        date transaction_date
        uuid recurring_pattern_id
        bool is_deleted
        timestamp created_at
        timestamp updated_at
    }

    EXPENSE_TRANSACTION {
        uuid id
        uuid user_id
        uuid wallet_id
        decimal amount
        uuid category_id
        string description
        date transaction_date
        uuid recurring_pattern_id
        bool is_deleted
        timestamp created_at
        timestamp updated_at
    }

    RECURRING_PATTERN {
        uuid id
        uuid user_id
        uuid wallet_id
        decimal amount
        uuid category_id
        string description
        string frequency
        int interval
        timestamp start_at
        timestamp end_at
        timestamp next_run_at
        string timezone
        bool is_active
        timestamp created_at
        timestamp updated_at
    }

    TRANSACTION_TAG {
        uuid id
        string transaction_type
        uuid transaction_id
        uuid tag_id
        timestamp created_at
    }

    TRANSACTION_ATTACHMENT {
        uuid id
        string transaction_type
        uuid transaction_id
        string object_key
        string file_name
        string mime_type
        int size_bytes
        timestamp created_at
    }

    TRANSACTION_AUDIT {
        uuid id
        string transaction_type
        uuid transaction_id
        string action
        json changed_fields
        json old_value
        json new_value
        uuid actor_id
        timestamp created_at
    }

    TRANSACTION_VIEW {
        uuid id
        uuid user_id
        uuid wallet_id
        decimal amount
        string type
        date transaction_date
        uuid category_id
        uuid recurring_pattern_id
        bool is_deleted
        timestamp created_at
    }
```

### 2.3 Data Storage

- **Primary Database**: PostgreSQL 15
- **Schema Name**: transaction_service_db
- **Database Pattern**: Database per Service (separate database)

---

## 3. Service Dependencies

### 3.1 Upstream Dependencies

**Services this service DEPENDS ON** (calls or consumes from):

| Service Name   | Dependency Type | Purpose                              | Data Consumed           | Criticality |
| -------------- | --------------- | ------------------------------------ | ----------------------- | ----------- |
| Wallet Service | Synchronous     | Validate wallet ownership and status | Wallet metadata, status | High        |

**Criticality Levels**:

- **High**: Service cannot function without it
- **Medium**: Degraded functionality if unavailable
- **Low**: Nice to have, can work without it

### 3.2 Downstream Dependencies

**Services that DEPEND ON this service**:

| Service Name          | Integration Type | Data/Functionality Provided                             |
| --------------------- | ---------------- | ------------------------------------------------------- |
| Wallet Service        | Event            | Transaction events for balance and ledger updates       |
| Budget & Goal Service | Event            | Transaction events for budget utilization               |
| Analytics Service     | Event/ETL        | Transaction events and query APIs for reporting         |
| Notification Service  | Event            | Transaction alerts and recurring failure notifications  |
| Scheduler Service     | REST API         | Access to recurring patterns and trigger recurring runs |

### 3.3 External Dependencies

**Third-party services or systems**:

| External Service                | Purpose                    | Type     | Fallback Strategy                        |
| ------------------------------- | -------------------------- | -------- | ---------------------------------------- |
| Internal Object Storage Service | Receipt/attachment storage | REST API | Queue for retry, mark attachment pending |

---

## 4. Event-Driven Architecture

### 4.1 Events Published

**Events this service produces**:

| Event Name            | Event Type   | Trigger                   | Payload Schema                                                                                     | Consumers                 |
| --------------------- | ------------ | ------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------- |
| `transaction.created` | Domain Event | New transaction persisted | `{transaction_id, user_id, wallet_id, amount, type, category_id, recurring_pattern_id, timestamp}` | Wallet, Budget, Analytics |
| `transaction.updated` | Domain Event | Transaction edited        | `{transaction_id, changed_fields, timestamp}`                                                      | Wallet, Analytics         |
| `transaction.deleted` | Domain Event | Transaction soft-deleted  | `{transaction_id, deletion_reason, timestamp}`                                                     | Wallet, Analytics         |

**Event Publishing Infrastructure**:

- **Message Broker**: RabbitMQ 3.12+
- **Topic/Queue Names**: transaction.events, transaction.dlq
- **Retry Policy**: Exponential backoff, 5 attempts, then DLQ
- **Dead Letter Queue**: Yes, per-event DLQ with alerting

### 4.2 Events Consumed

**Events this service listens to**:

| Event Name                  | Source Service    | Purpose                                | Handler Action                               |
| --------------------------- | ----------------- | -------------------------------------- | -------------------------------------------- |
| `recurring.transaction.due` | Scheduler Service | Generate next transaction from pattern | Create transaction, emit transaction.created |
| `wallet.archived`           | Wallet Service    | Prevent posting to archived wallets    | Reject new transactions, flag existing       |

**Event Consumption Configuration**:

- **Consumer Group**: transaction-service
- **Processing Guarantee**: At-least-once
- **Error Handling**: Retry with backoff, DLQ, alert on failure

---

## 5. Service Interfaces

### 5.1 Synchronous Interfaces (REST/gRPC)

**API Endpoints** (High-level overview):

| Endpoint                                | Method | Purpose                                                         | Auth Required | Rate Limit |
| --------------------------------------- | ------ | --------------------------------------------------------------- | ------------- | ---------- |
| `/transactions`                         | POST   | Create income or expense (type required)                        | Yes           | 100/min    |
| `/transactions/{type}/{id}`             | GET    | Retrieve transaction (type=income or expense)                   | Yes           | 120/min    |
| `/transactions/{type}/{id}`             | PUT    | Update transaction (type=income or expense)                     | Yes           | 60/min     |
| `/transactions/{type}/{id}`             | DELETE | Soft delete transaction (type=income or expense)                | Yes           | 30/min     |
| `/transactions/search`                  | GET    | Advanced search/filter across income and expense (unified view) | Yes           | 60/min     |
| `/transactions/bulk`                    | POST   | Bulk create/update                                              | Yes           | 10/min     |
| `/transactions/{type}/{id}/attachments` | POST   | Add attachment metadata                                         | Yes           | 30/min     |
| `/transactions/{type}/{id}/attachments` | GET    | List attachments                                                | Yes           | 60/min     |
| `/attachments/{id}`                     | DELETE | Soft delete attachment                                          | Yes           | 30/min     |
| `/categories`                           | GET    | List categories/subcategories                                   | Yes           | 120/min    |
| `/categories`                           | POST   | Create category                                                 | Yes           | 30/min     |
| `/categories/{id}`                      | PUT    | Update category                                                 | Yes           | 30/min     |
| `/categories/{id}`                      | DELETE | Soft delete category                                            | Yes           | 15/min     |
| `/tags`                                 | GET    | List tags                                                       | Yes           | 120/min    |
| `/tags`                                 | POST   | Create tag                                                      | Yes           | 30/min     |
| `/tags/{id}`                            | PUT    | Update tag                                                      | Yes           | 30/min     |
| `/tags/{id}`                            | DELETE | Soft delete tag                                                 | Yes           | 15/min     |
| `/recurring-patterns`                   | POST   | Create recurring pattern                                        | Yes           | 30/min     |
| `/recurring-patterns`                   | GET    | List recurring patterns                                         | Yes           | 60/min     |
| `/recurring-patterns/{id}`              | GET    | Retrieve recurring pattern                                      | Yes           | 60/min     |
| `/recurring-patterns/{id}`              | PUT    | Update recurring pattern                                        | Yes           | 30/min     |
| `/recurring-patterns/{id}`              | DELETE | Deactivate recurring pattern                                    | Yes           | 15/min     |
| `/recurring-patterns/due`               | GET    | List due recurring patterns (Scheduler only)                    | Yes           | 120/min    |

**Interface Type**:

- gRPC

**API Documentation Location**: docs/openapi/transaction-service.yaml

### 5.2 Asynchronous Interfaces

**Message Queues**:
| Queue Name | Purpose | Message Format |
|-------------------------|---------------------------------|----------------|
| transaction.events | Publish transaction domain events | JSON |
| recurring-transaction-due | Consume recurring triggers | JSON |
| transaction.dlq | Failed event processing | JSON |

### 5.3 Service-to-Service Communication Patterns

| Pattern                 | Used? | Example                                   |
| ----------------------- | ----- | ----------------------------------------- |
| Request/Response (Sync) | Yes   | Validate wallet status via Wallet Service |
| Event-Driven (Async)    | Yes   | Publish transaction.created to RabbitMQ   |
| API Gateway             | Yes   | External clients access via API Gateway   |
| Service Mesh            | No    | N/A                                       |

---

## 6. Data Management

### 6.1 Data Ownership

**Data this service is the SOURCE OF TRUTH for**:

- Income and expense transaction records (metadata, audit trail)
- Unified transaction view for cross-type search/reporting
- Categories (including subcategories) and tags
- Recurring patterns and attachment metadata

**Data this service CACHES from other services**:

- Wallet status (short TTL cache)

### 6.2 Data Consistency Strategy

- **Consistency Model**: Strong consistency for transaction writes; eventual consistency for downstream projections
- **Transaction Management**: Local transactions only

---

## 7. Infrastructure Components

### 7.1 Technology Stack

- **Programming Language**: Go
- **Framework**: net/http with chi router
- **Runtime**: Go 1.22

### 7.2 Data Stores

| Type       | Technology     | Purpose                                    | Backup Strategy               |
| ---------- | -------------- | ------------------------------------------ | ----------------------------- |
| Primary DB | PostgreSQL 15  | Transaction, category, tag, and audit data | Daily full + WAL every 15 min |
| Cache      | Redis 7        | Hot category/tag lists, idempotency keys   | Replicated, no backup         |
| Search     | PostgreSQL FTS | Transaction search/filtering               | Included in DB backups        |

### 7.3 Messaging & Streaming

- **Message Broker**: RabbitMQ 3.12+
- **Topics/Queues Used**: transaction.events, recurring-transaction-due, transaction.dlq

### 7.4 Observability

- **Logging**: ELK Stack (structured JSON logs)
- **Metrics**: Prometheus + Grafana
- **Tracing**: Jaeger
- **Health Check Endpoint**: /health

---

## 8. Non-Functional Requirements

### 8.1 Performance Requirements

- **Expected TPS (Transactions Per Second)**: 1,000 requests/second per service peak
- **Response Time SLA**:
  - P50: < 100ms (read)
  - P95: < 500ms (read), < 2s (write)
  - P99: < 800ms (read), < 3s (write)
- **Throughput**: Support 5,000 concurrent users without degradation

### 8.2 Scalability

- **Scaling Strategy**: Horizontal
- **Auto-scaling Triggers**: CPU > 70%, Memory > 80%
- **Max Instances**: 10 pods
- **Min Instances**: 2 pods

### 8.3 Availability & Reliability

- **Availability SLA**: 99.5%
- **RPO (Recovery Point Objective)**: 1 hour
- **RTO (Recovery Time Objective)**: 4 hours
- **Disaster Recovery Strategy**: Multi-zone deployment with automated backups and restore testing

### 8.4 Security

- **Authentication**: JWT (OAuth2 flows via API Gateway)
- **Authorization**: RBAC (user/admin)
- **Data Encryption**:
  - At rest: Yes, database and object storage encryption
  - In transit: TLS 1.3
- **Secrets Management**: Kubernetes Secrets or Vault
- **PII/Sensitive Data**: Transaction descriptions, merchant data, attachments metadata, user identifiers

### 8.5 Data Retention & Privacy

- **Data Retention Policy**: Financial data retained for 7 years
- **GDPR/Privacy Compliance**: Right to erasure and data portability supported
- **Data Archival Strategy**: Archive transactions older than 12 months to cold storage

---

## 9. Deployment Architecture

### 9.1 Deployment Strategy

- **Deployment Pattern**: Rolling Update
- **Container Orchestration**: Kubernetes
- **CI/CD Pipeline**: GitHub Actions

### 9.2 Environment Configuration

| Environment | Purpose             | Instances        | Database               |
| ----------- | ------------------- | ---------------- | ---------------------- |
| Development | Dev testing         | 1                | Shared dev DB          |
| Staging     | Pre-prod validation | 2                | Staging DB (prod-like) |
| Production  | Live traffic        | 5+ (auto-scaled) | Production DB cluster  |

### 9.3 Network Architecture

- **Service Discovery**: Kubernetes DNS
- **Load Balancer**: NGINX Ingress / AWS ALB
- **API Gateway**: Node/Express API Gateway

---

## 10. Operational Considerations

### 10.1 Monitoring & Alerts

| Metric               | Alert Threshold | Action                    |
| -------------------- | --------------- | ------------------------- |
| Error Rate           | > 0.1%          | Page on-call engineer     |
| Response Time P99    | > 800ms         | Notify team               |
| CPU Usage            | > 80%           | Auto-scale                |
| Database Connections | > 90% of pool   | Alert                     |
| Queue Lag            | > 5 minutes     | Alert and scale consumers |

### 10.2 Runbooks

**Common Operational Scenarios**:

1. **Service Down**: runbooks/transaction-service/service-down.md
2. **Database Connection Pool Exhausted**: runbooks/transaction-service/db-connection-pool.md
3. **High Queue Backlog**: runbooks/transaction-service/queue-backlog.md

### 10.3 Support & Escalation

- **On-Call Team**: Backend Services
- **Escalation Path**: L1 -> L2 -> L3
- **Documentation**: internal-wiki/transaction-service

---

## 11. Migration & Rollback Strategy

### 11.1 Database Migrations

- **Migration Tool**: Flyway
- **Migration Strategy**: Backward compatible changes, versioned migrations

### 11.2 Service Versioning

- **Versioning Strategy**: Semantic versioning with /v1 API prefix
- **Backward Compatibility**: Support 1 prior minor version

### 11.3 Rollback Plan

- **Rollback Trigger**: Error rate > 0.1% or data corruption detection
- **Rollback Process**: Automated deployment rollback
- **Data Rollback Strategy**: Restore from backups and apply compensating transactions

---

## 12. Testing Strategy

### 12.1 Testing Levels

- Unit Tests (Target coverage: 80%)
- Integration Tests
- Contract Tests (with dependent services)
- End-to-End Tests
- Performance Tests

### 12.2 Contract Testing

**Consumer-Driven Contracts**:
| Consumer Service | Contract Location | Tool |
|----------------------|--------------------------------------------|------|
| Budget & Goal Service | contracts/transaction/budget-goal.pact | Pact |
| Wallet Service | contracts/transaction/wallet.pact | Pact |
| Analytics Service | contracts/transaction/analytics.pact | Pact |

---

## 13. Future Considerations

### 13.1 Known Limitations

- Manual transaction entry only (no bank integration)
- Receipt attachments limited to 5 MB
- No OCR or automated categorization in v1

### 13.2 Planned Improvements

- Bank and card integration for automated imports
- OCR/receipt extraction and ML-based categorization
- Advanced fraud and anomaly detection

### 13.3 Deprecation Plan

- N/A for v1

---

## 14. Appendix

### 14.1 Glossary

| Term              | Definition                                                                                         |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| Transaction       | An income or expense record (from separate tables) exposed via a unified view for search/reporting |
| Recurring Pattern | Rule defining repeated transaction generation                                                      |
| Category          | Classification bucket for transactions (system and user-owned), with parent-child nesting          |
| Tag               | User-owned label used to filter transactions                                                       |

### 14.2 References

- Software Requirements Specification: software-requirements-specification.md
- Functional Requirements Specification: functional-requirements-specification.md
- Non-Functional Requirements Specification: non-functional-requirements-specification.md
- Related Services: User Service, Wallet Service, Budget & Goal Service, Analytics Service

### 14.3 Change Log

| Version | Date       | Author            | Changes         |
| ------- | ---------- | ----------------- | --------------- |
| 1.0     | 2025-12-25 | Architecture Team | Initial version |

---

**Document Approval**:

- **Reviewed By**: Pending
- **Approved By**: Pending
- **Date**: 2025-12-25
