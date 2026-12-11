# AR Service

Accounts Receivable service for the AI Invoice Management System. Manages the lifecycle of customer invoices, payments and outstanding receivables.

## Responsibilities

- Customer management and payment terms.
- Invoice creation, tracking, PDF generation and credit notes.
- Payment recording, allocation, reversal and reconciliation.
- Bulk CSV import of invoices and payments, including asynchronous processing and retries.
- Accounts receivable aging, outstanding balances and collection analytics.
- Dashboards, reports and exports.
- Payment reminders, notifications and approval-based AI-assisted collections.
- Tenant schema provisioning, database routing and business data isolation.
- Audit logging for business operations.

## Architecture

AR owns its PostgreSQL database (`ar_db`), with a separate business-data schema for each organization. It validates Keycloak-issued JWTs and uses IAM Service to verify organization membership and required permissions before accessing tenant data.

Business capabilities will initially be organized as internal modules rather than separate microservices. Kafka, Redis and other infrastructure will be introduced as their use cases are implemented.

## Planned Technology Stack

- Java 25 LTS (Eclipse Temurin)
- Spring Boot, Spring MVC and Spring Security
- PostgreSQL, Spring Data JPA, Hibernate and Flyway
- Keycloak-issued JWTs and IAM integration
- Kafka for asynchronous processing and events
- Redis for caching where needed
- S3-compatible object storage for files
- Spring AI for selected AI-assisted workflows
- Gradle Wrapper and Docker

## Local Development

Prerequisites: JDK 25, PostgreSQL, Keycloak and IAM Service for protected business workflows. Additional infrastructure will be required as relevant features are implemented.

Once the Spring Boot module and local configuration are in place, run from the repository root:

```powershell
.\gradlew.bat :services:ar-service:bootRun
```

Linux/macOS:

```bash
./gradlew :services:ar-service:bootRun
```

Planned local port: `8082`.

## Current Status

Initial project setup. The responsibilities, integrations and technology stack above describe the planned implementation. Local configuration and API documentation will be added as development progresses.
