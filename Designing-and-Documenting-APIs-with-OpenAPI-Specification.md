# Designing and Documenting APIs with OpenAPI Specification
* 2 days

## Outline

### Day 1: Foundations of API-First Design and OpenAPI 3.x Specification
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
* Introduction to API-First & OpenAPI
  * Code-first vs. Design-first workflows
  * Why write a contract before writing code?
  * Overview of OpenAPI Specification (OAS): History (Swagger to OpenAPI), versions (OAS 3.0 vs 3.1)
    * API lifecycle (Design $\rightarrow$ Mock $\rightarrow$ Build $\rightarrow$ Test $\rightarrow$ Document)
  * Setting Up the Tooling Environment:
    * VS Code extensions for OpenAPI (Swagger Viewer, Redocly, Spectral)
    * Swagger Editor (Browser-based)
  * Anatomy of an OpenAPI Document
  * Request/Response Structures & Data Models

### Day 2: Advanced Modeling, Governance, Mocking, and Automation
* Advanced Schema Design & Security Schemes
  * Data Composition
  * Security & Authentication Modeling
* API Linting, Style Guides, and Mock Servers
  * API Governance with Spectral
  * Spinning up local mock servers using OpenAPI specifications (via Prism, Stoplight, or Redocly) to test workflows before backend implementation
* Code Generation & Documentation Pipelines
  * Documentation Generation
  * Code-First vs. Design-First Synchronization
    * Generating server stubs and client SDKs using OpenAPI Generator (Java, Node.js, Python, Go, etc.)
    * Extracting specs from existing code frameworks (e.g., FastAPI, Springdoc, NestJS)
  * CI/CD Integration
    * Automating validation, linting, and breaking change detection in GitHub Actions / GitLab CI pipelines 