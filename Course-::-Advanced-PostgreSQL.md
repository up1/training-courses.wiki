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

### Day 4 : Performance, Partitioning และ Monitoring
* ทำความรู้จักกับ ชนิดของ index ใน PostgreSQL
  * B-tree
  * Hash
  * GIN (Generalized Inverted Index)
  * GiST (Generalized Search Tree)
  * SP-GiST (Space-Partitioned GiST)
  * BRIN (Block Range Index)
  * Vector
  * Partial Index
* วิเคราะห์ PostgreSQL Query ด้วย EXPLAIN / EXPLAIN ANALYZE
* เข้าใจ Planner และปรับปรุง Statistics ด้วย ANALYZE
* การเลือกใช้ประเภทของ index ตาม use cases ต่าง ๆ
* ใช้ pg_stat_statements เพื่อค้นหา Slow Query และ Query ที่ใช้ Resource สูง
* ใช้ auto_explain เพื่อเก็บ Execution Plan ของ Query ที่ช้า
* Workshop :: วิเคราะห์ Slow Query ตั้งแต่ SQL → Execution Plan → Index → Statistics
* ทำความรู้จักและเข้าใจเกี่ยวกับ Partitioning ใน PostgreSQL ทั้งข้อดีและข้อเสีย
  * Range Partitioning
  * List Partitioning
  * Hash Partitioning
* ทำการออกแบบ Declarative Partitioning สำหรับข้อมูลขนาดใหญ่
* Workshop
  * ทำการสร้างและจัดการ partition ในรูปแบบต่าง ๆ และการสร้าง default partition
  * ทำการสร้างและจัดการ partition แบบอัตโนมัติด้วย [pg_partman](https://github.com/pgpartman/pg_partman)
  * วางแผน Data Archiving และลดขนาดข้อมูลใน Production Table
* Workshop การสร้างระบบ monitoring สำหรับ PostgreSQL
  * Monitoring Stack ประกอบไปด้วย
    * Prometheus
    * postgres_exporter
    * Grafana
  * สร้าง Dashboard สำหรับ PostgreSQL เพื่อดูค่า metrics ต่าง ๆ ที่จำเป็นต่อการทำงาน
    * PostgreSQL Up
    * Connections
    * Transactions/sec
    * Commits/sec
    * Cache Hit Ratio
    * Database Size
    * Deadlocks
    * Long Running Queries
    * Replication Lag
    * Checkpoints
    * WAL Generation
  * กำหนด Monitoring และ Alerting Threshold
  * ทำการวิเคราะห์ log ด้วย [pgbadger](https://github.com/darold/pgbadger)
    * Installation and configuration
* Workshop :: Performance Troubleshooting Challenge


### Day 5 : Operations และ Production Troubleshooting
* ขั้นตอนการทำ PostgreSQL Major Upgrade
  * ใช้ [pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html)
  * ตรวจสอบ compatibility ก่อน upgrade
  * ทำ rollback plan
  * วัด downtime
  * Workshop :: Upgrade cluster แบบ offline
* Workshop :: ทำ Major Upgrade แบบ Downtime ต่ำ
  * ใช้ Logical Replication
  * สร้าง PostgreSQL รุ่นใหม่แบบ parallel
  * Synchronize data จาก old → new
  * ทำ cutover
  * ตรวจสอบ data consistency
* Troubleshoot Production PostgreSQL
  * วิเคราะห์ Lock
  * วิเคราะห์ Deadlock
  * วิเคราะห์ Replication Lag
  * แก้ปัญหา Disk Full
  * ตรวจสอบ Corruption
* ใช้ PostgreSQL logs และ monitoring tools
  * สร้าง Production Runbook
  * Incident detection
  * Diagnosis
  * Mitigation
  * Recovery
  * Validation
  * Post-incident checklist
* สร้าง HA PostgreSQL Cluster
  * Backup
  * Monitoring
  * Streaming Replication
  * Automatic Failover
  * Switchover
  * Recovery
  * Restore
* [Optional] Deploy PostgreSQL บน [Kubernetes](https://kubernetes.io/)
  * ทำการติดตั้ง Kubernetes Cluster
  * เข้าใจ PostgreSQL Operator บน Kubernetes
  * ใช้ [CloudNativePG](https://cloudnative-pg.io/)
  * สร้าง PostgreSQL Cluster
  * Backup/Restore
  * Failover
  * Monitoring