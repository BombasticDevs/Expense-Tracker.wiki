# Software Requirements Specification (SRS)

### **Bombastic Devs Expense Tracker - Microservices-Based Web Application**

**Version:** 1.0

**Date:** November 6, 2025

---

## **1. Introduction**

### **1.1 Purpose**

This document defines the software requirements for the Expense Tracker web application. It provides a concise overview of the system's purpose, features, and architecture, serving as a reference for developers, testers, and stakeholders.

### **1.2 Scope**

The Expense Tracker is a cloud-based, microservices-driven platform that enables users to manage personal finances effectively. Core features include:

- Income and expense tracking
- Multi-wallet management
- Budget and goal tracking
- Financial analytics and reporting
- User authentication and account management

The system will initially be web-based and focus on manual transaction entry with no real bank integrations.

### **1.3 Intended Audience**

- **Developers & Architects:** System implementation
- **QA Team:** Test planning and validation
- **Project Managers:** Tracking scope and progress
- **Stakeholders:** Understanding system capabilities

### **1.4 References**

- IEEE Std 830-1998: Software Requirements Specification
- PostgreSQL & MongoDB Documentation
- Docker, Kubernetes, and REST API Design Guidelines

---

## **2. Overall Description**

### 2.1 Product Perspective

The Expense Tracker is a standalone, cloud-based system built using a microservices architecture. It operates independently and does not integrate with banking systems or real financial accounts in its initial version.

### 2.1.1 System Interfaces

- **Frontend**: Next.js responsive web application
- **API Gateway**: Single entry point for all client requests
- **Message Queue**: RabbitMQ for asynchronous communication
- **Databases**: PostgreSQL (relational data), MongoDB (document data)
- **Caching**: Redis for performance optimization
- **Container Orchestration**: Docker & Kubernetes

### 2.1.2 User Interfaces

- Modern, responsive web interface
- Dashboard with financial overview
- Transaction management screens
- Wallet management interface
- Budget and goal tracking screens
- Analytics and reporting dashboards
- User profile and settings

### 2.1.3 Hardware Interfaces

- Standard web browsers (Chrome, Firefox, Safari, Edge)
- Desktop and tablet devices

### 2.1.4 Software Interfaces

- **Frontend**: Next.js 14+, React 18+
- **API Gateway**:  Node / Express Js
- **Microservices**:
    - User Service: Node.js/Express + MongoDB
    - Transaction Service: Go + PostgreSQL
    - Wallet Service: .NET 8 + PostgreSQL
    - Budget & Goal Service: Node.js/Express + PostgreSQL
    - Analytics Service: Python/FastAPI + PostgreSQL + Redis
    - Notification Service: Node.js/Express + MongoDB
    - Scheduler Service: Node.js/Express
- **Message Broker**: RabbitMQ 3.12+
- **Databases**: PostgreSQL 15+, MongoDB 6+
- **Cache**: Redis 7+

### 2.1.5 Communication Interfaces

- HTTPS (TLS 1.3) for all client-server communication
- REST APIs with JSON payload
- WebSocket for real-time notifications (optional)
- Internal gRPC communication between services (optional)

### 2.2 Product Functions

**Core Features:**

1. User registration and authentication
2. Transaction management (income and expense tracking)
3. Multi-wallet management with inter-wallet transfers
4. Budget creation and monitoring
5. Financial goal setting and tracking
6. Comprehensive reporting and analytics
7. Multi-currency support
8. Recurring transaction scheduling
9. Category-based organization
10. Advanced search and filtering

**Future Features:**

1. Machine learning-based budgeting suggestions
2. Automated transaction detection from emails/messages
3. Voice assistant integration
4. Receipt and invoice upload/OCR
5. Peer-to-peer transfers and bill splitting

### 2.3 Constraints

### 2.3.1 Regulatory Constraints

- Must comply with GDPR for data protection
- Data encryption at rest and in transit
- User data portability requirements
- Right to be forgotten implementation

### 2.3.2 Technical Constraints

- Web-based only (no native mobile apps in v1)
- No offline capability
- No real bank account integration
- RESTful API architecture only

### 2.3.3 Business Constraints

- Free application (no revenue model)
- Standard operational budget
- Hybrid deployment model

### 2.4 Assumptions and Dependencies

### 2.4.1 Assumptions

- Users have stable internet connectivity
- Users have modern web browsers
- Users understand basic financial terminology
- Users will manually enter transactions

### 2.5.2 Dependencies

- Availability of cloud infrastructure
- Docker and Kubernetes deployment environment
- PostgreSQL and MongoDB database services
- RabbitMQ message broker
- SSL certificate for HTTPS
- Domain name and DNS configuration

---

## **3. System Architecture**

### **3.1 Overview**

A microservices architecture is adopted for scalability and maintainability. Services communicate via REST and RabbitMQ events.

<img width="1332" height="596" alt="image" src="https://github.com/user-attachments/assets/7074b36a-1e28-4258-b33f-c4d0793ba597" />

**Main Services:**

