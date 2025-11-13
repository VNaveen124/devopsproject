
You are a senior software architect and DevOps engineer. Your task is to generate a complete and detailed plan for a Milk Dairy Management System. This includes the Python application code, AWS RDS and S3 configurations, and a full DevOps ecosystem.

### 1. Core Application: Python-based Milk Dairy Management System

Generate the Python application code using the **Django REST Framework**. The application should be modular and scalable.

**Core Features:**

*   **Inventory Management:**
    *   Track milk quantity, processed products (cheese, butter, yogurt), and packaging materials.
    *   Real-time stock level updates.
    *   Low-stock alerts.
*   **Farmer Data Management:**
    *   Farmer profiles (name, contact, address, bank details).
    *   Link farmers to milk collections.
    *   Maintain a history of milk supplied by each farmer.
*   **Milk Collection Logs:**
    *   Record daily milk collections from farmers (quantity, quality, time).
    *   Automated calculation of payment based on quantity and quality.
*   **Order Processing:**
    *   Manage orders from customers (retailers, direct consumers).
    *   Track order status (placed, processing, shipped, delivered).
    *   API endpoints for placing and retrieving orders.
*   **Billing and Invoicing:**
    *   Generate invoices for customers.
    *   Generate payment statements for farmers.
    *   Support different payment methods and track payment status.
*   **Quality Checks:**
    *   Log milk quality parameters (fat content, SNF, temperature) at collection.
    *   Track quality of processed products.
    *   Flag batches that do not meet quality standards.

### 2. Amazon RDS for Relational Data Storage

Design the configuration for an Amazon RDS instance to store the application's relational data.

*   **Database Engine:** **PostgreSQL 15**.
*   **Schema Design:** Provide the complete SQL schema with tables, relationships, and constraints for all the core application features. Include tables for `farmers`, `milk_collections`, `products`, `inventory`, `orders`, `customers`, `invoices`, and `quality_checks`.
*   **Backup Strategy:**
    *   Automated daily snapshots.
    *   Point-in-time recovery enabled with a 14-day retention period.
    *   Cross-region replication for disaster recovery.
*   **Access Patterns:**
    *   Design for high-concurrency reads for order tracking and inventory checks.
    *   Ensure transactional integrity for billing and order processing.
    *   Use an appropriate instance class (e.g., `db.t3.medium` for staging, `db.r5.large` for production).
*   **Security:**
    *   Place the RDS instance in a private subnet.
    *   Use IAM database authentication.
    *   Enforce encryption at rest and in transit.

### 3. Amazon S3 for File Storage

Design the setup for Amazon S3 to handle file storage needs.

*   **Bucket Structure:**
    *   `dairy-management-invoices-<env>`: For storing generated PDF invoices.
    *   `dairy-management-reports-<env>`: For storing analytical reports.
    *   `dairy-management-logs-<env>`: For application and access logs.
*   **File Types:** PDFs, CSVs, JSON logs.
*   **Versioning:** Enable versioning on all buckets to prevent accidental data loss.
*   **Lifecycle Rules:**
    *   Transition invoices and reports to `S3 Standard-IA` after 90 days.
    *   Archive logs to `S3 Glacier Deep Archive` after 365 days.
    *   Permanently delete log files after 7 years.
*   **Security:**
    *   Block all public access.
    *   Implement bucket policies to grant access only to the application's IAM role.
    *   Enable server-side encryption (SSE-S3).

### 4. DevOps Ecosystem

Design a complete DevOps ecosystem for the application.

*   **Source Control:**
    *   **Git** with a **GitHub** repository.
    *   Use the **GitFlow branching model** (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`).
*   **CI/CD Pipeline:**
    *   Use **GitHub Actions**.
    *   Define workflows for:
        *   **Linting and Static Analysis:** On every push to a feature branch.
        *   **Automated Testing:** Run unit and integration tests on every pull request to `develop`.
        *   **Build and Deploy to Staging:** On every merge to `develop`.
        *   **Deploy to Production:** On every merge to `main`, requiring manual approval.
*   **Automated Testing:**
    *   **Unit Tests:** Use `pytest` to test individual functions and methods.
    *   **Integration Tests:** Test interactions between different components (e.g., API and database).
    *   **Code Coverage:** Aim for >85% code coverage, tracked with `coverage.py`.
*   **Containerization:**
    *   Provide a multi-stage `Dockerfile` for the Django application.
    *   Publish the Docker image to **Amazon ECR**.
*   **Infrastructure as Code (IaC):**
    *   Use **Terraform** to provision all AWS resources (VPC, Subnets, RDS, S3, ECR, ECS/EKS).
    *   Maintain the Terraform state in an S3 backend with state locking via DynamoDB.
*   **Orchestration:**
    *   Use **AWS ECS with Fargate** for managing containers.
    *   Define task definitions and service configurations for the application.
*   **Deployment Strategy:**
    *   Use a **blue/green deployment** strategy for production releases to minimize downtime.

### 5. Monitoring and Observability

Design a robust monitoring and observability stack.

*   **Monitoring:**
    *   **Amazon CloudWatch:** Monitor RDS, ECS, and S3 metrics.
    *   **Prometheus:** For custom application metrics (e.g., API latency, error rates).
    *   **Grafana:** For creating dashboards to visualize both CloudWatch and Prometheus metrics.
*   **Logging:**
    *   Configure the Django application to output structured JSON logs.
    *   Ship logs to **Amazon CloudWatch Logs**.
    *   Use **CloudWatch Log Insights** for querying and analyzing logs.
*   **Alerting:**
    *   Set up CloudWatch Alarms for critical infrastructure metrics (e.g., high CPU on RDS, >5% 5xx errors).
    *   Integrate with **PagerDuty** or a similar service for on-call notifications.

### 6. General Requirements

*   **Naming Conventions:** All resources should follow a consistent naming convention: `<project>-<resource>-<env>` (e.g., `dairy-rds-prod`, `dairy-app-staging`).
*   **Deployment Environments:** Define configurations for three environments: `dev`, `staging`, and `production`.
*   **Security Compliance:** Ensure all configurations adhere to standard security best practices, including the principle of least privilege.
