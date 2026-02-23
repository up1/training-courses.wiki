# PostgreSQL Database Administrator
* 2 days

## Software requirement
* Docker
* VS Code

## Day 1
  * Introduction to Database Management System
  * Architecture overview 
    * processes
    * memory
    * storage layout
  * Data management with PostgreSQL
    * databases
    * schemas
    * tablespaces
  * PostgreSQL toolset and system catalogues
    * Command-line tools
      * psql
      * pg_database
      * pg_dump
      * pg_restore
      * pg_upgrade
      * vacuumdb / analyze
      * pgbench
    * User Interface tools
      * PgAdmin
  * Installing PostgreSQL
    * Standalone
    * Master-slave
    * Cluster with HA (High Availability)
  * Configuration files
    * postgresql.conf
    * pg_hba.conf
    * pg_ident.conf
  * Adjusting core parameters
    * memory
    * logging
    * connections
  * Upgrading and migrating PostgreSQL installations
  * Essential configuration and tuning
    * Max connection
    * Shared buffers
    * Max memory
    * Effective cache size
    * Checkpoint timeout
    * WAL buffers

## Day 2
* Security Management
  * User roles, groups, and privileges
  * Authentication methods: trust, password, MD5, SCRAM, SSL
  * Row-Level Security and data access policies

* Backup and Recovery
  * Logical backups with pg_dump and pg_restore
  * Physical backups using pg_basebackup
  * Incremental backups and WAL archiving
  * Point-in-Time Recovery (PITR) and restoration procedures

* Monitoring and Maintenance
  * Understanding the autovacuum process
  * Routine maintenance and log analysis
  * Using PgBadger for performance and error tracking
  * Monitoring system
    * Slow query monitoring
    * Working with Prometheus and Grafana