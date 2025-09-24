## Course :: Develop RESTful API with .NET 8 C#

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