# Claude Code for Software Engineering
* 3 days

## Software requirements
* Git SCM
* VS Code
* Claude Code in VS Code
* Claude Code CLI
* ทำการสมัครสมาชิก Claude โดยใช้งาน Pro plan ขึ้นไป
* NodeJS 20+
* Docker desktop

## Outline
### Day 1: Individual Mastery & Power User Workflows
* ปูพื้นฐานการใช้งานเชิงลึก เรียนรู้สถาปัตยกรรมภายในเพื่อควบคุม Memory และจัดการ Context ที่แม่นยำด้วย CLAUDE.md เพื่อให้ Claude Code ทำงานตรงตามที่ต้องการ
* สถาปัตยกรรมภายในของ Claude Code (Agentic Loop)
  * Agent and Sub-agents
  * LLM Models (Fable, Opus, Sonnet, Haiku)
    * LLM Model selection for each use case/taks
  * Commands (build-in and. customization)
    * `/loop`
    * `/goal`
  * Hooks (life cycle)
  * Build-in tools และ MCP(Model Context Protocol)
  * Agent Skills
    * Working with popular skills => superpower, agentskills และ grill-me-with-doc
* Power User Workflow
  * การใช้งาน CLI ร่วมกับ VS Code Terminal อย่างมีประสิทธิภาพ
  * การสลับ Context ระหว่าง Editor และ Terminal
* Memory & Context Window Management
  * การทำงานของ `/init`
  * กลไก Auto Compaction (การย่อสรุป history/conversation เพื่อประหยัด Token)
  * เทคนิคการล้างและควบคุม Context ด้วย `/clear`
  * เทคนิคการบีบอัด Context ด้วย `/compact`
  * Best practice ในการจัดการ context และ memory
* Context Engineering 
  * โครงสร้างและหลักการเขียนไฟล์ CLAUDE.md (best practice)
    * Build Commands, Test Commands, Code Style และ Architecture Guidelines
  * Anti-pattern in CLAUDE.md
  * Working with slash command
  * Creating and Sharing Team Skills
    * ทำการบันทึก Task ที่ทำซ้ำๆ ให้กลายเป็น Skills เพื่อแชร์ใช้งานร่วมกันในทีม
* Workshop
  * ติดตั้งและตั้งค่าสภาพแวดล้อม พร้อมทดลองทำสอบคำสั่งขั้นสูงในการอ่านและทำความเข้าใจ Codebase ที่มีอยู่แล้ว (Existing code)
  * ออกแบบและเขียน CLAUDE.md สำหรับ Project (เช่น NodeJS, Java, Go, หรือ .NET) 
  * สร้าง Custom Command สำหรับการรัน Linter/Test เฉพาะจุด และแพ็กเป็น Skill เพื่อใช้งานร่วมกัน

### Day 2: Advanced Orchestration & Team Workflows
* ทำการออกแบบ Workflow อัตโนมัติ 
* การใช้งาน Agent และ Sub-agents ให้ทำงานแบบขนาน
* การควบคุมความปลอดภัยของ Source Code
* Harness engineering สำหรับการควบคุมการทำงานของ workflow
  * Spec-Driven Development
  * Generate code
  * Generate test
  * Commit and PR
* Parallel Subagents & Custom Hooks
  * Multi-Agent Orchestration
    * แนวคิดการสร้างและสั่งงาน Subagents เพื่อทำงานหลายขั้นตอนแบบคู่ขนาน (Parallel Tasks)
* Automated Guardrails with Git Hooks
  * Working with Git Hooks (Pre-commit, Pre-push)
  * การทำ automated check และ security check (OWASP Top 10) ก่อนที่จะทำการ commit code
* Workshop
  * สร้าง Sub-agents เพื่อทำ Refactoring code ของระบบ และสร้าง Unit Test ไปพร้อมๆ กัน 
  * เขียน Git Pre-commit Hook เพื่อให้ Claude Code ตรวจสอบความปลอดภัยตาม OWASP Top 10 ก่อน Commit code

### Day 3: Platform Integration & Governance
* เชื่อมต่อ Claude Code เข้ากับ external system/tool ผ่าน MCP (Model Context Protocol)
  * Database
    * RDBMS เช่น PostgreSQL และ MySQL
    * NoSQL เช่น Redis
  * การเชื่อมต่อกับ Internal APIs และ Knowledge Base ของทีม
* Integrating in CI/CD Pipelines
  * Automated Test Generation
  * Automated PR Review Workflow
* Enterprise Governance 
  * การควบคุมสิทธิ์และขอบเขตการเข้าถึงโค้ด (Access Control & Code Privacy)
  * การทำ Sandbox และ Policy ป้องกันโค้ดไหลรั่วออกไปภายนอก
* Cost Control
  * การควบคุมและตรวจสอบปริมาณการใช้งาน Token (Token & Cost Monitoring)
  * Technique to manage and reduce token
* Workshop
  * ใช้งาน MCP
  * สร้าง Custom MCP Server ด้วย Python/NodeJS เพื่อทำการดึงข้อมูลจากระบบต่าง ๆ มาใช้งาน เช่น database, log เป็นต้น เพื่อมาใช้งานต่อไป
  * สร้าง Pipiline ของ CI/CS เพื่อใช้งาน Claude Code สำหรับจัดการเรื่องต่าง ๆ เช่น ตรวจสอบคุณภาพของ code เป็นต้น

