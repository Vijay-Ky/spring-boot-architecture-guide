# Spring Boot Architecture Guide

Enterprise patterns, project structure, security, and observability standards for production Spring Boot applications.

## Table of Contents
1. [Layered & Modular Architecture](#layered--modular-architecture)
2. [REST API Design](#rest-api-design)
3. [Security (JWT & OAuth2)](#security-jwt--oauth2)
4. [Data Access & Transactions](#data-access--transactions)
5. [Observability & Actuator](#observability--actuator)
6. [Containerization](#containerization)

---

## Layered & Modular Architecture
- **Package by feature** (e.g. `com.app.orders`, `com.app.payments`) rather than package by layer (`controllers`, `services`, `repositories`).
- **Controller:** Thin HTTP adapters—validate input (`@Valid`), delegate to service, map to response DTOs.
- **Service:** Business logic and `@Transactional` boundaries.
- **Repository:** Spring Data JPA / JDBC interfaces; never expose JPA entities directly in API responses.

## REST API Design
- Use plural nouns for resources (`/api/v1/orders`, `/api/v1/users/{id}`).
- Standardize error responses using **RFC 7807 `ProblemDetail`** via `@RestControllerAdvice`.
- Enforce pagination (`Pageable`) on all list endpoints.

## Security (JWT & OAuth2)
- Stateless session management (`SessionCreationPolicy.STATELESS`) for REST APIs.
- Store secrets in environment variables or a secrets manager—never in `application.yml`.
- Apply `@PreAuthorize` at the service/controller boundary for role-based access control.

## Data Access & Transactions
- Keep `@Transactional` scopes as short as possible; never make external HTTP calls inside an open DB transaction.
- Use `@Transactional(readOnly = true)` for query methods.
- Prevent N+1 queries with `@EntityGraph` or explicit `JOIN FETCH` queries.

## Observability & Actuator
- Expose `/actuator/health`, `/actuator/info`, and `/actuator/prometheus` on a separate management port or protected internal network.
- Use structured JSON logging with correlation IDs (`traceId`, `spanId`) via Micrometer Tracing.

## Containerization
- Use multi-stage Docker builds with a lightweight JRE base image (`eclipse-temurin:21-jre-alpine`).
- Run as a non-root user inside the container.

---
Maintained by [Vijay Kumar K Y](https://github.com/Vijay-Ky) · [Doctor Java Technologies](https://doctorjava.in)
