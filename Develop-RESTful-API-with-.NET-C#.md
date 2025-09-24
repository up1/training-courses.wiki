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

* Introduction to Test-Driven Development
    * What is TDD ?
    * Test-Driven Development Cycle
    * Why TDD ?

* Workshop :: Demonstrating TDD and exercise with pairing programming style
    * Introduce problem of exercise
    * Workshop with pairing programming style
    * Summary result from workshop

* Introduction to xUnit (Unit testing for Java)
    * Structure of good unit test (GUT)
      * AAA (Arrange, Act, Assert)
    * xUnit life cycle
    * xUnit in practice
    * Data-Driven Test with xUnit
    * Working with dependencies
      * External APIs
      * Database

* TDD in real world :: Good design for testability
    * Introduction to SOLID design principle
    * Single Responsibility Principle
    * Open/Closed Principle
    * Interface Segregation Principle
    * Dependency Inversion Principle

* Workshop :: Exercise with SOLID design principle
    * Introduce problem of exercise
    * Design application
    * Workshop with pairing programming style
    * Summary result from workshop

* TDD in real world :: Test Double
    * Introduction to Test Double
    * Fake
    * Stub
    * Mock
    * Demonstrating Test Double

* Workshop :: Exercise with Test Double => Fake, Stub, Mock
    * Introduce problem of exercise
    * Design application
    * Workshop with pairing programming style
    * Summary result from workshop

* Mock framework
    * Introduction to Mock framework => MOQ
    * Demonstrating how to use MOQ
    * Workshop

* Test Principles
    * Test Principles
    * Testing anti-patterns
        * Singleton
        * Slow test
        * One big test
        * Completely mocked
        * Create the world