- **API Gateway:** Request routing, authentication
- **User Service:** User management & authentication
- **Transaction Service:** Expense/income management
- **Wallet Service:** Wallets & transfers
- **Budget & Goal Service:** Financial planning
- **Analytics Service:** Reports & dashboards
- **Notification Service:** Alerts & reminders

### **3.2 Deployment Architecture**

Each service runs as a Docker container orchestrated by Kubernetes. PostgreSQL and MongoDB databases are separately deployed with persistence volumes. Redis is used for caching.

### 3.2 Microservices Description

### 3.2.1 API Gateway Service

**Technology**: Node / Express Js

**Purpose**: Single entry point for all client requests

**Responsibilities**:

- Request routing to appropriate microservices
- Authentication and authorization (JWT validation)
- Rate limiting and throttling
- Request/response logging
- API versioning management
- CORS handling
- Response aggregation (when needed)

**Endpoints**: Acts as proxy to all backend services

### 3.2.2 User Service

**Technology**: Node.js/Express + MongoDB

**Purpose**: User management and authentication

**Database**: MongoDB (flexible user preferences and settings)

**Responsibilities**:

- User registration and email verification
- User authentication (Email/Password,  OIDC)
- JWT token generation and validation
- User profile management
- Password reset and recovery
- User preferences and settings

### 3.2.3 Transaction Service

**Technology**: Go + PostgreSQL

**Purpose**: Core transaction management

**Database**: PostgreSQL (ACID compliance, complex queries)

**Responsibilities**:

- Create, read, update, delete transactions
- Transaction categorization and tagging
- Search and filter transactions
- Transaction validation
- Recurring transaction management
- Multi-currency transaction handling
- Transaction statistics and aggregations
- Bulk transaction operations

**Key Tables**:

- income transactions
- expense transactions
- categories
- subcategories
- tags
- recurring_patterns

### 3.2.4 Wallet Service

