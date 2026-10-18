# Course :: Develop RESTful API with Python
* 2 days

## Software requirements
* Python
* VSCode
* Postman

## Outline

### Day 1 : Python Basics
* Objective
  * Build a strong foundation in Python programming
* Introduction to Python: History, Features, and Installation
* Development workflow
  * Code formatting (lint tools)
    * Ruff
  * Testing with pytest and doctest
* Package management
  * pip
  * uv
* Python Syntax: Variables, Data Types, and Operators
* Control Flow: if-else and Loops (for, while)
* Functions and Modules: Creating, Importing, and Using Modules
* Data Validation framework
  * Pydantic
* Error handling
* Python best practices
* List comprehensive
* Workshop
  * CLI application
* Introduction to REST APIs: What and Why?
* Setting up Flask/Fast API for API Development
* Building Basic Endpoints: GET, POST, PUT, DELETE

### Day 2 : Developing REST APIs with Python and Database
* Introduction to REST APIs: What and Why?
* Setting up Flask/Fast API for API Development
* Building Basic Endpoints: GET, POST, PUT, DELETE
* Error Handling and Validations in APIs
* Testing
  * Unit testing with pytest
  * API testing with Postman
* Introduction to Databases with SQL and NoSQL
  * SQLite and PostgreSQL
  * Redis caching
* Design data model with use cases
  * Normalization vs De-normalization
  * Design for write and Design for Read
  * Working with indexing
  * Explain and analyze query

# Course :: Develop RESTful API with .NET C#

### Software requirements
* [VS Code](https://code.visualstudio.com/)
* [.NET in Visual Studio Code](https://code.visualstudio.com/docs/languages/dotnet)
* [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* [Postman](https://www.postman.com/downloads/)

### Check .NET SDK in command line
```
$dotnet --version
```

### Course Outline

* Create project with .NET
  * Create solution and project
    * Working with dotnet cli
      * Web API
      * Testing with xunit
    * Basic project structure
    * Download dependency with nuget
* Essential features of C# to develop REST API
    * Data types
    * Asynchronous Programming (async/await)
    * Null Safety
    * Data Handling and Serialization/Deserialization
      * JSON
      * Object-Relational Mapping (ORM) with Dapper
    * Error Handling and Logging
    * Dependency Injection (DI)

* Develop REST API with .NET C#
    * Create project with Web API
    * Basic project structure
      * Controller
      * Service/Business
      * Repository
    * RESTful Design
      * Resource-Oriented Design
      * HTTP Methods
      * HTTP Status Codes
      * Input Validation
    * Properties of REST API
      * API documentation with Swagger
      * API Testing
        * xunit
        * postman and newman
      * Observability service
        * Logging with NLog
        * Metric with prometheus
        * Tracing with OpenTelemetry and Jaeger
    * Working with Database
       * ORM with Dapper
       * Working with SQLite
