# Course :: การออกแบบ API และ Best Practices


## Outline

### Introduction to REST API
* REST Constraints
* REST API design best practices
  * Resource Modeling and Naming
  * Request
    * HTTP request methods
    * Pagination, filter, sort
  * Response
    * Status Codes
    * Data format
  * API documentation
    * Swagger/OpenAPI
    * Design-first vs Code-first
  * Security 
    * Authentication and Authorization
  * Performance
  * Scalability
  * Versioning
* Workshop :: Design your REST API

### API architecture design
* Evolution of software architecture
  * N-tiers
  * Microservices
* Design architecture for better performance and scalability
  * Working with database (SQL and NoSQL)
    * Design for read vs DEsign for write operation 
    * Normalization vs Denormalization
    * SQL tuning
    * Database connection pool
  * Working with Data caching
    * Caching strategy
    * Working with Key-value database
      * Redis
* Workshop :: Design your architecture

### API security
* Authentication and Authorization
* API Rate limiting
* Health check
* Circuit breaker
* Working with API Gateway
* Workshop

### API observability
* Centralized logging
  * Structured log
  * Design format of logging
* Application metric
  * Prometheus and grafano
* Distributed tracing
  * OpenTelemetry
  * Jaeger
* Workshop with API observability

### Develop REST API with .NET C#
* Create project with Web API
* Dependency Injection in .NET C# project
* Basic project structure
  * Controller
  * Service/Business
  * Repository
* Working with Database
    * Working with EF Core
    * Database migration process
* Properties of REST API in project
  * API documentation with Swagger
  * Testing
    * Unit and Integration testing with xunit
    * API testing with postman and newman
  * Observability service
    * Logging with NLog
    * Metric with prometheus
    * Tracing with OpenTelemetry and Jaeger
* Workshop :: Building REST API
  * Design
  * Develop
  * Testing
  * Deploy


  