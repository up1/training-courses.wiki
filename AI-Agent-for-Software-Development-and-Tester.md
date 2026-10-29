# Course : AI Agent for Software Development and Tester
* 2 days

## Outline
* Introduction to Software Development Life Cycle (SDLC)
  * Requirement analysis
  * Architecture
  * Design
  * Develop
  * Testing
  * Deployment
* Good testing
  * Fast
  * Independent and Isolation
  * Repeatable
  * Self-verify
  * Timely
    * Test-first
    * Test-last
    * Test-later
* Testing strategies :: scope to test and pros/cons
  * End-to-end testing
  * Integration testing
  * Service component testing
  * Contract testing
  * Unit testing
* Transition from Manual testing to Automated testing
  * Reduce repeatable tasks
  * Improve development process
  * Testing time vs Setup test environment + data for testing
  * Learn testing tools
* Testing tools (สามารถเลือกเครื่องมือเพิ่มเติมได้)
  * Web
    * Playwright
  * API
    * Playwright
    * Postman and Bruno
* Workshop :: Web testing with Playwright (สามารถเปลี่ยนได้)
  * Create playwright project
  * Configuration
  * Run test
  * Features
    * Code/Test script generation
      * Actions
      * Assertion
    * UI mode
    * Network interceptor and Mocking
    * Playwright MCP
    * Improve element's locator strategies with `test id`
  * Better test structure with POM(Page Object Model)
  * Manage data for testing
* Workshop :: API testing with Playwright (สามารถเปลี่ยนได้)
  * Understanding `APIRequestContext`
    * Comparing browser-based testing vs. head-less HTTP request dispatching
  * Core HTTP Operations and Assertions
  * Advanced Workflows and Test Data Strategies
    * Lifecycle Hooks: Seeding databases and resetting states via beforeAll, beforeEach, and afterAll steps
    * Dynamic Test Generation: Constructing data-driven test suites using parameterization loops and external `.json` test vectors
    * Response Contract Validation: Integrating runtime schema validation engines (Zod or Ajv/JSON Schema) directly into assertion blocks
    * Chaining API Requests: Extracting tokens or IDs from initial responses to pass into dependent, downstream requests
* AI-Native Software Development Life Cycle (SDLC)
  * Bottleneck Shift
    * moving the bottlenecks to planning, design, reviews, testing, and deployment
  * Human Role
    * Human-in-the-loop
    * Human-on-the-loop
    * Human-out-the-loop
* Fundamental of AI Agent
  * Architecture of AI Agent
    * Input
    * Output
    * Components of AI Agent
      * Agent loop
      * LLM(Large Language Model)
      * Tools and MCP(Model Context Protocol)
      * Rules and instructions
      * Agent Skills
* Workshop :: develop and testing web application (from use case)
  * Understand and breakdown requirement
    * Requirement -> Feature -> Flow/User story -> Task
    * Design test cases
  * Design with architecture
    * Frontend
    * Backend
    * Database
  * Write specification
    * Business logic and flow
    * User interface
    * API specification
    * Input validation
    * Database structure
    * Test cases
  * Working with AI Agent
    * Generate code
    * Generate test cases
    * Run test


