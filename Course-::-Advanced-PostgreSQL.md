# Course :: Advanced PostgreSQL workshop
* 5 days

## Outline

### Day 1 : สถาปัตยกรรม การตั้งค่า และความปลอดภัย
* อธิบาย PostgreSQL Process/Memory Architecture
* ติดตั้ง PostgreSQL บน Linux และตรวจสอบ service ต่าง ๆ ของ PostgreSQL
* ทำความเข้าใจเข้าใจ shared_buffers, work_mem, maintenance_work_mem
* วิเคราะห์ WAL และ Checkpoint
* อธิบายการทำงานของ MVCC, Transaction Isolation และ Locking
* ทำการปรับแต่ง postgresql.conf อย่างเป็นระบบ
* การจัดการ PostgreSQL Extensions
* การสร้าง Role/Privilege ตามหลัก Least Privilege
* การใช้ SCRAM authentication
* Configure SSL/TLS
* ใช้ Row-Level Security
* ติดตั้งและ configure pgAudit
* การตรวจสอบ security configuration หลัง hardening ในรูปแบบของ checklist ต่าง ๆ
  * Authentication
  * Authorization
  * Auditing
  * Network
* Workshop : Final Hands-on Challenge of day 1


### Day 2 : Backup, Recovery และการบำรุงรักษา
* ติดตั้งและบริหารระบบ Backup/Recovery ของ PostgreSQL ในระดับ Production ได้จริง
* Physical Backup vs pg_dump
* Write-Ahead Logging (WAL) Architecture
  * WAL archiving
  * Point-in-Time Recovery (PITR)
* PITR Recovery Lab
* ทำความรู้จักและใช้งาน [pgBackRest](https://pgbackrest.org/)
  * Reliable PostgreSQL Backup & Restore
  * Install pgBackRest
  * pgBackRest Architecture
  * Configure pgBackRest
  * Configure WAL Archive ผ่าน pgBackRest
* How PostgreSQL Architecture Impacts RPO and RTO ?
  * Metrics to messure
    * RPO (Recovery Point Objective)
      * Backup frequency & replication mode
    * RTO (Recovery Time Objective)
      * Failover automation & recovery speed
  * Workshop :: ซ้อมกู้คืนระบบ (DR Drill)
* ทำความรู้จักและเข้าใจการทำงานของ VACUUM/Autovacuum
  * Tuning by use cases and usages
  * VACUUM vs Autovacuum
  * Configuration and tuning
  * Working with [pg_repack](https://github.com/reorg/pg_repack)
    * Installation
    * Configuration
  * Comparison of VACUUM and pg_repack
* ทำความรู้จักและเข้าใจเรื่อง Transaction ID(XIDs) wraparound ใน PostgreSQL
  * Workshop แนวทางการป้องกันและ monitoring

### Day 3 : Replication และ High Availability
* ทำความรู้จักและเข้าใจเกี่ยวกับ replication techniques ใน PostgreSQL
  * Physical (Streaming) Replication
  * Logical Replication
* Replication modes with use cases
  * Synchronous
  * Asynchronous
* Workshop with Replication
  * Physical (Streaming) Replication and Logical Replication
  * Configuration
    * File postgresql.conf and pg_hba.conf
  * Monitor Replication Lag
  * Manage Replication Slot
* ทำความรู้จักและเข้าใจกับ [Patroni](https://patroni.readthedocs.io/en/latest/)
  * A Template for PostgreSQL HA with ZooKeeper, etcd or Consul
  * Patroni architecture with Replication
  * Working with PostgreSQL lifecycle
    * leader election
    * failover
    * switchover
    * replication configuration
    * cluster state
  * Workshop with HA Cluster
    * HAProxy
    * Failover/Switchover แบบอัตโนมัติ
    * ป้องกัน Split-Brain
* การจัดการ connection ใน PostgreSQL
  * Connection pooling (pros and cons)
  * Manage connection pool with PgBouncer เพื่อ ลด connection overhead
    * Installation and configuration
    * Tuning and performance testing
  * Workshop with HA-pooling
    * Application → HAProxy → PgBouncer → PostgreSQL

### Day 4


### Day 5