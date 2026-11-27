# Course :: GitHub Copilot และ Agentic AI สำหรับวิเคราะห์ ปรับปรุง Legacy code และ พัฒนาชุดการทดสอบ
* 3 days

## Outline

### Day 1
* Introduction to AI Agent and GitHub Copilot
  * Components of AI Agent and GitHub Copilot
    * LLM(Large Language Model)
    * Agent mode (Agent, Plan, Ask)
    * Agent Loop
    * Tools and MCP(Model Context Protocol)
    * Agent Skills
* Context Engineering with AI Agent
  * Context management
    * Rules and instructions
    * Knowledge and memory management
    * Token management
* Workflow with Legacy code
  * Map and document first (read only code)
    * Trace entry points
    * Data flows
    * Caller-callee relationships
    * Build steps or plan before edit/act
  * Lock in current behavior
    * Capture existing behavior
    * Design and create acceptance criterias and test cases (Acceptance testing or Characterization tests)
  * Scope small and incremental
    * Break modernization into small modules or slices (such as the Strangler Fig pattern)
    * Separate refactoring, dependency bumps, and behavior changes
  * Enforce review and test gates
    * Require agents to show plans and affected files first
    * Validate outputs with automated tests, differential/parity checks, CI checks, and human code review

### Day 2
* Working with GitHub Copilot
  * Configuration GitHub Copilot in VS Code
    * Agent mode
    * Permission
    * Model selection
    * Tools and MCP
    * Agent Skills
    * Rules and instructions
* Design and Create workflow for Legacy code (1)
  * Create Agent and Agent Skills
    * Analyze source code skills
    * Development and Refactoring skills
    * Testing skills
      * UI test
      * API test
      * Integration test
      * Unit test
      * Properties-based and Fuzzy testing
    * Review skills

### Day 3
* Design and Create workflow for Legacy code (2)
  * Focus on Looping
    * analyst -> review -> fix
  * Design and create quality gate with "Production Ready Checklist"
    * Non-deterministic
      * Review code
      * Find bugs from defined patterns
      * Security review with security auditor
    * Deterministic
      * Check structure of project
      * Lint tool
      * Dependency check
      * Static code analysis
      * Run test cases with functional requirement
      * Develop CI/CD pipeline to verify software 
      