**Technology**: .NET 8 (C#) + PostgreSQL

**Purpose**: Virtual wallet management

**Database**: PostgreSQL (transactional integrity)

**Responsibilities**:

- Create and manage virtual wallets
- Calculate wallet balances
- Inter-wallet transfers (atomic operations)
- Wallet transaction history
- Multi-currency wallet support
- Wallet types management
- Transfer validation and rules enforcement

**Key Tables**:

- wallets
- wallet_types
- wallet_transfers
- wallet_balances (materialized view)

### 3.2.5 Budget & Goal Service

**Technology**: Node.js/Express + PostgreSQL

**Purpose**: Budget and financial goal management

**Database**: PostgreSQL (relational data, complex queries)

**Responsibilities**:

- Create and manage budgets
- Budget period management (weekly, monthly, quarterly, yearly)
- Budget tracking and utilization calculation
- Budget alerts and notifications
- Budget rollover handling
- Financial goal creation and tracking
- Goal progress calculation
- Goal milestone management
- Goal deadline monitoring

**Key Tables**:

- budgets
- budget_categories
- budget_periods
- budget_alerts
- goals
- goal_milestones
- goal_progress

### 3.2.6 Analytics & Reporting Service

**Technology**: Python/FastAPI + PostgreSQL + Redis

**Purpose**: Data analytics and report generation

**Database**: PostgreSQL (read-heavy operations)

**Cache**: Redis (expensive calculations)

**Responsibilities**:

- Generate financial reports
- Spending analysis by category, merchant, time
- Income vs expense analysis
- Cash flow calculations
- Trend analysis and forecasting
- Category distribution analysis
- Budget performance reports
- Goal progress reports
- Custom date range reports
- Export reports (PDF, CSV, Excel)
- Data aggregation and caching

**Key Reports**:

- spending_analysis
- income_expense_comparison
- cash_flow_report
- category_breakdown
- wallet_balance_report
- budget_performance
- goal_progress_report

### 3.2.7 Notification Service

**Technology**: Node.js/Express + MongoDB + RabbitMQ

**Purpose**: Asynchronous notification processing

**Database**: MongoDB (notification logs)

**Message Queue**: RabbitMQ consumer

**Responsibilities**:

- Process notification events from queue
- Send in-app notifications
- Email notification delivery (future)
- SMS notification delivery (future)
- Notification preferences management
- Notification history and logs
- Real-time notification push (WebSocket)

**Key Collections**:

- notifications
- notification_preferences
- notification_logs

### 3.2.8 Scheduler Service

**Technology**: Node.js/Express

**Purpose**: Background job scheduling

**Responsibilities**:

- Process recurring transactions
- Budget period resets and rollovers
- Goal deadline checks
- Daily/weekly/monthly report generation
- Data archival jobs
- Cleanup and maintenance tasks

**Scheduled Jobs**:

- Recurring transaction creation (hourly)
- Budget period rollover (daily at midnight)
- Goal deadline notifications (daily)
- Weekly summary reports (weekly)
- Data archival (monthly)

### 3.3 Communication Patterns

### 3.3.1 Synchronous Communication

- Client → API Gateway: REST/HTTPS
- API Gateway → Services: REST/HTTP
- Service → Service: REST/HTTP (when immediate response needed)

### 3.3.2 Asynchronous Communication

- Services → RabbitMQ → Notification Service
- Services → RabbitMQ → Scheduler Service

**Event Examples**:

- `transaction.created` → Update wallet balance, check budget
- `budget.exceeded` → Send notification
- `goal.milestone.reached` → Send notification
- `recurring.transaction.due` → Create transaction

### 3.4 Data Management

### 3.4.1 Database Strategy

**PostgreSQL** (Primary relational data):

- Transactions
- Wallets and transfers
- Budgets and goals
- User financial data
- Strong consistency requirements
- Complex queries and joins

**MongoDB** (Document-based data):

- User profiles and preferences
- Notification logs
- Session management
- Flexible schema requirements

**Redis** (Caching layer):

- Session storage
- Frequently accessed reports
- Aggregated statistics
- Rate limiting counters

### 3.4.2 Data Consistency

- Strong consistency for financial transactions
- Eventual consistency for notifications and logs
- Distributed transactions using the Saga pattern
- Optimistic locking for concurrent updates

### 3.5 Deployment Architecture

### 3.5.1 Containerization

- Each microservice is in a separate Docker container
- Docker Compose for local development
- Kubernetes for production orchestration

### 3.5.2 Kubernetes Resources

- Deployments: One per microservice
- Services: ClusterIP for internal, LoadBalancer for API Gateway
- ConfigMaps: Environment-specific configuration
- Secrets: Sensitive data (DB credentials, API keys)
- Persistent Volumes: Database storage
- Horizontal Pod Autoscaler: Auto-scaling based on CPU/memory

### 3.5.3 High Availability

- Multiple replicas per service (minimum 2)
- Database read replicas for analytics
- Load balancing across pods
- Health checks and auto-recovery
- Rolling updates with zero downtime

### 3.6 Scalability Strategy

### 3.6.1 Horizontal Scaling

- Stateless services scale horizontally
- Kubernetes HPA based on metrics
- Database connection pooling

### 3.6.2 Vertical Scaling

- Increase resources for database instances
- Optimize queries and indexes

### 3.6.3 Caching Strategy

- Redis for frequently accessed data
- Application-level caching
- Database query result caching
- CDN for static assets (future)

---

## **4. Functional Requirements**

### **4.1 User Management**

- Register new users with email/password
- Login and issue JWT tokens
- Manage profile and preferences (currency, timezone, etc.)
- Reset or change passwords securely

### **4.2 Transaction Management**

- Add, edit, and delete transactions (income or expense)
- Categorize transactions with custom categories
- View transactions with filters and search options
- Manage recurring transactions (daily, weekly, monthly)

### **4.3 Wallet Management**

- Create and view multiple wallets
- Transfer funds between wallets with balance updates
- Adjust balances manually with audit tracking

### **4.4 Budget Management**

- Create and monitor budgets per category, wallet, or overall
- View utilization and receive alerts at thresholds (50%, 80%, 100%)
- Automatic rollover at period end (optional)

### **4.5 Goal Management**

- Set financial goals (e.g., savings, debt payoff)
- Track progress manually or via linked wallet
- Receive milestone notifications

### **4.6 Reporting & Analytics**

- Dashboard summary of key metrics
- Reports: income vs expense, category breakdown, budget performance
- Data export (PDF, CSV, XLSX)

### **4.7 Notifications**

- In-app notifications for key financial events (budget alerts, goals)
- Configurable notification preferences

---

## **5. Non-Functional Requirements**

### **5.1 Performance**

- API read/write < 500ms
- Dashboard load < 2 seconds
- Support 5,000 concurrent users initially

### **5.2 Security**

- JWT-based authentication
- Encrypted passwords (bcrypt)
- HTTPS/TLS 1.3 for all communication
- Role-based access control
- GDPR-compliant data handling

### **5.3 Availability**

- 99.5% uptime target
- Rolling deployments via Kubernetes
- Daily database backups

### **5.4 Usability**

- Responsive, minimal UI for web browsers
- Consistent navigation and feedback
- Accessibility (WCAG 2.1 AA)

### **5.5 Maintainability**

- Modular microservices with versioned APIs
- CI/CD pipeline automation
- Centralized logging and monitoring

### **5.6 Scalability**

- Horizontal scaling for stateless services
- Database read replicas for analytics

---

## **6. Data Model Overview**

### **6.1 Key Entities**

- **User:** Credentials, preferences
- **Wallet:** ID, name, balance, currency
- **Transaction:** Type, amount, category, wallet, date
- **Budget:** Amount, category, period, utilization
- **Goal:** Target, progress, milestones
- **Notification:** Type, message, read status

### **6.2 Data Storage**

- PostgreSQL for relational data (transactions, budgets, goals)
- MongoDB for user profiles and notifications
- Redis for caching frequent queries

---

## **7. System Constraints & Compliance**

- Complies with GDPR data protection and retention policies
- Uses open-source and cloud-native technologies
- Limited to web browsers (Chrome, Edge, Safari, Firefox)

---

## **8. Appendices**

**Abbreviations:**

- API: Application Programming Interface
- JWT: JSON Web Token
- GDPR: General Data Protection Regulation
- CRUD: Create, Read, Update, Delete