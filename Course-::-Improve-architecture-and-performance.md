# Course :: Improve architecture and performance of system
* 3 วัน

## List of problems
* Scaling and high Concurrency user
* Manage data consistency

## Technologies
* AWS
* Java and Spring Boot
* PostgreSQL database

## Goals
* เน้นการแก้ปัญหาที่เกิดขึ้นจริง (Problem-Based Learning) ผ่าน Architecture ที่รองรับการ Scale และการจัดการ Data Consistency

## Outline

### Day 1
* เรื่องของปัญหาจาก Concurrency และ Traffic Spikes
  * วิเคราะห์ปัญหาว่าทำไมระบบจึงเกิดปัญหา เมื่อมีผู้ใช้งานสู่งขึ้น
    * Flow ของ API
    * Database
    * Memory leak
    * Connection Pool Exhaustion
    * Thread Starvation
* การจัดการ traffic บน AWS
  * Application Load Balancer (ALB)
  * Auto Scaling Group (ASG)
* การจัดการ scale ของระบบงาน (Scale-up and Scale out)
* การจัดการ data caching ต่าง ๆ
* Workshop :: ทำการ load test เพื่อดูพฤติกรรมการทำงานและปัญหาต่าง ๆ
* NodeJS :: Performance Tuning สำหรับ High Concurrency

### Day 2
* Eliminating PostgreSQL Bottlenecks และ Timeouts
  * Database connection pooling
  * การใช้งาน PgBouncer หรือ AWS RDS Proxy สำหรับจัดการ connection pooling
  * PostgreSQL performance tuning และ monitoring
    * EXPLAIN ANALYZE คำสั่ง SQL ต่าง ๆ เพื่อหาปัญหา และ แก้ไข
    * Index Optimization
    * การจัดการ Table Bloat ที่เกิดจาก MVCC เมื่อมีการ Update ถี่ๆ
  * Database scaling strategies ใน AWS
    * Caching data
    * แยก Read/Write Traffic ด้วย Amazon RDS Read Replicas
  * Topics to tuning PostgreSQL
    * Connection and Memory management
    * Worker Processes
    * Checkpoint
    * Autovacuum and Analyze
* Workshop :: Tuning connection pooling ร่วมกับ AWS RDS Proxy และการแก้ปัญหา Slow Query/Lock Contention ใน Postgres

### Day 3

* Software Architecture
  * How to breakdown service
  * Resilient pattern
    * Rate limit
    * Retry and timeout
    * Back pressure
  * Data Integrity
  * Double-Spending Prevention with Idempotency 
  * Working with Messaging (RabbitMQ or Apache Kafka)