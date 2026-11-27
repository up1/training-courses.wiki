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


### Day 3