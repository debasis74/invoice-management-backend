# IAM Service

Identity and Access Management service for the AI Invoice Management System. Manages organizations, users and access permissions across the platform.

## Responsibilities

- Organization registration, onboarding and lifecycle management.
- User provisioning, invitations and membership management.
- Role-based access control (RBAC) and permission management.
- Organization switching for users with multiple memberships.
- Keycloak integration and JWT validation for protected APIs.
- Internal authorization APIs for other backend services.
- Audit logging for identity and access changes.

## Architecture

Keycloak handles authentication, credentials, token issuance and session management. IAM validates access tokens and manages application-specific organizations, memberships, roles and permissions. AR Service consults IAM to verify tenant access and business permissions.

IAM owns its PostgreSQL database (`iam_db`). It does not access AR's database or manage invoice and payment data.

## Planned Technology Stack

- Java 25 LTS (Eclipse Temurin)
- Spring Boot, Spring MVC and Spring Security
- Keycloak, OAuth 2.0, OpenID Connect and JWT
- PostgreSQL, Spring Data JPA, Hibernate and Flyway
- Gradle Wrapper
- Docker

## Local Development

Prerequisites: JDK 25, PostgreSQL and Keycloak. Gradle is provided through the repository's wrapper.

Once the Spring Boot module and local configuration are in place, run from the repository root:

```powershell
.\gradlew.bat :services:iam-service:bootRun
```

Linux/macOS:

```bash
./gradlew :services:iam-service:bootRun
```

Planned local port: `8081`.

## Current Status

Initial project setup. The responsibilities, integrations and technology stack above describe the planned implementation. Local configuration and API documentation will be added as development progresses.
