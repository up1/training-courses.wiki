# Course :: Develop RESTFul API with .NET C#
* 4 days

## Target Audience
* Intermediate to Advanced C# / .NET Developers

## Prerequisites
* Familiarity with C#, Object-Oriented Programming, and basic SQL concepts

## Software requirements
* .NET
* VS Code 
* Docker
* Git

## Outline

### Day 1 : REST API Development, Architecture Design & Observability
* Architecture & Enterprise REST API Design
  * Project Structure & Software Architecture
    * Transitioning from Monolith to Modular Monolith and Clean Architecture / Vertical Slice Architecture
    * Project structure for maintainable
    * Managing dependencies with Dependency Injection (Lifetimes, Service Scopes, Keyed Services)
  * Modern REST API Design Principles
    * Controllers vs. Minimal APIs (when to use each)
    * API Versioning techniques (Header, Query String, URL Path)
    * Request/Response models, DTOs, and mapping strategies (Mapperly / AutoMapper)
    * Request Validation pipelines using FluentValidation and MediatR/CQRS
    * Standardized HTTP Response formats and global exception handling (IExceptionHandler, ProblemDetails)
* Logging with Serilog & Structured Logging
  * Log levels, contextual logging (Correlation IDs across async boundaries), and sinks (Elasticsearch/Seq/OpenTelemetry)
  * Redacting Sensitive Data (PII) from logs
* Metrics & Diagnostics
  * Creating custom metrics with System.Diagnostics.Metrics (Counter, Histogram)
  * Monitoring system resource usage, runtime metrics, and custom business KPIs
* Distributed Tracing with OpenTelemetry
  * Understanding ActivitySource and W3C Trace Context standards
  * Instrumentation of HTTP Requests, Database Queries, and gRPC
  * Exporting traces and metrics to Jaeger / Prometheus / Grafana / OTLP collectors
* Health Checks
  * Building readiness and liveness endpoints (/healthz/ready, /healthz/live) for container orchestrators (Kubernetes)

### Day 2 : Data Access with EF Core & Dapper
* Entity Framework Core (EF Core) Deep Dive
  * Domain-Driven Database Design
    * Entity configurations using Fluent API, Value Objects, and Owned Entity Types
    * Soft Deletes, Auditing (CreatedAt, ModifiedBy), and Global Query Filters
    * Migration strategies in CI/CD pipelines, zero-downtime database schema deployments
* Performance Tuning & Query Optimization
  * Tracking vs. Non-Tracking queries (AsNoTracking, AsNoTrackingWithIdentityResolution)
  * Resolving the N+1 query problem, explicit loading, eager loading (Include / ThenInclude), and projection loading (Select)
  * Compiled Queries, DbContext Pooling (AddDbContextPool), and Split Queries (AsSplitQuery)
* High-Performance Data Access with Dapper
  * When to pick EF Core vs. Dapper (CQRS read/write separation pattern)
  * Multi-mapping (1:1, 1:N relations), dynamic parameters, and stored procedure execution
  * Buffering vs. Unbuffered queries and memory efficient streaming (IAsyncEnumerable)
* Concurrency & Security
  * Managing optimistic concurrency (RowVersions/Tokens) and pessimistic locking
  * Preventing SQL Injection and configuring safe parameters in raw queries

### Day 3 : High-Performance Caching Strategies
* Caching Foundations
  * Caching topology: In-Memory, Distributed Cache, and Multi-Level Caching (L1/L2)
  * Cache patterns: Cache-Aside, Write-Through, Write-Behind, and Read-Through
  * Eviction policies: Absolute vs. Sliding Expirations, Memory Limits, and Cache Invalidation
* In-Memory Caching (IMemoryCache)
  * Thread-safety, thread-race conditions, and avoiding cache stampedes (Thundering Herd Problem)
  * Using SemaphoreSlim and LazyCache patterns for thread-safe cache misses
* Distributed Caching with Redis (IDistributedCache & StackExchange.Redis)
  * Setting up Redis instance and serialization strategies (System.Text.Json vs. Protobuf/MessagePack)
  * Hybrid caching using HybridCache in modern .NET (combining in-memory speed with Redis reliability)
  * Handling cache stampedes using Redis distributed locks (RedLock)
* ASP.NET Core Middleware Caching
  * Output Caching (AddOutputCache) vs. Response Caching (AddResponseCaching)
  * Resource tagging and invalidating cached responses on demand
  * Caching HTTP client responses using Delegating Handlers

### Day 4 : Comprehensive API Testing & Quality Assurance
* Testing strategies
* Unit Testing Strategy
  * Structuring tests using xUnit, FluentAssertions, and NSubstitute/Moq
  * Testing business logic layer, domain entities, and CQRS handlers
  * Mocking data dependencies vs. using In-Memory databases (and why In-Memory DbContext shouldn't be used for tests)
* Integration Testing with WebApplicationFactory
  * In-memory test server setup using Microsoft.AspNetCore.Mvc.Testing
  * Test customization: Replacing real services with test doubles (Authentication, External Gateways)
  * Managing database state between tests using Respawn or transaction rollback blocks
* Real Dependency Testing with Testcontainers
  * Spinning up real SQL Server, PostgreSQL, and Redis containers dynamically using Testcontainers for .NET
  * Writing true integration tests against real relational engines
* API Consumer & Contract Testing
  * Mocking external HTTP services with WireMock.NET
  * Validating API request/response contracts
* Performance & Load Testing
  * Writing automated load/stress tests using JMeter or K6
  * Profiling memory allocation, thread contention, and execution hot paths under load