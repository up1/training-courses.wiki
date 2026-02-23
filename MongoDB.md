# MongoDB (Implement NoSQL Database with MongoDB)
* 4 days

## Software requirement
* Docker
* VS Code

## Day 1: Installation, Configuration, and Basic Operations
* Focus: Setting the foundation and understanding the operational environment

* Introduction to MongoDB Architecture
  * NoSQL vs. Relational Databases
  * BSON data format and Document model
* Environment Setup
  * Installing MongoDB on Docker
  * Understanding the directory structure (dbPath, logPath)
  * Core Configuration
    * Working with the mongod.conf YAML file
    * Network binding, security settings, and port management
* The MongoDB Shell (mongosh)
  * Basic CRUD operations
  * Administrative commands and helper functions
* Workshop 
  * Performing a clean installation and hardening with basic authentication

## Day 2: Indexing Strategies and Query Optimization
Focus: Mastering query execution and performance tuning.

* Introduction to Indexing
  * How the WiredTiger storage engine uses indexes
  * Default _id index and storage mechanics
*Index Types
  * Single field, Compound, and Multi-key indexes
  * Specialized indexes: TTL, Text, Geospatial, and Hashed
* Analyzing Performance
  * Using .explain("executionStats") to identify "COLLSCAN" vs "IXSCAN"
  * The Query Optimizer and Winning Plans
* Index Maintenance
  * Hidden indexes and Rolling index builds
  * Identifying and removing redundant indexes
* Workshop 
  * Building a compound index to optimize a slow-running complex query

## Day 3: Replication and High Availability
* Focus: Ensuring data durability and mastering the Skills of Replication

* Replica Set Concepts
  * Primary vs. Secondary nodes
  * The Oplog (Operations Log) architecture
* Election Dynamics
  * How heartbeats and elections work
  * Configuring Priorities, Votes, and Hidden members
* Read/Write Concerns
  * Optimizing for consistency vs. availability ($w: 1$, $w: "majority"$)
  * Read Preferences (Primary, Secondary, Nearest)
* Deployment and Maintenance
  * Adding/Removing members
  * Performing zero-downtime maintenance (Rolling Upgrades)
* Workshop 
  * Deploying a 3-node Replica Set and simulating a Primary node failure.

## Day 4: Sharding, Backup, and Monitoring
* Focus: Scaling horizontally and operational excellence

* Sharding (Horizontal Scaling)
  * Components: Mongos (Router), Config Servers, and Shards
  * Choosing a Shard Key: Ranged vs. Hashed vs. Refined
  * Chunk splitting and the Balancer
* Backup and Recovery Strategies
  * Logical backups: mongodump and mongorestore
  * Physical backups: Filesystem snapshots
  * Point-in-Time Recovery (PITR
* Monitoring and Operational Strategies
  * Key metrics: Resident memory, Opcounts, Queues, and Page Faults
  * Using mongostat and mongotop
* Security Best Practices
  * Role-Based Access Control (RBAC)
  * Encryption at Rest and in Transit (TLS/SSL)
* Workshop 
  * Setting up a sharded cluster and verifying data distribution across shards