## รายละเอียดค่าใช้จ่ายการใช้งาน AI Agent

### 1. Google Antigravity
* สามารถใช้งานฟรีได้ ผ่าน free tier ตาม [price plan](https://antigravity.google/pricing/) แต่มี limit ราย ซึ่งต้อง monitor การใช้งานตลอด
  * จะทำการ reset การใช้งานทุก ๆ 7 วัน
  * ใน free tier จะใช้งาน 1 model คือ Gemini 4 Hydrogen 
* แต่ถ้าต้องการใช้งาน model อื่น ๆ และใช้งานได้มากยิ่งขึ้น ต้องสมัครซื้อ Google AI Pro plan ขึ้นไป (20$ หรือ ประมาณ 700 บาท)
* ไม่สามารถใช้งานผ่าน API Key ได้

### 2. Claude Code
* ไม่สามารถใช้งานฟรีได้
* ในการใช้งานสามารถใช้ได้ 2 รูปแบบ คือ
  * ทำการสมัครสมาชิก + [price plan](https://claude.com/pricing) ตั้งแต่ pro ขึ้นไป (20$ หรือ ประมาณ 700 บาท) หรือ ซึ่งในนามบริษัทเป็น team/enterprise
  * ใช้งานผ่าน API Key ซึ่งจะต้องทำการสมัครสมาชิกและเติมเงินไปยัง Claude code เพื่อสร้าง API key ให้ทุก ๆ คนใช้งาน
    * จากที่ทำ workshop มานั้นจะใช้งาน 20-25 คน การเติมเงินจะอยู่ที่ประมาณวันละ 100$ หรือ ประมาณ 3,500 บาท

### 3. Google Stitch
* สามารถใช้งานได้ฟรี แต่มี credit/limit รายวัน (400 credits)
* จะทำการ reset ใหม่ทุก ๆ วันเวลา 7.00 น.


## Course 1 : การพัฒนาระบบงานด้วย Google AI Studio, Google Antigravity และ Google Stitch
* 3 days


### Outline
Day 1
* Introduction to AI and Software Development
  * Role of AI in Software Development
    * Design
    * Develop
    * Testing
    * Deploy
* Introduction to Prompt engineer
  * Structure of good prompt
    * Assign role
    * Styling output
    * Be specific
    * Add conditions
    * Provide data
* Prompt Engineering techniques
  * Static prompt
  * Prompt template
  * Few-shot
  * CoT (Chain of Thought)
  * Context management
* Introduction to Google AI Studio and Google Stitch
  * Ecosystem
  * Features
  * Workshop
* Introduction to AI Agent
  * Components of AI Agent
    * LLM (Large Language Model)
    * Agent Loop
    * Tools and MCP (Model Context Protocol)
    * Agent Skills
  * Workshop with Google Antigravity
    * Antigravity IDE
    * Antigravity CLI
    * Install essential tools and MCP (Model Context Protocol)
      * Google web guidance
      * Playwright MCP

Day 2
* AI in Software Development Life Cycle
  * Requirement
  * Design and Analyst
  * Coding/Implementation
  * Testing
  * Deployment
* Workshop with Google Antigravity
  * Understanding requirement
  * Design structure/architecture of system and technology stack
    * Frontend
    * Backend
    * Database
  * Design and develop input/context to coding and testing
    * Write Specification of project
      * User flow/story
      * Input validation
      * Business process and condition
      * REST API specification
      * Database design
    * Design and create User interface of project with Google Stitch
    * Create Agent skills for specific tasks
      * Develop frontend
      * Develop backend
      * Testing
   * Review code and security checklist
   * Deployment pipeline
     * Design and create pipeline of CI/CD (Continuous Integration and Delivery)

Day 3
* Workshop with specific project
  * Requirement
  * Architecture and technology stack
  * Design User interface
  * Write specification
  * Create Agent skills and MCP



## Course 2 : การพัฒนาระบบงานด้วย Claude Code
* 2 days

### Outline
Day 1
* Fundamental of Claude Code
  * AI Agent for Coding
    * LLM Models (Fable, Opus, Sonnet, Kaiku) 
      * Model selections
      * Cost with Token (Input/Cache/Output)
    * Context management
      * CLAUDE.md
      * Auto-compact
      * Clear and Compact
    * Instructions
    * Command and slash commands
    * Tools, MCP (Model Context Protocol)
    * Agent and Sub-agent
    * Agent Skills
    * Memory and knowledge management
* Security with Claude Code 
  * Data privacy
  * Sandbox mode
  * Permission and policy
* Workshop with use case
  * Create Agents/ sub-agent
  * Create Agent Skills
  * Working in Software Development Life Cycle
    * Requirement
      * Clarify
      * Work breakdown (Feature to flow/user story)
    * Architecture
      * Frontend
      * Backend
      * Database and caching
    * Analyze and design
      * Work breakdown (Feature to flow/user story)
      * Specification by feature/flow/user story
      * Diagrams
        * Flowchart/Sequence diagram to describe workflow
        * ER diagram
        * API spec (Swagger/OpenAPI)
      * Test cases
    * Develop and Testing
      * Using Agent and Skills for coding from technologies stack
      * Automated testing from test case

Day 2
* Cost and Token optimization and utilization
  * Context engineering
    * Problem of LLM models => Lost in the middle
  * Monitoring token usage
  * How to reduce token ?
    * CLAUDE.md
    * Knowledge management (MEMORY.md and Memory bank)
  * External tools to reduce context and token
    * Context mode
    * Caveman
    * RTK (Rust Token Killer)
    * Headroom
  * Best practices to manage token
* Working with Agent/Sub-Agent and Agent Skills with use cases
  * Web application
    * Frontend with web
    * Backend with REST API
    * Database and caching
  * Document generation
* Workshop with specific project
  * Requirement
  * Architecture and technology stack
  * Design User interface
  * Write specification
  * Create Agent skills and MCP